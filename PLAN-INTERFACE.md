# Pluggable Kafka backends

## Goal

xk6-kafka uses `confluent-kafka-go` directly throughout `pkg/kafka`. Put it behind interfaces and move it to its own package, so another client such as franz-go can be added later and chosen at build time.

Confluent stays the default and the only backend delivered here. JavaScript scripts and the existing build command must keep working unchanged.

## Decisions

| Topic               | Decision                                                                               |
| ------------------- | -------------------------------------------------------------------------------------- |
| Scope               | Producer, consumer, admin client and Schema Registry client                            |
| Names               | `Producer`, `Consumer`, `AdminClient` become interfaces; the structs become unexported |
| Selection           | By the extension passed to `xk6 build --with`. No build tags, no runtime option        |
| Go modules          | No new module now. Each future backend is a nested module                              |
| Kerberos            | Config shape unchanged. librdkafka-only fields stay and other backends reject them     |
| Unsupported options | A backend returns an `unsupportedOperation` error; it never ignores them silently      |

Why not build tags: keeping Confluent as the default needs a negated tag, and users would have to combine tags correctly.

## Target layout

```
compat.go              root package; imports pkg/kafka and pkg/kafka/confluent
pkg/kafka/             JS API, metrics, serdes; imports no backend
pkg/kafka/client/      interfaces, shared types, errors, auth, backend registration
pkg/kafka/confluent/   the only code importing confluent-kafka-go
franz/                 future: nested Go module
```

`pkg/kafka` and `pkg/kafka/confluent` both import `client` and never each other, except that `pkg/kafka` tests may import `confluent`.

```
# Confluent, same command as today
xk6 build v2.2.0 --with github.com/mostafa/xk6-kafka/v2@latest

# Future Franz build
xk6 build v2.2.0 --with github.com/mostafa/xk6-kafka/franz@latest
```

The `franz` module would import `pkg/kafka` but not the root package, so Confluent is not compiled.

## Before starting

- `feature/string-durations` is unmerged and changes `reader.go`, `writer.go` and `confluent_config.go`. Prefer merging it first. On `main`, only `ReaderConfig.MaxWait` uses the custom `Duration` type; that branch converts the other timeouts too.
- Record a baseline: `mise run test:unit`, plus k6 metric output from `scripts/test_json.js`. Broker tests need `mise run services` running.

## Phase 1: Interfaces and settings, in place

Size: medium. Main logic change. Everything stays in `pkg/kafka`.

**Interfaces**, using today's method signatures:

- `Producer`: `Produce`, `Flush`, `Stats`, `Close`, and new `Settings() ProducerSettings`
- `Consumer`: `Consume`, `Seek`, `Position`, `CommitOffsets`, `Stats`, `Close`, and new `Settings() ConsumerSettings`
- `AdminClient`: `CreateTopic`, `DeleteTopic`, `ListTopics`, `GetMetadata`, `InitializeConsumerGroupOffsets`, `Close`

Document the behaviour callers rely on:

- `Consume` returns partial messages along with an error.
- Timeouts wrap `context.DeadlineExceeded`; `isConsumerCompatibilityTimeout` depends on this.
- `Produce` waits for delivery unless `RequiredAcks` is 0.
- `Close` can be called repeatedly.

**Tasks**

- [ ] Rename the structs to `confluentProducer`, `confluentConsumer`, `confluentAdminClient`, with compile-time interface checks.
- [ ] Make `NewProducerFromWriterConfig`, `NewConsumerFromReaderConfig` and `NewAdminClientFromConnectionConfig` return interfaces, with a literal `nil` on error so `== nil` checks work.
- [ ] Use the interfaces in `reader.go`, `writer.go`, `topic.go` and `compatibility_metrics.go`.
- [ ] Add the settings types, using plain `time.Duration`, with helpers that build them from the reader/writer config:
  - `ProducerSettings`: default topic, batch size, batch/read/write timeouts, required acks
  - `ConsumerSettings`: topic, min bytes, max bytes, max wait
- [ ] Use `Settings()` in the metrics code and the consume timeout (`confluentConsumerMaxWait`), which read librdkafka keys today. Then delete `compatibilityConfig*`, `compatibilityRequiredAcks` and `compatibilityValueTo*`.
- [ ] Move the balancer rejection (`validateConfluentWriterCompatibility`) into the Confluent producer constructor. It returns `*Xk6KafkaError`; compare it with `nil` before converting to `error`.
- [ ] Replace the config-map helper tests with settings tests.
- [ ] Add fake `Producer` and `Consumer` types and run `produceWithProducer` and `consumeWithConsumer` against them, including timeouts and metrics.

**Values to preserve:** non-positive settings report 0 (except required acks, where -1 means all), durations truncate to milliseconds, and an unset max wait falls back to 5s. `WriterMaxAttempts` always reports 0 and the `clientid` tag is always empty today, because those keys are never set; fixing that is separate work.

**Done when:** tests match the baseline, metrics are unchanged, and the JS layer runs against fakes.

## Phase 2: Shared `client` package

Size: medium, mostly mechanical. No behaviour change.

- [ ] Move the Phase 1 interfaces and settings, plus `SchemaRegistryClient`.
- [ ] Move the shared types: `Message`, `Duration`, the reader, writer, connection, topic and group-offset types, `SchemaType` and `RegisteredSchema` (with an exported constructor).
- [ ] Move `auth.go` and the token providers in `oauth.go`. Leave `OAuthTokenHandler` and `refreshOAuthToken` for Phase 3, since they use a Confluent type.
- [ ] Move `Xk6KafkaError`, its constructor, and the codes and sentinel errors backends need. Numeric codes and messages must not change.
- [ ] Replace the `Reference` alias of a Confluent type with our own struct, keeping its fields and JSON tags.
- [ ] Turn `WriterConfig.Parse` into a function in `pkg/kafka`, because it needs the JS runtime.
- [ ] Keep the existing exported names in `pkg/kafka` as type aliases.

**Done when:** tests pass, and `go list -deps ./pkg/kafka/client` lists no `confluent-kafka-go` package.

## Phase 3: `confluent` package and registration

Size: medium, mostly mechanical.

**Registration**, in `client`:

```go
type Backend interface {
	NewProducer(*WriterConfig) (Producer, error)
	NewConsumer(*ReaderConfig) (Consumer, error)
	NewAdminClient(*ConnectionConfig) (AdminClient, error)
	NewSchemaRegistryClient(SchemaRegistryOptions) (SchemaRegistryClient, error)
}

func RegisterBackend(name string, b Backend)
```

`SchemaRegistryOptions` carries the URL, credentials, caching flag and a prepared `*http.Client`, so TLS and gzip handling stay in `pkg/kafka`.

**Tasks**

- [ ] Add registration. Two backends panic at startup, naming both. With none, constructors return an error saying to import one.
- [ ] Move `producer.go`, `consumer.go`, `confluent_config.go`, and the implementation parts of `admin.go` and `consumer_group_offsets.go`.
- [ ] Move `OAuthTokenHandler` and `refreshOAuthToken`.
- [ ] Move the adapter in `schema_registry_client.go` and the Confluent client setup in `schema_registry.go`. This is required for isolation: Confluent's `schemaregistry` package imports its `kafka` package, and so librdkafka.
- [ ] Register Confluent in `init()` and import it from `compat.go`.
- [ ] Make the `pkg/kafka` constructors call the registered backend.
- [ ] Move tests of Confluent internals with their code. JS-layer tests stay and blank-import `confluent`.
- [ ] Test registration: none, one and duplicate.

**Done when:** tests, smoke and integration scripts pass, `go list -deps ./pkg/kafka` lists no `confluent-kafka-go` package, and `go list -deps .` does.

## Phase 4: Kerberos, docs and guardrails

Size: small.

Only two `KerberosConfig` fields are specific to librdkafka:

| Field                  | Backends       | How Franz would use it                   |
| ---------------------- | -------------- | ---------------------------------------- |
| `serviceName`          | Any            | `Auth.Service`, default `kafka`          |
| `principal`            | Any            | Split into username and realm            |
| `keyTab`               | Any            | Loaded by gokrb5, its Kerberos library   |
| `kInitCmd`             | Confluent only | Rejected; it does not run `kinit`        |
| `minTimeBeforeRelogin` | Confluent only | Rejected; gokrb5 renews its own sessions |

- [ ] Document the unsupported-option rule on `Backend`.
- [ ] Mark the two fields Confluent-only in the Go struct, `api-docs/index.d.ts` and `api-docs/v2/index.d.ts`, then run `mise run build:api-docs`.
- [ ] Fix `docs/kerberos.md`:
  - The config object is `kerberosConfig`, not `kerberos`.
  - Remove `kInitCmd: "kinit"` from the main example. It replaces librdkafka's default command, the only place `keyTab` is used, so the keytab is ignored. Show a custom command separately, using the `%{sasl.kerberos.keytab}` and `%{sasl.kerberos.principal}` placeholders.
  - Say that `-tags=dynamic` applies to the Confluent backend.
- [ ] Update the `goconst` path exclusions in `.golangci.yaml` for moved files.
- [ ] Enable `depguard` with one rule: `confluent-kafka-go` only in `pkg/kafka/confluent` and tests.
- [ ] Record the Go API changes below in `MIGRATION.md`.

**Done when:** `mise run lint` passes and the regenerated API docs are included.

## Phase 5: Prove selection works

Size: small. Nothing is committed from this phase.

- [ ] Outside the repo, create a throwaway module with a stub backend that imports `pkg/kafka`.
- [ ] Build k6 with `CGO_ENABLED=0`, using `--with` for the stub and `--replace` for the local root module. Confirm a script reaches the stub.
- [ ] Build with both extensions and confirm the duplicate-backend error.
- [ ] Run `mise run verify`.
- [ ] Compare `scripts/test_json.js` with the baseline: same metric names, tags and config-derived values, and no clear throughput drop.
- [ ] Kerberos needs a Kerberized broker, which CI lacks. Run `scripts/test_sasl_kerberos.js` on a `-tags=dynamic` build if one is available; otherwise report it as untested.

## Later: franz-go backend (not in this plan)

- The producer, consumer, admin and Schema Registry implementations. With all four, a Franz build could drop CGO.
- A nested `franz` module with its own release tags (such as `franz/v0.1.0`), a compatible root version in its `go.mod`, and a CI job.
- Kerberos: finding and loading `krb5.conf`, and whether to support an existing ticket without a keytab, since gokrb5 does not renew those.
- Matching behaviour for offsets, seek/position, acks and error text.

## Go API changes

JavaScript is unaffected. For Go code importing this project:

- `*Producer`, `*Consumer` and `*AdminClient` no longer compile; use the interfaces.
- Code importing `pkg/kafka` directly must also import `pkg/kafka/confluent`. Importing the root package needs no change.
- `WriterConfig.Parse` is no longer a method.
- `OAuthTokenHandler` moves to the `confluent` package.
- Setting a balancer through the Go constructor returns an error where it was silently ignored.

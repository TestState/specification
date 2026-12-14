# Universal Agent Protocol (UAP) — Specification

The wire contract between a TestState Hub and its agents. Everything in this repository is generated from these `.proto` files, so this is the source of truth: if the protocol does not say it, the Hub and the agents cannot agree on it.

- **Protocol version:** `uap.v1` (proto package), `v1` in [`buf.yaml`](buf.yaml)
- **Service:** one gRPC service, `AgentHub`, four RPCs
- **Java package:** `me.hsgamer.teststate.uap.v1` (`java_multiple_files = true`)
- **Narrative walkthrough with sequence diagrams:** [`PROTOCOL.md`](PROTOCOL.md)
- **Consumers:** [`client-node`](../implementation/client/client-node) and [`client-java`](../implementation/client/client-java) SDKs

## The shape of the protocol

UAP separates two planes that share a single entry point, so an agent needs one endpoint and one connection story:

| Plane | RPCs | Purpose |
|---|---|---|
| Control | `Register`, `Listen` | Identity, capability discovery, session negotiation |
| Execution | `Execute`, `Translate` | Session-isolated streams of init, telemetry and results |

```proto
service AgentHub {
  rpc Register(AgentRegistration) returns (AgentRegistrationResponse);
  rpc Listen(stream ListenRequest) returns (stream ListenResponse);
  rpc Execute(stream TestResponse) returns (stream TestInit);
  rpc Translate(stream TranslationResponse) returns (stream TranslationInit);
}
```

Note the direction of the execution streams: the **agent** streams `TestResponse` (status, telemetry, final result) and the **Hub** streams `TestInit` (which format to run and with which payloads). The agent is the one that knows how to test; the Hub only supplies the work.

### The 1-1-1 modular pattern

Every message, enum and service lives in its own file, named after the type, all flat in this directory:

- No file defines more than one type, so there are no cycles and no accidental coupling between unrelated parts of the protocol.
- Imports are bare filenames (`import "Payload.proto";`) — the directory itself is the proto root, so it can be added to any toolchain as-is.
- An SDK can generate and import exactly the types it uses instead of one monolith.

Every file carries the same two Java options (`java_package`, `java_multiple_files`) so the Java codegen is unconditional; new files must do the same.

## Identity travels in metadata

No payload carries a routing identifier. Sessions are addressed with gRPC headers, which keeps messages small and lets one connection carry many sessions:

| Header | Used by | Value |
|---|---|---|
| `x-client-id` | `Listen` | The `client_id` returned by `Register` |
| `x-session-id` | `Execute`, `Translate` | The `session_id` from the accepted `SessionProposal` |

## Capability discovery

Agents describe what they can do at registration time, and the Hub routes work only to agents whose advertised capability matches the job. Two payloads model this:

```proto
message Capability {
  oneof format {
    TestCapability test = 1;
    TranslationCapability translation = 2;
  }
}

message TestCapability {
  string type = 1;                            // e.g. "selenium-side"
  repeated PayloadRequirement payloads = 2;   // what the agent needs to run
}

message TranslationCapability {
  string type = 1;                            // e.g. "puppeteer-replay-to-selenium-side"
  repeated PayloadRequirement source_payloads = 2;
  repeated PayloadRequirement target_payloads = 3;
}
```

`PayloadRequirement` is what makes dispatch checkable before anything runs:

```proto
message PayloadRequirement {
  string type = 1;                          // matches Payload.type
  bool is_required = 2;                     // session cannot start without it
  bool is_repeatable = 3;                   // multiple payloads of this type allowed
  repeated string accepted_mime_types = 4;
}
```

A test session is only proposed to an agent advertising a `TestCapability` with the required payload types; a translation session needs an agent whose `TranslationCapability` matches both source and target. That is why the Hub UI can mark nodes **Incompatible** before a run instead of failing mid-flight.

## Negotiation

The Hub never assigns work; it proposes and the agent decides, because only the agent knows its own load.

```proto
message SessionProposal {
  string session_id = 1;
  oneof details {
    TestProposalDetails test = 2;             // string type
    TranslationProposalDetails translation = 3;
  }
}

message SessionAcceptance {
  string session_id = 1;
  bool accepted = 2;
  string reason = 3;                          // why it was rejected
}
```

The full cycle, with diagrams, is in [`PROTOCOL.md`](PROTOCOL.md):

1. **Register** — unary, returns a `client_id`.
2. **Ready** — agent opens `Listen` and sends `ListenRequest{ready}`.
3. **Proposal** — Hub sends `ListenResponse{session_proposal}`.
4. **Acceptance** — agent answers `ListenRequest{session_acceptance}`.
5. **Session ready** — Hub sends `ListenResponse{session_ready}`.
6. **Execution** — agent opens `Execute`/`Translate` with `x-session-id` and streams the run.

`ListenRequest` and `ListenResponse` are each a `oneof` of exactly the events on that side, so the control stream stays a single ordered conversation rather than a set of ad-hoc message types.

## Payloads and results

Work units are format-tagged blobs plus free-form metadata, which is how one protocol carries `.side` projects, DevTools recordings, JUnit sources and plain text without knowing anything about them:

```proto
message Payload {
  string type = 1;                  // format identifier
  Attachment attachment = 2;        // name, mime_type, data (bytes)
  google.protobuf.Struct metadata = 3;
}
```

Results are step trees, not flat logs:

```proto
message TestResult {
  TestStatus status = 1;
  repeated StepReport reports = 2;  // name, status, summary, nested steps
  Summary summary = 3;              // total_duration, start_time, metadata
  repeated Attachment attachments = 4;
}
```

`Telemetry` carries the live stream (message, severity, source, timestamp, attachments such as screenshots), and `StepReport` can nest, so a test framework with sub-steps maps onto the protocol without flattening.

### Enums

| Enum | Values |
|---|---|
| `TestState` | `UNSPECIFIED`, `ACKNOWLEDGED`, `INVALID`, `RUNNING`, `COMPLETED`, `FAILED` |
| `TranslationState` | `UNSPECIFIED`, `ACKNOWLEDGED`, `INVALID`, `PROCESSING`, `COMPLETED`, `FAILED` |
| `StepStatus` | `UNSPECIFIED`, `PASSED`, `FAILED`, `SKIPPED` |
| `Severity` | `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`, `FATAL` |

Because `TestStatus`/`TranslationStatus` wrap a state enum plus a message, an agent can explain itself in the same message that reports the state.

## Reliability

- **Availability** is the `Listen` stream: while it is open the agent is available; when it drops, the Hub fails that agent's in-flight sessions rather than hanging on them.
- **Reconnection** uses exponential backoff — 1 s initial, 2× multiplier, 60 s ceiling — and the agent re-registers for a fresh `client_id`.
- **Payload size** is bounded by gRPC's message limit, since attachments travel inside the stream. Chunked transfer or external object storage is the intended escape hatch for large repositories or high-resolution media — not implemented yet.

## File index

| Group | Files |
|---|---|
| Service | `AgentHub` |
| Control plane | `AgentRegistration`, `AgentRegistrationResponse`, `ListenRequest`, `ListenResponse`, `SessionProposal`, `SessionAcceptance`, `SessionReady` |
| Capabilities | `Capability`, `TestCapability`, `TranslationCapability`, `PayloadRequirement` |
| Test execution | `TestInit`, `TestProposalDetails`, `TestResponse`, `TestResult`, `TestStatus`, `TestState`, `StepReport`, `StepStatus` |
| Translation | `TranslationInit`, `TranslationProposalDetails`, `TranslationResponse`, `TranslationResult`, `TranslationStatus`, `TranslationState` |
| Shared | `Payload`, `Attachment`, `Telemetry`, `Summary`, `Severity` |

## Generating code

The directory is the proto root — pass it directly to your toolchain.

**Node / TypeScript** (via [Buf](https://buf.build), `protoc-gen-es`, then Connect RPC for the service):

```bash
buf generate            # src/generated, output configured in the SDK's buf.gen.yaml
```

**Java / Quarkus** (`quarkus-grpc-codegen`):

```xml
<sourceDirectory>${specification.dir}</sourceDirectory>
```

Both SDKs resolve the directory from `SPECIFICATION_DIR` (defaulting to `../../../specification` from their own location), so a checkout of this repo next to `implementation/` is all that build needs.

## Changing the protocol

1. Add or edit a single file — never a second type in an existing one.
2. Keep `package uap.v1` and the Java options.
3. Regenerate both SDKs and rebuild agents against them.
4. The package version only moves for a breaking change; additive fields and new capability types are how the protocol grows.

New capability types (`type` strings such as `selenium-side` or `puppeteer-replay-to-selenium-side`) need no protocol change at all — they are just values the Hub and an agent agree on, which is what makes adding a new framework a client-side task.

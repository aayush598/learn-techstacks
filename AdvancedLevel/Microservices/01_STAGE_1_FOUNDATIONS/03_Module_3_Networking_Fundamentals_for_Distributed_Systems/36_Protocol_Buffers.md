# Protocol Buffers

> **Protocol Buffers** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Protocol Buffers (Protobuf) is a compact binary serialization format defined by a `.proto` schema. Each field has a number and type, and unknown fields are skipped, making it fast and safe to evolve.

## Why you care
Smaller payloads and faster encode/decode than JSON mean lower bandwidth and latency for gRPC and internal messaging. Schema evolution rules let services upgrade independently without breaking each other.

## How it works, step by step
1. Define messages with numbered fields: `string name = 1; int64 id = 2;`.
2. Compile with `protoc` to generate language-specific classes.
3. Serializer writes only set fields as tag (field number + wire type) + value.
4. Unset fields cost zero bytes; unknown fields are ignored by older readers.
5. Evolve safely: add new fields with new numbers, never reuse or renumber existing ones.

## Picture the flow
```text
.proto -> protoc -> generated code -> binary [tag=1 "Ada"][tag=2 42]
   -> smaller + faster than JSON; forward/backward compatible via field numbers
```

## A concrete example
Changing `int32 id = 2` to `int64 id = 2` is wire-compatible; deleting field 2 and reusing number 2 for `string email` corrupts old clients reading it as an integer.

## Common mistakes
- Reusing or renumbering field numbers (the #1 Protobuf compatibility violation).
- Assuming Protobuf is human-readable like JSON (it is binary; use `protoc --decode`).
- Changing a field's wire type without changing its number.

## What to watch (metrics)
- Message size, serialization/deserialization CPU time, schema compatibility check failures in CI.

## 30-second interview answer
"Protobuf is a schema-defined binary format where numbered tags identify fields; unset fields vanish and unknown fields are skipped. That gives compact, fast messages and clean forward/backward compatibility as long as you never reuse field numbers."

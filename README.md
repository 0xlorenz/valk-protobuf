# valk-protobuf

Pure-[Valk](https://valk-lang.dev) Protocol Buffers (proto2 & proto3) — wire codec, `.proto` parser, Well-Known Types, ProtoJSON, TextFormat, and `valk-protoc` code generator with zero external dependencies.

**[Example](example/) · [API Reference](docs/api.md) · [Full API](docs/api-full.md)**

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-protobuf
```

## Quick start

Parse a `.proto` schema, encode/decode dynamically, and serialize canonical ProtoJSON:

```rust
use protobuf

let reg = protobuf.SchemaRegistry.new()
let file = reg.add_source("user.proto", "
syntax = \"proto3\";
package demo;
import \"google/protobuf/timestamp.proto\";

message User {
    int64 id = 1;
    string name = 2;
    repeated int32 scores = 3;
    google.protobuf.Timestamp created_at = 4;
}
") ! panic("%{E.line}:%{E.column}: %{E.message}")
reg.validate_all() ! panic(E.message)

let desc = reg.find_message("demo.User") ?? panic("missing User")
let msg = protobuf.DynamicMessage.new(desc, file, reg)
msg.set_int64("id", 7)
msg.set_string("name", "Alice")

let wire = msg.encode()
let decoded = protobuf.DynamicMessage.decode_slice(desc, wire, file, reg) ! panic(E.message)
println(decoded.to_json())
```

Or generate typed Valk classes (and optional `valk-grpc` stubs) with `valk-protoc`:

```sh
make cli
./valk-protoc schema.proto -o generated.valk
./valk-protoc -I ./protos --grpc --json --preserve-unknown api.proto -o generated.valk
```

## Highlights

- **Fast, safe wire codec** — Varints, ZigZag, fixed/IEEE-754 scalars, zero-alloc packed & nested framing, length-delimited streams, and built-in DoS guards (`MAX_DEPTH = 100`, 64 MiB cap, strict UTF-8 validation, unknown-field preservation).
- **Complete `.proto` parser & registry** — Full proto2/proto3 syntax, multi-file `import` resolution (`SchemaRegistry`), lexical scoping, validation, and binary `FileDescriptorSet` import/export compatible with `protoc` and gRPC reflection.
- **All 17 Well-Known Types built in** — `Timestamp`, `Duration`, `Empty`, `Any`, `FieldMask`, `Struct`/`Value`/`ListValue`, and all 9 wrapper types with full runtime helpers.
- **Dynamic reflection, ProtoJSON & TextFormat** — Inspect and manipulate messages at runtime via `DynamicMessage`, with canonical ProtoJSON (`@type` `Any`, `json_name`, 64-bit strings) and `textproto` formatting/parsing.
- **Lint-clean Valk codegen (`valk-protoc`)** — Emits zero-warning `+ class`/`+ enum` types implementing `ProtoMessage` with `proto_size`, `decode_proto_slice`, `merge_from`, `clone`, `equals`, oneof helpers, optional JSON, and `valk-grpc` stubs.
- **Zero C/C++ or `protoc` dependency** — Parse schemas, serialize wire/JSON/text, and generate code entirely in Valk.

<details>
<summary><strong>Ergonomic vs. high-performance zero-copy APIs</strong></summary>

| Task | Ergonomic API | High-performance / zero-copy API |
| :--- | :--- | :--- |
| Encode message | `msg.to_proto_bytes() String` | `protobuf.encode_to_buffer(msg, buf)`, `protobuf.encode_in(msg, out)`, `protobuf.encode_into(msg, io_writer)` |
| Reusable writer | `let w = Writer.new()` -> `w.into_bytes()` | `w.reset()` -> `w.as_bytes() &[u8]` / `w.write_to(out)` / `w.copy_to(slice)` |
| Packed scalars | `w.write_packed_int32(1, arr)` | `w.write_packed_int32_slice(1, slice)` (both zero-alloc) |
| Decode generated | `User.decode_proto(bytes)` | `User.decode_proto_slice(slice)` / `r.reset(slice)` + `User.decode_proto_reader(r)` |
| Decode dynamic | `DynamicMessage.decode(desc, bytes, file)` | `DynamicMessage.decode_slice(desc, slice, file, reg)` |
| Read bytes/string | `r.read_bytes()` / `r.read_utf8_string()` | `r.read_bytes_view() &[u8]` / `r.read_utf8_string_view() &[u8]` / `r.read_raw_field(wt)` |
| Framed streams | `write_delimited_into(msg, out)` / `read_delimited_from(in)` | `w.write_delimited(msg)` / `r.read_delimited_reader()` / `read_delimited_into(in, buf)` |

</details>

<details>
<summary><strong>Low-level wire codec & codegen CLI options</strong></summary>

```rust
use protobuf

let w = protobuf.Writer.new()
w.write_int32(1, 42)
w.write_sint32(2, -100)
w.write_string(3, "hello")
w.write_packed_uint32(4, Array[u32]{ 1, 2, 3 })

let r = protobuf.Reader.new(w.as_bytes())
while true {
    let tag = (r.next_tag() ! panic(E.message)) ?? break
    let field, wt = tag
    match field {
        1 => println(r.read_int32() ! panic(E.message))
        2 => println(r.read_sint32() ! panic(E.message))
        3 => println(r.read_utf8_string_view() ! panic(E.message))
        4 => println(r.read_packed_uint32() ! panic(E.message))
        default => r.skip_field(wt) ! panic(E.message)
    }
}
```

- **Programmatic codegen**: `protobuf.generate_valk(file, protobuf.CodegenOptions { preserve_unknown_fields: true, emit_json: true, emit_grpc: true })` (or `generate_valk_bundle` for multi-file bundles).
- **`valk-protoc` flags**:
  - `-I <dir>` — include paths for `import` resolution
  - `--bundle` — bundle imported files into one output
  - `--validate` — validate schemas before emitting
  - `--grpc` — generate `<Service>Service`, `register_<Service>_service`, and `<Service>Client` for `valk-grpc`
  - `--json` / `--preserve-unknown` — emit canonical ProtoJSON helpers and unknown-field storage
  - `--descriptor-set-out <file>` — write binary `google.protobuf.FileDescriptorSet`

</details>

## Development

```sh
make test     # Run unit, codegen, and CLI test suites
make lint     # Lint with --deny-warnings
make example  # Run the runnable example
make cli      # Build the valk-protoc CLI tool
make docs     # Regenerate docs/api.md and docs/api-full.md
```

## License

[MIT](LICENSE).

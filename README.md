# valk-protobuf

Pure-[Valk](https://valk-lang.dev) Protocol Buffers (proto2 & proto3): wire-format codec, `.proto` schema
parser & validator, multi-file `SchemaRegistry` with binary `FileDescriptorSet` and built-in
Well-Known Types, schema-driven `DynamicMessage`, canonical ProtoJSON & TextFormat (`textproto`),
and a Valk code generator (`valk-protoc`).
Zero external C/C++ or `protoc` dependencies.

Requires Valk 0.12.0 or newer.

## Install

```
vman install github.com/0xlorenz/valk-protobuf
```

## Features

- **Wire format codec** (`Writer`, `Reader`, `WireType`, `ProtoMessage`, `UnknownField`):
  - Base-128 varints up to 64 bits with overflow and truncation checks (including 10-byte two's complement negative `int32`/`int64`).
  - ZigZag encoding (`sint32`, `sint64`), little-endian fixed integers (`fixed32`, `sfixed32`, `fixed64`, `sfixed64`), IEEE-754 `float`/`double`, and length-delimited `string`/`bytes`/submessages.
  - Zero-allocation in-place length-delimited framing (`begin_len_delimited` / `end_len_delimited`, `write_message`, and all 14 `write_packed_*` / `write_packed_*_slice` methods), plus size computation helpers (`varint_size`, `tag_size`, `len_delimited_size`, etc.).
  - Length-delimited streaming framing (`write_delimited`, `write_delimited_bytes`, `read_delimited_reader`, `read_delimited_bytes`, `write_delimited_into`, `read_delimited_from`, `read_delimited_into`).
  - Safety & DoS limits: bounds checks, `MAX_DEPTH = 100` recursion limit, `DEFAULT_MAX_ELEMENTS = 1_000_000` element cap, `DEFAULT_MAX_MESSAGE_BYTES = 64 MiB` payload cap, optional strict RFC 3629 UTF-8 validation (`is_valid_utf8`, `read_utf8_string`, `Reader.validate_utf8`), and forward-compatible unknown field skipping/capture/inspection (`skip_field`, `read_raw_field`, `write_raw_field`, `parse_unknown_fields`, `write_unknown_fields`).
- **`.proto` schema parser & validator** (`parse_proto`, `FileDescriptor.validate`):
  - Full proto2 & proto3 lexer and recursion-bounded (`MAX_PARSE_DEPTH = 100`) recursive-descent parser: `syntax`/`edition`, `package`, `import` (`public`/`weak`), `extend`, `extensions` ranges, options (including custom parenthesized, aggregate options, `[default = ...]`, `[json_name = "..."]`), nested `message` and `enum` (negative values, `allow_alias`), `oneof` (with custom options), `map<K, V>`, `required`/`optional`/`repeated`, `reserved` ranges and names, `service`/`rpc` (with `stream`), Unicode (`\u`/`\U`) and hex (`\x`) string escapes, checked integer parsing, and leading doc comment preservation.
- **Multi-file `SchemaRegistry`, `FileDescriptorSet` & Well-Known Types**:
  - Cross-file `import` resolution (`SchemaRegistry.add_source`, `load_file` with `-I` include paths) with full protobuf lexical scoping, service lookup (`find_service`), and `validate_all()`.
  - Binary `google.protobuf.FileDescriptorSet` / `FileDescriptorProto` encoding & decoding (`to_descriptor_set_bytes`, `from_descriptor_set_bytes`, `to_descriptor_proto_bytes`, `from_descriptor_proto_bytes`) compatible with `protoc --descriptor_set_out` and gRPC reflection.
  - Built-in Google Well-Known Type `.proto` definitions and full runtime classes: `Timestamp` (RFC 3339, millis/nanos, arithmetic, validation), `Duration` (duration strings, millis, validation), `Empty`, `Any` (`pack`, `pack_default`, `is_type`, `unpack_dynamic`, canonical `@type` JSON), `FieldMask` (`contains`, `normalize`, `is_valid`, `apply_to`), `Struct`, `Value`, `ListValue`, `NullValue`, and all 9 wrapper types (`DoubleValue`, `FloatValue`, `Int64Value`, `UInt64Value`, `Int32Value`, `UInt32Value`, `BoolValue`, `StringValue`, `BytesValue`).
- **Dynamic messages, canonical ProtoJSON & TextFormat** (`DynamicMessage`, `JsonOptions`, `TextFormatOptions`):
  - Full reflection (`get`/`set`/`has`/`clear`/`clear_all`/`which_oneof`/`set_enum_by_name`/`get_enum_name`/`get_default_value`/`merge_from`/`clone`/`equals`/`validate`/`proto_size`/`encode_to`) plus wire `encode`/`decode`/`decode_slice` with optional `preserve_unknown_fields`.
  - Canonical ProtoJSON (`to_json` / `from_json` / `to_json_value` / `from_json_value`) with `lowerCamelCase` and custom `[json_name]`, 64-bit integer strings, base64 `bytes`, enum names/ints, maps, oneof exclusivity, and full Well-Known Types (including `@type` `Any`).
  - TextFormat (`textproto`) encoding & decoding (`to_text` / `from_text` / `format_text` / `parse_text`) with compact & pretty output, comments, list syntax, maps, and unknown field handling.
- **Valk code generator** (`generate_valk`, `generate_valk_bundle`, `valk-protoc` CLI):
  - Emits lint-clean (`valk build --lint --deny-warnings`) Valk `+ enum` and `+ class` definitions implementing `protobuf.ProtoMessage` with exact `proto_size()`, zero-allocation `encode_proto` / `encode_to`, wire-type-validated `merge_proto_reader`, zero-copy `decode_proto_slice`, `merge_from`, `clear`, `clone`, `equals`, oneof exclusivity helpers (`set_<field>` / `clear_<oneof>`), proto2 & all 17 WKT mappings, optional unknown-field preservation (`--preserve-unknown`), optional canonical JSON (`--json`), optional `valk-grpc` stubs (`--grpc`), and binary descriptor export (`--descriptor-set-out`).

## Usage

### Simple API vs High-Performance Zero-Copy API

`valk-protobuf` provides ergonomic high-level APIs alongside buffer-reusing, zero-copy APIs — both with full bounds, wire-type, UTF-8, and DoS limit protection:

| Task | Simple API | High-Performance / Zero-Copy API |
| --- | --- | --- |
| Encode message | `msg.to_proto_bytes() String` | `protobuf.encode_to_buffer(msg, buf)`, `protobuf.encode_in(msg, out)`, `protobuf.encode_into(msg, io_writer)` |
| Reusable writer | `let w = Writer.new()` -> `w.into_bytes()` | `w.reset()` -> `w.as_bytes() &[u8]` / `w.write_to(out)` / `w.copy_to(slice)` |
| Packed scalars | `w.write_packed_int32(1, arr)` | `w.write_packed_int32_slice(1, slice)` (both zero-alloc) |
| Decode generated | `User.decode_proto(bytes)` | `User.decode_proto_slice(slice)` / reusable `r.reset(slice)` + `User.decode_proto_reader(r)` |
| Decode dynamic | `DynamicMessage.decode(desc, bytes, file)` | `DynamicMessage.decode_slice(desc, slice, file, reg)` |
| Read bytes/string | `r.read_bytes()` / `r.read_utf8_string()` | `r.read_bytes_view() &[u8]` / `r.read_utf8_string_view() &[u8]` / `r.read_raw_field(wt)` |
| Framed streams | `write_delimited_into(msg, out)` / `read_delimited_from(in)` | `w.write_delimited(msg)` / `r.read_delimited_reader()` / `read_delimited_into(in, buf)` |

### Wire Codec

```rust
use protobuf

fn main() {
    let w = protobuf.Writer.new()
    w.write_int32(1, 42)
    w.write_sint32(2, -100)
    w.write_string(3, "hello")
    w.write_packed_uint32(4, Array[u32]{ 1, 2, 3 })

    // Zero-copy view for reusable writers (or w.into_bytes() for owned String)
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
}
```

### Schema Parser, Registry, Dynamic Message & JSON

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

### Valk Code Generator & `valk-protoc` CLI

Generate Valk code programmatically:

```rust
let file = protobuf.parse_proto(proto_source) ! panic(E.message)
let valk_source = protobuf.generate_valk(file, protobuf.CodegenOptions {
    preserve_unknown_fields: true
    emit_json: true
})
```

Or build and run the `valk-protoc` CLI (with multi-file `-I` import resolution and Well-Known Types):

```sh
make cli
./valk-protoc schema.proto -o generated.valk
./valk-protoc -I ./protos --bundle --validate api.proto -o generated.valk
./valk-protoc -I ./protos --grpc --json --preserve-unknown api.proto -o generated.valk
./valk-protoc -I ./protos --validate --descriptor-set-out schema.pb api.proto
```

Generated classes expose `proto_size() uint`, `encode_proto(w: protobuf.Writer)`,
`encode_to(buf: ByteBuffer)`, `to_proto_bytes() String`, `decode_proto(data: local &[u8]) SELF !protobuf.Error`,
`decode_proto_slice(data: &[u8]) SELF !protobuf.Error`, `decode_proto_reader`,
`merge_proto_reader`, `merge_from`, `clear`, `clone`, `equals`, and `set_<field>` / `clear_<oneof>`
exclusivity helpers, and implement `protobuf.ProtoMessage`. When `--grpc` (`CodegenOptions { emit_grpc: true }`) is enabled,
`service` blocks also generate `<Service>Service`, `register_<Service>_service`, and
`<Service>Client` targeting `valk-grpc`.

## API Documentation

See [docs/api.md](docs/api.md) for the concise API reference and [docs/api-full.md](docs/api-full.md) for the full documentation.

## Development

- `make lint` checks the sources with `--deny-warnings`
- `make test` runs the full test suite (including end-to-end generated-code and CLI tests)
- `make example` runs the runnable example
- `make cli` builds the `valk-protoc` CLI tool
- `make docs` regenerates `docs/api.md` and `docs/api-full.md`

## License

[MIT](LICENSE).

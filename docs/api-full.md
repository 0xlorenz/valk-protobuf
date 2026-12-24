
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
// Default maximum number of repeated/dynamic elements decoded by a `Reader` (`0` disables).
+ value DEFAULT_MAX_ELEMENTS (1000000)
// Default maximum byte length of a single length-delimited payload or framed message (`0` disables).
+ value DEFAULT_MAX_MESSAGE_BYTES (67108864)
// Maximum nested submessage depth allowed when decoding.
+ value MAX_DEPTH (100)
// Maximum valid protobuf field number (`2^29 - 1`).
+ value MAX_FIELD_NUMBER (536870911)
// Maximum nested message depth allowed when parsing `.proto` schemas.
+ value MAX_PARSE_DEPTH (100)
```

### DEFAULT_MAX_ELEMENTS

Default maximum number of repeated/dynamic elements decoded by a `Reader` (`0` disables).

### DEFAULT_MAX_MESSAGE_BYTES

Default maximum byte length of a single length-delimited payload or framed message (`0` disables).

### MAX_DEPTH

Maximum nested submessage depth allowed when decoding.

### MAX_FIELD_NUMBER

Maximum valid protobuf field number (`2^29 - 1`).

### MAX_PARSE_DEPTH

Maximum nested message depth allowed when parsing `.proto` schemas.

## Enums for 'main'

```js
// Discriminant for a dynamically typed protobuf field value.
+ enum DynamicKind { none, int32, int64, uint32, uint64, float32, float64, bool_val, string_val, bytes_val, enum_val, message_val, list_val, map_val }
// Field cardinality / presence label in a `.proto` message.
+ enum FieldLabel { none, optional, repeated, required }
// Well-Known Type `google.protobuf.NullValue`: singleton enum representing a JSON `null`.
+ enum NullValue : i32 { NULL_VALUE (0) }
// Active variant kind of a `google.protobuf.Value`.
+ enum ValueKind { none, null_val, number_val, string_val, bool_val, struct_val, list_val }
// Protocol Buffers wire types (proto3).
+ enum WireType : u8 { varint (0), fixed64 (1), len (2), fixed32 (5) }
```

### DynamicKind

Discriminant for a dynamically typed protobuf field value.

### FieldLabel

Field cardinality / presence label in a `.proto` message.

### NullValue

Well-Known Type `google.protobuf.NullValue`: singleton enum representing a JSON `null`.

### ValueKind

Active variant kind of a `google.protobuf.Value`.

### WireType

Protocol Buffers wire types (proto3).

## Functions for 'main'

```js
// Parses a proto3 JSON `NullValue` (`null`, `"NULL_VALUE"`, or `0`).
+ fn NullValue_from_json(val: Value) NullValue !Error
// Converts a protobuf wire enum value into `NullValue`.
+ fn NullValue_from_proto(v: i32) NullValue
// Converts `NullValue` to its canonical proto3 JSON name.
+ fn NullValue_to_json_name(v: NullValue) String
// Converts `NullValue` to its canonical proto3 `json.Value` (`null` or `0` when `enums_as_ints` is true).
+ fn NullValue_to_json_value(v: NullValue, options: ?JsonOptions (null)) Value
// Decodes a binary `google.protobuf.FileDescriptorSet` and registers all contained files in `registry`.
+ fn add_file_descriptor_set(registry: SchemaRegistry, data: local &[u8]) void !Error
// Returns the encoded byte length of a tagged length-delimited field (`tag + length_varint + len`).
+ fn bytes_field_size(field: u32, len: uint) uint
// Decodes a binary `google.protobuf.FileDescriptorProto` wire message into a `FileDescriptor`.
+ fn decode_file_descriptor_proto(data: local &[u8]) FileDescriptor !Error
// Decodes a binary `google.protobuf.FileDescriptorSet` wire message into a new `SchemaRegistry`.
+ fn decode_file_descriptor_set(data: local &[u8], include_well_known: bool (true)) SchemaRegistry !Error
// Decodes a canonical proto3 `json.Value` into a `DynamicMessage`.
+ fn dynamic_from_json_value(descriptor: MessageDescriptor, val: Value, file: ?FileDescriptor (null), options: ?JsonOptions (null), registry: ?SchemaRegistry (null)) DynamicMessage !Error
// Converts a `DynamicMessage` into a canonical proto3 `json.Value`.
+ fn dynamic_to_json_value(msg: DynamicMessage, opts: JsonOptions) Value
// Encodes `file` as a binary `google.protobuf.FileDescriptorProto` wire message.
+ fn encode_file_descriptor_proto(file: FileDescriptor, registry: ?SchemaRegistry (null)) String
// Encodes all files in `registry` as a binary `google.protobuf.FileDescriptorSet` wire message.
+ fn encode_file_descriptor_set(registry: SchemaRegistry) String
// Encodes `msg` into a caller-provided mutable byte slice `out` and returns the bytes written.
+ fn encode_in(msg: ProtoMessage, out: local mut &[u8]) uint !Error
// Encodes `msg` and writes all wire bytes to `out`, returning the number of bytes written.
+ fn encode_into(msg: ProtoMessage, out: Writer) uint !io:IoError
// Encodes `msg` directly into an existing `ByteBuffer` without allocating a new buffer.
+ fn encode_to_buffer(msg: ProtoMessage, buf: ByteBuffer) void
// Returns the encoded varint byte length of a protobuf `enum` value.
+ fn enum_size(v: i32) uint
// Reinterprets a raw 32-bit unsigned bit pattern as an IEEE-754 `f32`.
+ fn f32_from_bits(bits: u32) f32
// Reinterprets an IEEE-754 `f32` value as its raw 32-bit unsigned bit pattern.
+ fn f32_to_bits(v: f32) u32
// Reinterprets a raw 64-bit unsigned bit pattern as an IEEE-754 `f64`.
+ fn f64_from_bits(bits: u64) f64
// Reinterprets an IEEE-754 `f64` value as its raw 64-bit unsigned bit pattern.
+ fn f64_to_bits(v: f64) u64
// Formats `msg` into Protocol Buffers TextFormat (`textproto`).
+ fn format_text(msg: DynamicMessage, options: ?TextFormatOptions (null)) String
// Generates idiomatic Valk source code from a parsed `FileDescriptor`.
+ fn generate_valk(file: FileDescriptor, options: ?CodegenOptions (null)) String
// Generates a single Valk source file from multiple `FileDescriptor`s sharing a `SchemaRegistry`.
+ fn generate_valk_bundle(files: Array[FileDescriptor], registry: ?SchemaRegistry (null), options: ?CodegenOptions (null)) String
// Returns the canonical `.proto` source for a built-in Google Well-Known Type, or `null`.
+ fn get_well_known_proto(import_path: String) ?String
// Returns the encoded varint byte length of a protobuf `int32` value (negative values use 10 bytes).
+ fn int32_size(v: i32) uint
// Returns the encoded varint byte length of a protobuf `int64` value.
+ fn int64_size(v: i64) uint
// Returns true if `type_name` is a scalar type that supports packed repeated encoding.
+ fn is_packable_scalar(type_name: String) bool
// Returns true if `type_name` is a built-in Protocol Buffers scalar type.
+ fn is_scalar_type(type_name: String) bool
// Returns true if `type_name` is a valid protobuf `map` key type.
+ fn is_valid_map_key_type(type_name: String) bool
// Returns true if `data` contains strictly valid UTF-8 (RFC 3629: rejects overlong encodings, UTF-16 surrogates U+D800..U+DFFF, and code points above U+10FFFF).
+ fn is_valid_utf8(data: local &[u8]) bool
// Returns true if `import_path` is a built-in Google Well-Known Type `.proto` file.
+ fn is_well_known_proto(import_path: String) bool
// Decodes standard or URL-safe base64 (`+`/`/` or `-`/`_`, optional padding) into raw bytes.
+ fn json_decode_bytes(text: String) String !Error
// Encodes raw bytes as standard padded base64 for proto3 JSON `bytes` fields.
+ fn json_encode_bytes(data: local &[u8]) String
// Parses a proto3 JSON boolean value.
+ fn json_parse_bool(val: Value) bool !Error
// Parses a proto3 JSON map key string (`"true"` or `"false"`) into `bool`.
+ fn json_parse_bool_key(k: String) bool !Error
// Parses a proto3 JSON value into `f32` (supporting `"NaN"`, `"Infinity"`, `"-Infinity"`).
+ fn json_parse_f32(val: Value) f32 !Error
// Parses a proto3 JSON value into `f64` (supporting `"NaN"`, `"Infinity"`, `"-Infinity"`).
+ fn json_parse_f64(val: Value) f64 !Error
// Parses a proto3 JSON value (number or string) into `i32`.
+ fn json_parse_i32(val: Value) i32 !Error
// Parses a proto3 JSON value (string or number) into `i64`.
+ fn json_parse_i64(val: Value) i64 !Error
// Parses a proto3 JSON string value.
+ fn json_parse_string(val: Value) String !Error
// Parses a proto3 JSON value (number or string) into `u32`.
+ fn json_parse_u32(val: Value) u32 !Error
// Parses a proto3 JSON value (string or number) into `u64`.
+ fn json_parse_u64(val: Value) u64 !Error
// Formats an IEEE-754 `f32` for proto3 JSON (handling `NaN`, `Infinity`, `-Infinity`).
+ fn json_value_from_f32(v: f32) Value
// Formats an IEEE-754 `f64` for proto3 JSON (handling `NaN`, `Infinity`, `-Infinity`).
+ fn json_value_from_f64(v: f64) Value
// Formats a signed 64-bit integer as a proto3 JSON string value.
+ fn json_value_from_i64(v: i64) Value
// Formats an unsigned 64-bit integer as a proto3 JSON string value.
+ fn json_value_from_u64(v: u64) Value
// Returns the byte length of a length-prefixed payload (length varint + `len` bytes).
+ fn len_delimited_size(len: uint) uint
// Encodes a field number and wire type into a protobuf tag varint value.
+ fn make_tag(field_number: u32, wire_type: WireType) u32
// Parses a `.proto` (proto2 or proto3) schema source string into a `FileDescriptor` AST.
+ fn parse_proto(source: String) FileDescriptor !Error
// Parses Protocol Buffers TextFormat (`textproto`) into a `DynamicMessage`.
+ fn parse_text(descriptor: MessageDescriptor, text: String, file: ?FileDescriptor (null), options: ?TextFormatOptions (null), registry: ?SchemaRegistry (null)) DynamicMessage !Error
// Parses raw preserved unknown-field wire bytes into structured `UnknownField` entries.
+ fn parse_unknown_fields(data: local &[u8]) Array[UnknownField] !Error
// Reads a single varint-length-prefixed protobuf message frame from `input`.
+ fn read_delimited_from(input: Reader, max_message_bytes: uint (DEFAULT_MAX_MESSAGE_BYTES)) ?String !Error
// Reads a single varint-length-prefixed protobuf message frame from `input` into `out` (clearing `out` first). Returns `false` on clean EOF before the first byte of the length prefix, or `true` when a frame was read into `out`.
+ fn read_delimited_into(input: Reader, out: ByteBuffer, max_message_bytes: uint (DEFAULT_MAX_MESSAGE_BYTES)) bool !Error
// Returns the wire type for a built-in scalar `type_name`, or `null` if non-scalar.
+ fn scalar_wire_type(type_name: String) ?WireType
// Returns the encoded varint byte length of a ZigZag `sint32` value.
+ fn sint32_size(v: i32) uint
// Returns the encoded varint byte length of a ZigZag `sint64` value.
+ fn sint64_size(v: i64) uint
// Converts a `.proto` `snake_case` field name into canonical proto3 `lowerCamelCase`.
+ fn snake_to_camel(name: String) String
// Returns the encoded byte length of a field tag for `field`.
+ fn tag_size(field: u32) uint
// Returns the encoded varint byte length of a protobuf `uint32` value.
+ fn uint32_size(v: u32) uint
// Returns the encoded varint byte length of a protobuf `uint64` value.
+ fn uint64_size(v: u64) uint
// Returns the encoded byte length of an unsigned 64-bit base-128 varint (`1 ..= 10`).
+ fn varint_size(v: u64) uint
// Parses and returns the `FileDescriptor` for a built-in Google Well-Known Type, or `null`.
+ fn well_known_file(import_path: String) ?FileDescriptor
// Returns the list of built-in Google Well-Known Type `.proto` import paths.
+ fn well_known_proto_paths() Array[String]
// Parses a raw 3-bit wire type value into `WireType`.
+ fn wire_type_from_u8(v: u8, offset: uint (0)) WireType !Error
// Writes `msg` with a varint length prefix (protobuf delimited framing) to `out` and returns the total bytes written (length varint + payload).
+ fn write_delimited_into(msg: ProtoMessage, out: Writer) uint !io:IoError
// Encodes structured `UnknownField` entries into `w`.
+ fn write_unknown_fields(w: Writer, fields: Array[UnknownField]) void
// ZigZag-decodes an unsigned 32-bit integer into a signed 32-bit integer (`sint32`).
+ fn zigzag_decode32(v: u32) i32
// ZigZag-decodes an unsigned 64-bit integer into a signed 64-bit integer (`sint64`).
+ fn zigzag_decode64(v: u64) i64
// ZigZag-encodes a signed 32-bit integer (`sint32`) into an unsigned 32-bit integer.
+ fn zigzag_encode32(v: i32) u32
// ZigZag-encodes a signed 64-bit integer (`sint64`) into an unsigned 64-bit integer.
+ fn zigzag_encode64(v: i64) u64
```

### NullValue_from_json

Parses a proto3 JSON `NullValue` (`null`, `"NULL_VALUE"`, or `0`).

### NullValue_from_proto

Converts a protobuf wire enum value into `NullValue`.

### NullValue_to_json_name

Converts `NullValue` to its canonical proto3 JSON name.

### NullValue_to_json_value

Converts `NullValue` to its canonical proto3 `json.Value` (`null` or `0` when `enums_as_ints` is true).

### add_file_descriptor_set

Decodes a binary `google.protobuf.FileDescriptorSet` and registers all contained files in `registry`.

### bytes_field_size

Returns the encoded byte length of a tagged length-delimited field (`tag + length_varint + len`).

### decode_file_descriptor_proto

Decodes a binary `google.protobuf.FileDescriptorProto` wire message into a `FileDescriptor`.

### decode_file_descriptor_set

Decodes a binary `google.protobuf.FileDescriptorSet` wire message into a new `SchemaRegistry`.

### dynamic_from_json_value

Decodes a canonical proto3 `json.Value` into a `DynamicMessage`.

### dynamic_to_json_value

Converts a `DynamicMessage` into a canonical proto3 `json.Value`.

### encode_file_descriptor_proto

Encodes `file` as a binary `google.protobuf.FileDescriptorProto` wire message.

### encode_file_descriptor_set

Encodes all files in `registry` as a binary `google.protobuf.FileDescriptorSet` wire message.

### encode_in

Encodes `msg` into a caller-provided mutable byte slice `out` and returns the bytes written.

Throws `.length_overflow` if `out` is too small to hold the encoded message.

### encode_into

Encodes `msg` and writes all wire bytes to `out`, returning the number of bytes written.

### encode_to_buffer

Encodes `msg` directly into an existing `ByteBuffer` without allocating a new buffer.

### enum_size

Returns the encoded varint byte length of a protobuf `enum` value.

### f32_from_bits

Reinterprets a raw 32-bit unsigned bit pattern as an IEEE-754 `f32`.

### f32_to_bits

Reinterprets an IEEE-754 `f32` value as its raw 32-bit unsigned bit pattern.

### f64_from_bits

Reinterprets a raw 64-bit unsigned bit pattern as an IEEE-754 `f64`.

### f64_to_bits

Reinterprets an IEEE-754 `f64` value as its raw 64-bit unsigned bit pattern.

### format_text

Formats `msg` into Protocol Buffers TextFormat (`textproto`).

### generate_valk

Generates idiomatic Valk source code from a parsed `FileDescriptor`.

Emits:
- `+ enum` definitions for top-level and nested protobuf enums, with `<Name>_from_proto(v: i32)` converters.
- `+ class` definitions implementing `protobuf.ProtoMessage` (`proto_size`, `encode_proto`,
  `to_proto_bytes`, `decode_proto`, `decode_proto_slice`, `decode_proto_reader`, and
  `merge_proto_reader`), plus `set_<field>` / `clear_<oneof>` exclusivity helpers.

### generate_valk_bundle

Generates a single Valk source file from multiple `FileDescriptor`s sharing a `SchemaRegistry`.

### get_well_known_proto

Returns the canonical `.proto` source for a built-in Google Well-Known Type, or `null`.

### int32_size

Returns the encoded varint byte length of a protobuf `int32` value (negative values use 10 bytes).

### int64_size

Returns the encoded varint byte length of a protobuf `int64` value.

### is_packable_scalar

Returns true if `type_name` is a scalar type that supports packed repeated encoding.

### is_scalar_type

Returns true if `type_name` is a built-in Protocol Buffers scalar type.

### is_valid_map_key_type

Returns true if `type_name` is a valid protobuf `map` key type.

### is_valid_utf8

Returns true if `data` contains strictly valid UTF-8 (RFC 3629: rejects overlong encodings,
UTF-16 surrogates U+D800..U+DFFF, and code points above U+10FFFF).

### is_well_known_proto

Returns true if `import_path` is a built-in Google Well-Known Type `.proto` file.

### json_decode_bytes

Decodes standard or URL-safe base64 (`+`/`/` or `-`/`_`, optional padding) into raw bytes.

### json_encode_bytes

Encodes raw bytes as standard padded base64 for proto3 JSON `bytes` fields.

### json_parse_bool

Parses a proto3 JSON boolean value.

### json_parse_bool_key

Parses a proto3 JSON map key string (`"true"` or `"false"`) into `bool`.

### json_parse_f32

Parses a proto3 JSON value into `f32` (supporting `"NaN"`, `"Infinity"`, `"-Infinity"`).

### json_parse_f64

Parses a proto3 JSON value into `f64` (supporting `"NaN"`, `"Infinity"`, `"-Infinity"`).

### json_parse_i32

Parses a proto3 JSON value (number or string) into `i32`.

### json_parse_i64

Parses a proto3 JSON value (string or number) into `i64`.

### json_parse_string

Parses a proto3 JSON string value.

### json_parse_u32

Parses a proto3 JSON value (number or string) into `u32`.

### json_parse_u64

Parses a proto3 JSON value (string or number) into `u64`.

### json_value_from_f32

Formats an IEEE-754 `f32` for proto3 JSON (handling `NaN`, `Infinity`, `-Infinity`).

### json_value_from_f64

Formats an IEEE-754 `f64` for proto3 JSON (handling `NaN`, `Infinity`, `-Infinity`).

### json_value_from_i64

Formats a signed 64-bit integer as a proto3 JSON string value.

### json_value_from_u64

Formats an unsigned 64-bit integer as a proto3 JSON string value.

### len_delimited_size

Returns the byte length of a length-prefixed payload (length varint + `len` bytes).

### make_tag

Encodes a field number and wire type into a protobuf tag varint value.

### parse_proto

Parses a `.proto` (proto2 or proto3) schema source string into a `FileDescriptor` AST.

### parse_text

Parses Protocol Buffers TextFormat (`textproto`) into a `DynamicMessage`.

### parse_unknown_fields

Parses raw preserved unknown-field wire bytes into structured `UnknownField` entries.

### read_delimited_from

Reads a single varint-length-prefixed protobuf message frame from `input`.

Returns `null` on clean EOF before the first byte of the length prefix.
Throws `.truncated` on premature EOF mid-frame, `.varint_overflow` on an invalid length
varint, `.length_overflow` when the frame exceeds `max_message_bytes`, or `.invalid_value`
on an underlying I/O error.

### read_delimited_into

Reads a single varint-length-prefixed protobuf message frame from `input` into `out`
(clearing `out` first). Returns `false` on clean EOF before the first byte of the length
prefix, or `true` when a frame was read into `out`.

### scalar_wire_type

Returns the wire type for a built-in scalar `type_name`, or `null` if non-scalar.

### sint32_size

Returns the encoded varint byte length of a ZigZag `sint32` value.

### sint64_size

Returns the encoded varint byte length of a ZigZag `sint64` value.

### snake_to_camel

Converts a `.proto` `snake_case` field name into canonical proto3 `lowerCamelCase`.

### tag_size

Returns the encoded byte length of a field tag for `field`.

### uint32_size

Returns the encoded varint byte length of a protobuf `uint32` value.

### uint64_size

Returns the encoded varint byte length of a protobuf `uint64` value.

### varint_size

Returns the encoded byte length of an unsigned 64-bit base-128 varint (`1 ..= 10`).

### well_known_file

Parses and returns the `FileDescriptor` for a built-in Google Well-Known Type, or `null`.

### well_known_proto_paths

Returns the list of built-in Google Well-Known Type `.proto` import paths.

### wire_type_from_u8

Parses a raw 3-bit wire type value into `WireType`.

### write_delimited_into

Writes `msg` with a varint length prefix (protobuf delimited framing) to `out` and returns
the total bytes written (length varint + payload).

### write_unknown_fields

Encodes structured `UnknownField` entries into `w`.

### zigzag_decode32

ZigZag-decodes an unsigned 32-bit integer into a signed 32-bit integer (`sint32`).

### zigzag_decode64

ZigZag-decodes an unsigned 64-bit integer into a signed 64-bit integer (`sint64`).

### zigzag_encode32

ZigZag-encodes a signed 32-bit integer (`sint32`) into an unsigned 32-bit integer.

### zigzag_encode64

ZigZag-encodes a signed 64-bit integer (`sint64`) into an unsigned 64-bit integer.

## Classes for 'main'

```js
// Well-Known Type `google.protobuf.Any`: arbitrary serialized message along with a type URL.
+ class Any is ProtoMessage {
    // URL/resource name uniquely identifying the type of the serialized message (e.g., `"type.googleapis.com/pkg.Msg"`).
    + type_url: String
    // Serialized protobuf wire bytes of the packed message.
    + value: String

    // Resets `type_url` and `value` to empty strings.
    + fn clear() void
    // Returns a copy of this `Any`.
    + fn clone() Any
    // Decodes an `Any` from wire bytes.
    + static fn decode_proto(data: local &[u8]) Any !Error
    // Decodes an `Any` from `r`.
    + static fn decode_proto_reader(r: Reader) Any !Error
    // Decodes an `Any` from a heap-backed byte slice.
    + static fn decode_proto_slice(data: &[u8]) Any !Error
    // Encodes this `Any` into `w`.
    + fn encode_proto(w: Writer) void
    // Encodes this `Any` directly into `buf`.
    + fn encode_to(buf: ByteBuffer) void
    // Returns true if `other` has identical `type_url` and `value`.
    + fn equals(other: Any) bool
    // Decodes an `Any` from JSON text.
    + static fn from_json(text: String, options: ?JsonOptions (null)) Any !Error
    // Decodes an `Any` from a JSON object.
    + static fn from_json_value(val: Value, options: ?JsonOptions (null)) Any !Error
    // Returns true if this `Any`'s `type_name()` matches `full_type_name` (ignoring any leading `.`).
    + fn is_type(full_type_name: String) bool
    // Merges non-empty fields from `other` into this `Any`.
    + fn merge_from(other: Any) void
    // Merges protobuf wire fields from `r`.
    + fn merge_proto_reader(r: Reader) void !Error
    // Packs `msg` into an `Any` message with `type_url`.
    + static fn pack(type_url: String, msg: ProtoMessage) Any
    // Packs `msg` into an `Any` message using the default `type.googleapis.com/<full_type_name>` URL.
    + static fn pack_default(full_type_name: String, msg: ProtoMessage) Any
    // Returns the encoded protobuf wire size in bytes.
    + fn proto_size() uint
    // Serializes this `Any` into JSON text.
    + fn to_json(options: ?JsonOptions (null)) String
    // Converts this `Any` into a JSON object (`typeUrl` and base64 `value`).
    + fn to_json_value(options: ?JsonOptions (null)) Value
    // Encodes this `Any` into protobuf wire bytes.
    + fn to_proto_bytes() String
    // Returns the protobuf message type name after the last `'/'` in `type_url`.
    + fn type_name() String
    // Unpacks this `Any`'s payload into a `DynamicMessage` by resolving `type_name()` in `registry`.
    + fn unpack_dynamic(registry: SchemaRegistry) DynamicMessage !Error
}
```

### Any

Well-Known Type `google.protobuf.Any`: arbitrary serialized message along with a type URL.

#### type_url

URL/resource name uniquely identifying the type of the serialized message (e.g., `"type.googleapis.com/pkg.Msg"`).

#### value

Serialized protobuf wire bytes of the packed message.

#### clear

Resets `type_url` and `value` to empty strings.

#### clone

Returns a copy of this `Any`.

#### decode_proto

Decodes an `Any` from wire bytes.

#### decode_proto_reader

Decodes an `Any` from `r`.

#### decode_proto_slice

Decodes an `Any` from a heap-backed byte slice.

#### encode_proto

Encodes this `Any` into `w`.

#### encode_to

Encodes this `Any` directly into `buf`.

#### equals

Returns true if `other` has identical `type_url` and `value`.

#### from_json

Decodes an `Any` from JSON text.

#### from_json_value

Decodes an `Any` from a JSON object.

#### is_type

Returns true if this `Any`'s `type_name()` matches `full_type_name` (ignoring any leading `.`).

#### merge_from

Merges non-empty fields from `other` into this `Any`.

#### merge_proto_reader

Merges protobuf wire fields from `r`.

#### pack

Packs `msg` into an `Any` message with `type_url`.

#### pack_default

Packs `msg` into an `Any` message using the default `type.googleapis.com/<full_type_name>` URL.

#### proto_size

Returns the encoded protobuf wire size in bytes.

#### to_json

Serializes this `Any` into JSON text.

#### to_json_value

Converts this `Any` into a JSON object (`typeUrl` and base64 `value`).

#### to_proto_bytes

Encodes this `Any` into protobuf wire bytes.

#### type_name

Returns the protobuf message type name after the last `'/'` in `type_url`.

#### unpack_dynamic

Unpacks this `Any`'s payload into a `DynamicMessage` by resolving `type_name()` in `registry`.

```js
// Well-Known Type `google.protobuf.BoolValue`: wrapper message for `bool`.
+ class BoolValue is ProtoMessage {
    + value: bool

    + fn clear() void
    + fn clone() BoolValue
    + static fn decode_proto(data: local &[u8]) BoolValue !Error
    + static fn decode_proto_reader(r: Reader) BoolValue !Error
    + static fn decode_proto_slice(data: &[u8]) BoolValue !Error
    + fn encode_proto(w: Writer) void
    + fn encode_to(buf: ByteBuffer) void
    + fn equals(other: BoolValue) bool
    + static fn from_json(text: String, options: ?JsonOptions (null)) BoolValue !Error
    + static fn from_json_value(val: Value, options: ?JsonOptions (null)) BoolValue !Error
    + fn merge_from(other: BoolValue) void
    + fn merge_proto_reader(r: Reader) void !Error
    + fn proto_size() uint
    + fn to_json(options: ?JsonOptions (null)) String
    + fn to_json_value(options: ?JsonOptions (null)) Value
    + fn to_proto_bytes() String
}
```

### BoolValue

Well-Known Type `google.protobuf.BoolValue`: wrapper message for `bool`.

```js
// Well-Known Type `google.protobuf.BytesValue`: wrapper message for `bytes`.
+ class BytesValue is ProtoMessage {
    + value: String

    + fn clear() void
    + fn clone() BytesValue
    + static fn decode_proto(data: local &[u8]) BytesValue !Error
    + static fn decode_proto_reader(r: Reader) BytesValue !Error
    + static fn decode_proto_slice(data: &[u8]) BytesValue !Error
    + fn encode_proto(w: Writer) void
    + fn encode_to(buf: ByteBuffer) void
    + fn equals(other: BytesValue) bool
    + static fn from_json(text: String, options: ?JsonOptions (null)) BytesValue !Error
    + static fn from_json_value(val: Value, options: ?JsonOptions (null)) BytesValue !Error
    + fn merge_from(other: BytesValue) void
    + fn merge_proto_reader(r: Reader) void !Error
    + fn proto_size() uint
    + fn to_json(options: ?JsonOptions (null)) String
    + fn to_json_value(options: ?JsonOptions (null)) Value
    + fn to_proto_bytes() String
}
```

### BytesValue

Well-Known Type `google.protobuf.BytesValue`: wrapper message for `bytes`.

```js
// Configuration options for Valk code generation from a parsed `.proto` file.
+ class CodegenOptions {
    // Emit gRPC service interfaces, registration helpers, and client stubs for `service` blocks.
    + emit_grpc: bool
    // Emit the standard generated-file header comment at the top of output.
    + emit_header: bool
    // Emit canonical proto3 JSON `to_json` / `from_json` methods on generated classes and enums.
    + emit_json: bool
    // Module name imported for the gRPC runtime (`use <grpc_import>`).
    + grpc_import: String
    // Preserve unknown wire fields in an `unknown_fields: ByteBuffer` property across decode/encode.
    + preserve_unknown_fields: bool
    // Module name imported for the protobuf runtime (`use <protobuf_import>`).
    + protobuf_import: String
    // Emit `+` public visibility modifiers on generated types, fields, and methods.
    + public_types: bool
    // Optional `SchemaRegistry` used to resolve imported messages, enums, and Well-Known Types.
    + registry: ?SchemaRegistry
}
```

### CodegenOptions

Configuration options for Valk code generation from a parsed `.proto` file.

#### emit_grpc

Emit gRPC service interfaces, registration helpers, and client stubs for `service` blocks.

#### emit_header

Emit the standard generated-file header comment at the top of output.

#### emit_json

Emit canonical proto3 JSON `to_json` / `from_json` methods on generated classes and enums.

#### grpc_import

Module name imported for the gRPC runtime (`use <grpc_import>`).

#### preserve_unknown_fields

Preserve unknown wire fields in an `unknown_fields: ByteBuffer` property across decode/encode.

#### protobuf_import

Module name imported for the protobuf runtime (`use <protobuf_import>`).

#### public_types

Emit `+` public visibility modifiers on generated types, fields, and methods.

#### registry

Optional `SchemaRegistry` used to resolve imported messages, enums, and Well-Known Types.

```js
// Well-Known Type `google.protobuf.DoubleValue`: wrapper message for `double`.
+ class DoubleValue is ProtoMessage {
    + value: f64

    + fn clear() void
    + fn clone() DoubleValue
    + static fn decode_proto(data: local &[u8]) DoubleValue !Error
    + static fn decode_proto_reader(r: Reader) DoubleValue !Error
    + static fn decode_proto_slice(data: &[u8]) DoubleValue !Error
    + fn encode_proto(w: Writer) void
    + fn encode_to(buf: ByteBuffer) void
    + fn equals(other: DoubleValue) bool
    + static fn from_json(text: String, options: ?JsonOptions (null)) DoubleValue !Error
    + static fn from_json_value(val: Value, options: ?JsonOptions (null)) DoubleValue !Error
    + fn merge_from(other: DoubleValue) void
    + fn merge_proto_reader(r: Reader) void !Error
    + fn proto_size() uint
    + fn to_json(options: ?JsonOptions (null)) String
    + fn to_json_value(options: ?JsonOptions (null)) Value
    + fn to_proto_bytes() String
}
```

### DoubleValue

Well-Known Type `google.protobuf.DoubleValue`: wrapper message for `double`.

```js
// Well-Known Type `google.protobuf.Duration`: signed fixed-length span of time.
+ class Duration is ProtoMessage {
    // Signed fractions of a second at nanosecond resolution (`-999_999_999 ..= 999_999_999`).
    + nanos: i32
    // Signed seconds of the span of time.
    + seconds: i64

    // Resets this duration to zero.
    + fn clear() void
    // Returns a copy of this duration.
    + fn clone() Duration
    // Compares this duration with `other`, returning `-1`, `0`, or `1`.
    + fn compare(other: Duration) i32
    // Decodes a `Duration` from protobuf wire bytes.
    + static fn decode_proto(data: local &[u8]) Duration !Error
    // Decodes a `Duration` from a `Reader`.
    + static fn decode_proto_reader(r: Reader) Duration !Error
    // Decodes a `Duration` from a heap-backed byte slice without copying.
    + static fn decode_proto_slice(data: &[u8]) Duration !Error
    // Encodes this duration into `w`.
    + fn encode_proto(w: Writer) void
    // Encodes this duration directly into `buf`.
    + fn encode_to(buf: ByteBuffer) void
    // Returns true if `other` has equal `seconds` and `nanos`.
    + fn equals(other: Duration) bool
    // Parses a proto3 JSON duration string (e.g., `"1.5s"`, `"-0.25s"`) into a `Duration`.
    + static fn from_duration_string(text: String) Duration !Error
    // Parses canonical proto3 JSON text into a `Duration`.
    + static fn from_json(text: String, options: ?JsonOptions (null)) Duration !Error
    // Parses a canonical proto3 JSON `json.Value` into a `Duration`.
    + static fn from_json_value(val: Value, options: ?JsonOptions (null)) Duration !Error
    // Creates a `Duration` from signed milliseconds.
    + static fn from_millis(millis: i64) Duration
    // Creates a `Duration` from whole seconds.
    + static fn from_seconds(seconds: i64) Duration
    // Returns true if this duration is within canonical proto3 bounds and `seconds`/`nanos` signs match.
    + fn is_valid() bool
    // Merges non-default fields from `other` into this duration.
    + fn merge_from(other: Duration) void
    // Merges protobuf wire fields from `r`.
    + fn merge_proto_reader(r: Reader) void !Error
    // Returns the encoded protobuf wire size in bytes.
    + fn proto_size() uint
    // Formats this duration as a canonical proto3 JSON duration string (e.g., `"3.500s"`, `"-1s"`).
    + fn to_duration_string() String
    // Serializes this duration as a canonical proto3 JSON string.
    + fn to_json(options: ?JsonOptions (null)) String
    // Converts this duration into its canonical proto3 JSON string value.
    + fn to_json_value(options: ?JsonOptions (null)) Value
    // Converts this `Duration` to signed milliseconds.
    + fn to_millis() i64
    // Encodes this duration into protobuf wire bytes.
    + fn to_proto_bytes() String
}
```

### Duration

Well-Known Type `google.protobuf.Duration`: signed fixed-length span of time.

#### nanos

Signed fractions of a second at nanosecond resolution (`-999_999_999 ..= 999_999_999`).

#### seconds

Signed seconds of the span of time.

#### clear

Resets this duration to zero.

#### clone

Returns a copy of this duration.

#### compare

Compares this duration with `other`, returning `-1`, `0`, or `1`.

#### decode_proto

Decodes a `Duration` from protobuf wire bytes.

#### decode_proto_reader

Decodes a `Duration` from a `Reader`.

#### decode_proto_slice

Decodes a `Duration` from a heap-backed byte slice without copying.

#### encode_proto

Encodes this duration into `w`.

#### encode_to

Encodes this duration directly into `buf`.

#### equals

Returns true if `other` has equal `seconds` and `nanos`.

#### from_duration_string

Parses a proto3 JSON duration string (e.g., `"1.5s"`, `"-0.25s"`) into a `Duration`.

#### from_json

Parses canonical proto3 JSON text into a `Duration`.

#### from_json_value

Parses a canonical proto3 JSON `json.Value` into a `Duration`.

#### from_millis

Creates a `Duration` from signed milliseconds.

#### from_seconds

Creates a `Duration` from whole seconds.

#### is_valid

Returns true if this duration is within canonical proto3 bounds and `seconds`/`nanos` signs match.

#### merge_from

Merges non-default fields from `other` into this duration.

#### merge_proto_reader

Merges protobuf wire fields from `r`.

#### proto_size

Returns the encoded protobuf wire size in bytes.

#### to_duration_string

Formats this duration as a canonical proto3 JSON duration string (e.g., `"3.500s"`, `"-1s"`).

#### to_json

Serializes this duration as a canonical proto3 JSON string.

#### to_json_value

Converts this duration into its canonical proto3 JSON string value.

#### to_millis

Converts this `Duration` to signed milliseconds.

#### to_proto_bytes

Encodes this duration into protobuf wire bytes.

```js
// Key/value entry inside a dynamic protobuf `map<K, V>` field.
+ class DynamicMapEntry {
    // Decoded map key.
    + key: DynamicValue
    // Decoded map value.
    + value: DynamicValue
}
```

### DynamicMapEntry

Key/value entry inside a dynamic protobuf `map<K, V>` field.

#### key

Decoded map key.

#### value

Decoded map value.

```js
// Schema-driven dynamic Protocol Buffers message that encodes and decodes without codegen.
+ class DynamicMessage is ProtoMessage {
    // Schema descriptor for this message.
    + descriptor: MessageDescriptor
    // Populated field values keyed by field name.
    + fields: Map[DynamicValue]
    // Optional enclosing `FileDescriptor` used to resolve sibling message and enum types.
    + file: ?FileDescriptor
    // When true, unknown wire fields are captured into `unknown_fields` and re-emitted on encode.
    + preserve_unknown_fields: bool
    // Optional `SchemaRegistry` used to resolve imported cross-file types and Well-Known Types.
    + registry: ?SchemaRegistry
    // Raw wire bytes of preserved unknown fields (populated when `preserve_unknown_fields` is true).
    + unknown_fields: ByteBuffer

    // Removes field `name` from this message.
    + fn clear(name: String) void
    // Removes all fields and preserved unknown fields from this message.
    + fn clear_all() void
    // Returns a deep copy of this `DynamicMessage`.
    + fn clone() DynamicMessage
    // Decodes protobuf wire bytes into a `DynamicMessage` described by `descriptor`.
    + static fn decode(descriptor: MessageDescriptor, data: local &[u8], file: ?FileDescriptor (null), registry: ?SchemaRegistry (null), preserve_unknown_fields: bool (false)) DynamicMessage !Error
    // Decodes a `DynamicMessage` from an existing `Reader` (preserving depth and DoS limits).
    + static fn decode_reader(descriptor: MessageDescriptor, r: Reader, file: ?FileDescriptor (null), registry: ?SchemaRegistry (null), preserve_unknown_fields: bool (false)) DynamicMessage !Error
    // Zero-copy decodes a `DynamicMessage` from a heap-backed byte slice `data`.
    + static fn decode_slice(descriptor: MessageDescriptor, data: &[u8], file: ?FileDescriptor (null), registry: ?SchemaRegistry (null), preserve_unknown_fields: bool (false)) DynamicMessage !Error
    // Encodes this dynamic message into protobuf wire bytes.
    + fn encode() String
    // Implements `ProtoMessage.encode_proto`.
    + fn encode_proto(w: Writer) void
    // Encodes this dynamic message directly into `buf`.
    + fn encode_to(buf: ByteBuffer) void
    // Returns true if `other` has the same schema and structurally equal fields and unknown bytes.
    + fn equals(other: DynamicMessage) bool
    // Deserializes canonical proto3 JSON text into a `DynamicMessage`.
    + static fn from_json(descriptor: MessageDescriptor, json_text: String, file: ?FileDescriptor (null), options: ?JsonOptions (null), registry: ?SchemaRegistry (null)) DynamicMessage !Error
    // Deserializes a `json.Value` into a `DynamicMessage`.
    + static fn from_json_value(descriptor: MessageDescriptor, val: Value, file: ?FileDescriptor (null), options: ?JsonOptions (null), registry: ?SchemaRegistry (null)) DynamicMessage !Error
    // Parses protobuf TextFormat (`textproto`) into a `DynamicMessage`.
    + static fn from_text(descriptor: MessageDescriptor, text: String, file: ?FileDescriptor (null), options: ?TextFormatOptions (null), registry: ?SchemaRegistry (null)) DynamicMessage !Error
    // Returns the `DynamicValue` for field `name`, or `null` if unset.
    + fn get(name: String) ?DynamicValue
    // Gets a `bool` field or `false` if unset.
    + fn get_bool(name: String) bool
    // Returns the parsed proto2 `[default = ...]` value for field `name`, or `null` if none was declared.
    + fn get_default_value(name: String) ?DynamicValue
    // Gets a `double` field or `0.0` if unset.
    + fn get_double(name: String) f64
    // Gets an `enum` numeric value or `0` if unset.
    + fn get_enum(name: String) i32
    // Returns the symbolic enum value name for field `name`, or `null` if unset or unknown.
    + fn get_enum_name(name: String) ?String
    // Gets a `float` field or `0.0` if unset.
    + fn get_float(name: String) f32
    // Gets an `int32` field or `0` if unset.
    + fn get_int32(name: String) i32
    // Gets an `int64` field or `0` if unset.
    + fn get_int64(name: String) i64
    // Gets a repeated list field (returns an empty array if unset).
    + fn get_list(name: String) Array[DynamicValue]
    // Gets a map field's entries (returns an empty array if unset).
    + fn get_map(name: String) Array[DynamicMapEntry]
    // Gets a submessage field or `null` if unset.
    + fn get_message(name: String) ?DynamicMessage
    // Gets a `string` or `bytes` field or `""` if unset.
    + fn get_string(name: String) String
    // Gets a `uint32` field or `0` if unset.
    + fn get_uint32(name: String) u32
    // Gets a `uint64` field or `0` if unset.
    + fn get_uint64(name: String) u64
    // Returns true if a field named `name` has been set on this message.
    + fn has(name: String) bool
    // Returns true if this message uses proto3 semantics (default when `file` is unset or proto3).
    + fn is_proto3() bool
    // Merges fields from `other` into this message following standard protobuf merge semantics.
    + fn merge_from(other: DynamicMessage) void !Error
    // Merges wire fields from `r` into this `DynamicMessage`.
    + fn merge_from_reader(r: Reader) void !Error
    // Creates an empty dynamic message for `descriptor`.
    + static fn new(descriptor: MessageDescriptor, file: ?FileDescriptor (null), registry: ?SchemaRegistry (null), preserve_unknown_fields: bool (false)) DynamicMessage
    // Returns the exact encoded Protocol Buffers wire size in bytes.
    + fn proto_size() uint
    // Sets field `name` to `value`, clearing sibling fields if `name` belongs to a `oneof`.
    + fn set(name: String, value: DynamicValue) void
    // Sets a `bool` field.
    + fn set_bool(name: String, v: bool) void
    // Sets a `bytes` field.
    + fn set_bytes(name: String, v: String) void
    // Sets a `double` field.
    + fn set_double(name: String, v: f64) void
    // Sets an `enum` field by numeric value.
    + fn set_enum(name: String, v: i32) void
    // Sets an `enum` field by its symbolic enum value name (e.g., `"STATUS_ACTIVE"`).
    + fn set_enum_by_name(name: String, value_name: String) void !Error
    // Sets a `float` field.
    + fn set_float(name: String, v: f32) void
    // Sets an `int32` field.
    + fn set_int32(name: String, v: i32) void
    // Sets an `int64` field.
    + fn set_int64(name: String, v: i64) void
    // Sets a repeated list field.
    + fn set_list(name: String, v: Array[DynamicValue]) void
    // Inserts or updates a key/value pair on a `map<K, V>` field.
    + fn set_map_entry(name: String, key: DynamicValue, value: DynamicValue) void
    // Sets a submessage field.
    + fn set_message(name: String, v: DynamicMessage) void
    // Sets a `string` field.
    + fn set_string(name: String, v: String) void
    // Sets a `uint32` field.
    + fn set_uint32(name: String, v: u32) void
    // Sets a `uint64` field.
    + fn set_uint64(name: String, v: u64) void
    // Serializes this dynamic message into canonical proto3 JSON text.
    + fn to_json(options: ?JsonOptions (null)) String
    // Converts this dynamic message into a canonical proto3 `json.Value`.
    + fn to_json_value(options: ?JsonOptions (null)) Value
    // Implements `ProtoMessage.to_proto_bytes`.
    + fn to_proto_bytes() String
    // Formats this dynamic message into protobuf TextFormat (`textproto`).
    + fn to_text(options: ?TextFormatOptions (null)) String
    // Validates this message recursively (verifies all proto2 `required` fields are set and, when `validate_utf8` is true, that all `string` fields contain valid RFC 3629 UTF-8).
    + fn validate(validate_utf8: bool (false)) void !Error
    // Returns the name of the currently set field inside `oneof_name`, or `null` if none is set.
    + fn which_oneof(oneof_name: String) ?String
}
```

### DynamicMessage

Schema-driven dynamic Protocol Buffers message that encodes and decodes without codegen.

#### descriptor

Schema descriptor for this message.

#### fields

Populated field values keyed by field name.

#### file

Optional enclosing `FileDescriptor` used to resolve sibling message and enum types.

#### preserve_unknown_fields

When true, unknown wire fields are captured into `unknown_fields` and re-emitted on encode.

#### registry

Optional `SchemaRegistry` used to resolve imported cross-file types and Well-Known Types.

#### unknown_fields

Raw wire bytes of preserved unknown fields (populated when `preserve_unknown_fields` is true).

#### clear

Removes field `name` from this message.

#### clear_all

Removes all fields and preserved unknown fields from this message.

#### clone

Returns a deep copy of this `DynamicMessage`.

#### decode

Decodes protobuf wire bytes into a `DynamicMessage` described by `descriptor`.

#### decode_reader

Decodes a `DynamicMessage` from an existing `Reader` (preserving depth and DoS limits).

#### decode_slice

Zero-copy decodes a `DynamicMessage` from a heap-backed byte slice `data`.

#### encode

Encodes this dynamic message into protobuf wire bytes.

#### encode_proto

Implements `ProtoMessage.encode_proto`.

#### encode_to

Encodes this dynamic message directly into `buf`.

#### equals

Returns true if `other` has the same schema and structurally equal fields and unknown bytes.

#### from_json

Deserializes canonical proto3 JSON text into a `DynamicMessage`.

#### from_json_value

Deserializes a `json.Value` into a `DynamicMessage`.

#### from_text

Parses protobuf TextFormat (`textproto`) into a `DynamicMessage`.

#### get

Returns the `DynamicValue` for field `name`, or `null` if unset.

#### get_bool

Gets a `bool` field or `false` if unset.

#### get_default_value

Returns the parsed proto2 `[default = ...]` value for field `name`, or `null` if none was declared.

#### get_double

Gets a `double` field or `0.0` if unset.

#### get_enum

Gets an `enum` numeric value or `0` if unset.

#### get_enum_name

Returns the symbolic enum value name for field `name`, or `null` if unset or unknown.

#### get_float

Gets a `float` field or `0.0` if unset.

#### get_int32

Gets an `int32` field or `0` if unset.

#### get_int64

Gets an `int64` field or `0` if unset.

#### get_list

Gets a repeated list field (returns an empty array if unset).

#### get_map

Gets a map field's entries (returns an empty array if unset).

#### get_message

Gets a submessage field or `null` if unset.

#### get_string

Gets a `string` or `bytes` field or `""` if unset.

#### get_uint32

Gets a `uint32` field or `0` if unset.

#### get_uint64

Gets a `uint64` field or `0` if unset.

#### has

Returns true if a field named `name` has been set on this message.

#### is_proto3

Returns true if this message uses proto3 semantics (default when `file` is unset or proto3).

#### merge_from

Merges fields from `other` into this message following standard protobuf merge semantics.

#### merge_from_reader

Merges wire fields from `r` into this `DynamicMessage`.

#### new

Creates an empty dynamic message for `descriptor`.

#### proto_size

Returns the exact encoded Protocol Buffers wire size in bytes.

#### set

Sets field `name` to `value`, clearing sibling fields if `name` belongs to a `oneof`.

#### set_bool

Sets a `bool` field.

#### set_bytes

Sets a `bytes` field.

#### set_double

Sets a `double` field.

#### set_enum

Sets an `enum` field by numeric value.

#### set_enum_by_name

Sets an `enum` field by its symbolic enum value name (e.g., `"STATUS_ACTIVE"`).

#### set_float

Sets a `float` field.

#### set_int32

Sets an `int32` field.

#### set_int64

Sets an `int64` field.

#### set_list

Sets a repeated list field.

#### set_map_entry

Inserts or updates a key/value pair on a `map<K, V>` field.

#### set_message

Sets a submessage field.

#### set_string

Sets a `string` field.

#### set_uint32

Sets a `uint32` field.

#### set_uint64

Sets a `uint64` field.

#### to_json

Serializes this dynamic message into canonical proto3 JSON text.

#### to_json_value

Converts this dynamic message into a canonical proto3 `json.Value`.

#### to_proto_bytes

Implements `ProtoMessage.to_proto_bytes`.

#### to_text

Formats this dynamic message into protobuf TextFormat (`textproto`).

#### validate

Validates this message recursively (verifies all proto2 `required` fields are set and, when
`validate_utf8` is true, that all `string` fields contain valid RFC 3629 UTF-8).

#### which_oneof

Returns the name of the currently set field inside `oneof_name`, or `null` if none is set.

```js
// Dynamically typed value stored in a `DynamicMessage`.
+ class DynamicValue {
    + bool_value: bool
    + double_value: f64
    + float_value: f32
    + int32_value: i32
    + int64_value: i64
    // Active value kind.
    + kind: DynamicKind
    + list_value: Array[DynamicValue]
    + map_value: Array[DynamicMapEntry]
    + message_value: ?DynamicMessage
    + string_value: String
    + uint32_value: u32
    + uint64_value: u64

    // Returns a deep copy of this `DynamicValue`.
    + fn clone() DynamicValue
    // Returns true if `other` is structurally equal to this `DynamicValue`.
    + fn equals(other: DynamicValue) bool
    // Creates a `bool` dynamic value.
    + static fn from_bool(v: bool) DynamicValue
    // Creates a `bytes` dynamic value.
    + static fn from_bytes(v: String) DynamicValue
    // Creates a `double` dynamic value.
    + static fn from_double(v: f64) DynamicValue
    // Creates an `enum` dynamic value from its numeric wire value.
    + static fn from_enum(v: i32) DynamicValue
    // Creates a `float` dynamic value.
    + static fn from_float(v: f32) DynamicValue
    // Creates an `int32` dynamic value.
    + static fn from_int32(v: i32) DynamicValue
    // Creates an `int64` dynamic value.
    + static fn from_int64(v: i64) DynamicValue
    // Creates a repeated-list dynamic value.
    + static fn from_list(items: Array[DynamicValue]) DynamicValue
    // Creates a map dynamic value.
    + static fn from_map(entries: Array[DynamicMapEntry]) DynamicValue
    // Creates a submessage dynamic value.
    + static fn from_message(v: DynamicMessage) DynamicValue
    // Creates a `string` dynamic value.
    + static fn from_string(v: String) DynamicValue
    // Creates a `uint32` dynamic value.
    + static fn from_uint32(v: u32) DynamicValue
    // Creates a `uint64` dynamic value.
    + static fn from_uint64(v: u64) DynamicValue
    // Returns true if two scalar keys are equal (used for map key deduplication).
    + fn key_equals(other: DynamicValue) bool
    // Looks up a string-keyed entry in a `map_val`, or returns `null`.
    + fn map_get_string(key: String) ?DynamicValue
}
```

### DynamicValue

Dynamically typed value stored in a `DynamicMessage`.

#### kind

Active value kind.

#### clone

Returns a deep copy of this `DynamicValue`.

#### equals

Returns true if `other` is structurally equal to this `DynamicValue`.

#### from_bool

Creates a `bool` dynamic value.

#### from_bytes

Creates a `bytes` dynamic value.

#### from_double

Creates a `double` dynamic value.

#### from_enum

Creates an `enum` dynamic value from its numeric wire value.

#### from_float

Creates a `float` dynamic value.

#### from_int32

Creates an `int32` dynamic value.

#### from_int64

Creates an `int64` dynamic value.

#### from_list

Creates a repeated-list dynamic value.

#### from_map

Creates a map dynamic value.

#### from_message

Creates a submessage dynamic value.

#### from_string

Creates a `string` dynamic value.

#### from_uint32

Creates a `uint32` dynamic value.

#### from_uint64

Creates a `uint64` dynamic value.

#### key_equals

Returns true if two scalar keys are equal (used for map key deduplication).

#### map_get_string

Looks up a string-keyed entry in a `map_val`, or returns `null`.

```js
// Well-Known Type `google.protobuf.Empty`: generic empty message.
+ class Empty is ProtoMessage {
    // No-op clear for `Empty`.
    + fn clear() void
    // Returns a new `Empty`.
    + fn clone() Empty
    // Decodes an `Empty` from wire bytes.
    + static fn decode_proto(data: local &[u8]) Empty !Error
    // Decodes an `Empty` from `r`.
    + static fn decode_proto_reader(r: Reader) Empty !Error
    // Decodes an `Empty` from a heap-backed byte slice.
    + static fn decode_proto_slice(data: &[u8]) Empty !Error
    // Encodes nothing (empty message).
    + fn encode_proto(w: Writer) void
    // Encodes nothing into `buf`.
    + fn encode_to(buf: ByteBuffer) void
    // Always returns `true`.
    + fn equals(other: Empty) bool
    // Parses JSON text into an `Empty`.
    + static fn from_json(text: String, options: ?JsonOptions (null)) Empty !Error
    // Parses a JSON object into an `Empty`.
    + static fn from_json_value(val: Value, options: ?JsonOptions (null)) Empty !Error
    // No-op merge for `Empty`.
    + fn merge_from(other: Empty) void
    // Skips any unknown wire fields from `r`.
    + fn merge_proto_reader(r: Reader) void !Error
    // Returns `0`.
    + fn proto_size() uint
    // Serializes this `Empty` as `"{}"`.
    + fn to_json(options: ?JsonOptions (null)) String
    // Converts this `Empty` to an empty JSON object `{}`.
    + fn to_json_value(options: ?JsonOptions (null)) Value
    // Returns `""`.
    + fn to_proto_bytes() String
}
```

### Empty

Well-Known Type `google.protobuf.Empty`: generic empty message.

#### clear

No-op clear for `Empty`.

#### clone

Returns a new `Empty`.

#### decode_proto

Decodes an `Empty` from wire bytes.

#### decode_proto_reader

Decodes an `Empty` from `r`.

#### decode_proto_slice

Decodes an `Empty` from a heap-backed byte slice.

#### encode_proto

Encodes nothing (empty message).

#### encode_to

Encodes nothing into `buf`.

#### equals

Always returns `true`.

#### from_json

Parses JSON text into an `Empty`.

#### from_json_value

Parses a JSON object into an `Empty`.

#### merge_from

No-op merge for `Empty`.

#### merge_proto_reader

Skips any unknown wire fields from `r`.

#### proto_size

Returns `0`.

#### to_json

Serializes this `Empty` as `"{}"`.

#### to_json_value

Converts this `Empty` to an empty JSON object `{}`.

#### to_proto_bytes

Returns `""`.

```js
// A parsed `.proto` `enum` definition.
+ class EnumDescriptor {
    // True when `option allow_alias = true;` was declared.
    + allow_alias: bool
    // Leading documentation comment, if any.
    + doc: String
    // Unqualified enum name.
    + name: String
    // Enum-level options.
    + options: Array[ProtoOption]
    // Reserved value names.
    + reserved_names: Array[String]
    // Reserved numeric ranges.
    + reserved_ranges: Array[ReservedRange]
    // Enum values in declaration order.
    + values: Array[EnumValueDescriptor]

    // Validates this enum definition (non-empty, proto3 zero-first rule, duplicate names/numbers, and reserved range/name collisions).
    + fn validate(is_proto3: bool (true)) void !Error
    // Finds an enum value by `name`, or returns `null`.
    + fn value_by_name(name: String) ?EnumValueDescriptor
    // Finds the first enum value matching `number`, or returns `null`.
    + fn value_by_number(number: i32) ?EnumValueDescriptor
}
```

### EnumDescriptor

A parsed `.proto` `enum` definition.

#### allow_alias

True when `option allow_alias = true;` was declared.

#### doc

Leading documentation comment, if any.

#### name

Unqualified enum name.

#### options

Enum-level options.

#### reserved_names

Reserved value names.

#### reserved_ranges

Reserved numeric ranges.

#### values

Enum values in declaration order.

#### validate

Validates this enum definition (non-empty, proto3 zero-first rule, duplicate names/numbers,
and reserved range/name collisions).

#### value_by_name

Finds an enum value by `name`, or returns `null`.

#### value_by_number

Finds the first enum value matching `number`, or returns `null`.

```js
// A single value inside a `.proto` `enum`.
+ class EnumValueDescriptor {
    // Leading documentation comment, if any.
    + doc: String
    // Enum value identifier (e.g., `STATUS_OK`).
    + name: String
    // Signed 32-bit wire number.
    + number: i32
    // Inline value options (e.g., `[deprecated = true]`).
    + options: Array[ProtoOption]
}
```

### EnumValueDescriptor

A single value inside a `.proto` `enum`.

#### doc

Leading documentation comment, if any.

#### name

Enum value identifier (e.g., `STATUS_OK`).

#### number

Signed 32-bit wire number.

#### options

Inline value options (e.g., `[deprecated = true]`).

```js
// Thrown when encoding, decoding, or parsing Protocol Buffers data fails.
+ union Error {
    truncated(String, uint)
    varint_overflow(String, uint)
    invalid_wire_type(String, uint)
    invalid_field_number(String, uint, uint, uint)
    wire_type_mismatch(String, uint)
    depth_limit(String, uint)
    length_overflow(String, uint)
    syntax_error(String, uint, uint, uint)
    unknown_type(String, uint)
    invalid_value(String, uint)

    // Returns the 1-based column number for `.proto` parse errors, or `0` for wire errors.
    + get column: uint
    // Returns the 1-based line number for `.proto` parse errors, or `0` for wire errors.
    + get line: uint
    // Returns the error description carried by any variant.
    + get message: String
    // Returns the byte offset associated with the error, or `0` if unavailable.
    + get offset: uint
    + fn to_string() String
}
```

### Error

Thrown when encoding, decoding, or parsing Protocol Buffers data fails.

- `truncated(message, offset)`: unexpected end of input while reading a wire value or payload.
- `varint_overflow(message, offset)`: a varint exceeded 10 bytes or overflowed 64 bits.
- `invalid_wire_type(message, offset)`: an unsupported or invalid wire type was encountered.
- `invalid_field_number(message, offset, line, column)`: a field number was 0 or exceeded the maximum (536,870,911).
- `wire_type_mismatch(message, offset)`: the wire type in the stream did not match the expected field type.
- `depth_limit(message, offset)`: nested submessages exceeded `MAX_DEPTH`.
- `length_overflow(message, offset)`: a length-delimited payload exceeded the available input or size bounds.
- `syntax_error(message, offset, line, column)`: invalid `.proto` schema syntax.
- `unknown_type(message, offset)`: a referenced message or enum descriptor could not be resolved.
- `invalid_value(message, offset)`: a value was incompatible with the target field type.

#### column

Returns the 1-based column number for `.proto` parse errors, or `0` for wire errors.

#### line

Returns the 1-based line number for `.proto` parse errors, or `0` for wire errors.

#### message

Returns the error description carried by any variant.

#### offset

Returns the byte offset associated with the error, or `0` if unavailable.

```js
// A parsed `.proto` `extend` block (commonly used for custom options).
+ class ExtendDescriptor {
    // Leading documentation comment, if any.
    + doc: String
    // Extended message type name (e.g., `google.protobuf.FieldOptions`).
    + extendee: String
    // Extension fields declared inside this `extend` block.
    + fields: Array[FieldDescriptor]
}
```

### ExtendDescriptor

A parsed `.proto` `extend` block (commonly used for custom options).

#### doc

Leading documentation comment, if any.

#### extendee

Extended message type name (e.g., `google.protobuf.FieldOptions`).

#### fields

Extension fields declared inside this `extend` block.

```js
// A parsed field inside a `.proto` `message` or `oneof`.
+ class FieldDescriptor {
    // Leading documentation comment, if any.
    + doc: String
    // True for `map<K, V>` fields.
    + is_map: bool
    // Field label (`none`, `optional`, or `repeated`).
    + label: FieldLabel
    // Map key scalar type when `is_map` is true.
    + map_key_type: String
    // Map value type when `is_map` is true.
    + map_value_type: String
    // Field name.
    + name: String
    // Field tag number (`1 ..= 536870911`).
    + number: u32
    // Enclosing `oneof` name, or empty string if not part of a `oneof`.
    + oneof_name: String
    // Field-level options (e.g., `[packed = true]`, `[deprecated = true]`).
    + options: Array[ProtoOption]
    // Protobuf type name (scalar, enum, message, or `"map<K, V>"`).
    + type_name: String

    // Returns the proto2 `[default = ...]` option value, or `null` if none was declared.
    + get default_value: ?String
    // Looks up a field option by name, or returns `null`.
    + fn get_option(name: String) ?String
    // Returns true if this field has `[deprecated = true]`.
    + get is_deprecated: bool
    // Returns true if this field belongs to a `oneof`.
    + get is_oneof: bool
    // Returns true if this field is marked `optional`.
    + get is_optional: bool
    // Returns true if this repeated field should be encoded packed (proto3 default for packable scalars unless `[packed = false]`).
    + get is_packed: bool
    // Returns true if this repeated field should be encoded packed under the given syntax (proto3 packs packable scalars by default unless `[packed = false]`; proto2 unpacks by default unless `[packed = true]`).
    + fn is_packed_for(is_proto3: bool) bool
    // Returns true if this field is `repeated` (and not a map).
    + get is_repeated: bool
    // Returns true if this field is marked `required` (proto2).
    + get is_required: bool
    // Returns the canonical ProtoJSON field name (`[json_name = "..."]` if declared, otherwise `lowerCamelCase`).
    + get json_name: String
}
```

### FieldDescriptor

A parsed field inside a `.proto` `message` or `oneof`.

#### doc

Leading documentation comment, if any.

#### is_map

True for `map<K, V>` fields.

#### label

Field label (`none`, `optional`, or `repeated`).

#### map_key_type

Map key scalar type when `is_map` is true.

#### map_value_type

Map value type when `is_map` is true.

#### name

Field name.

#### number

Field tag number (`1 ..= 536870911`).

#### oneof_name

Enclosing `oneof` name, or empty string if not part of a `oneof`.

#### options

Field-level options (e.g., `[packed = true]`, `[deprecated = true]`).

#### type_name

Protobuf type name (scalar, enum, message, or `"map<K, V>"`).

#### default_value

Returns the proto2 `[default = ...]` option value, or `null` if none was declared.

#### get_option

Looks up a field option by name, or returns `null`.

#### is_deprecated

Returns true if this field has `[deprecated = true]`.

#### is_oneof

Returns true if this field belongs to a `oneof`.

#### is_optional

Returns true if this field is marked `optional`.

#### is_packed

Returns true if this repeated field should be encoded packed (proto3 default for packable scalars unless `[packed = false]`).

#### is_packed_for

Returns true if this repeated field should be encoded packed under the given syntax
(proto3 packs packable scalars by default unless `[packed = false]`; proto2 unpacks by
default unless `[packed = true]`).

#### is_repeated

Returns true if this field is `repeated` (and not a map).

#### is_required

Returns true if this field is marked `required` (proto2).

#### json_name

Returns the canonical ProtoJSON field name (`[json_name = "..."]` if declared, otherwise `lowerCamelCase`).

```js
// Well-Known Type `google.protobuf.FieldMask`: set of symbolic field paths.
+ class FieldMask is ProtoMessage {
    // Field mask paths (e.g., `"user.display_name"`).
    + paths: Array[String]

    // Copies only the fields selected by this `FieldMask` from `src` into `dst`.
    + fn apply_to(src: DynamicMessage, dst: DynamicMessage) void
    // Clears all paths from this `FieldMask`.
    + fn clear() void
    // Returns a copy of this `FieldMask`.
    + fn clone() FieldMask
    // Returns true if `path` is present in `this.paths` (or covered by a parent prefix path).
    + fn contains(path: String) bool
    // Decodes a `FieldMask` from wire bytes.
    + static fn decode_proto(data: local &[u8]) FieldMask !Error
    // Decodes a `FieldMask` from `r`.
    + static fn decode_proto_reader(r: Reader) FieldMask !Error
    // Decodes a `FieldMask` from a heap-backed byte slice.
    + static fn decode_proto_slice(data: &[u8]) FieldMask !Error
    // Encodes this `FieldMask` into `w`.
    + fn encode_proto(w: Writer) void
    // Encodes this `FieldMask` directly into `buf`.
    + fn encode_to(buf: ByteBuffer) void
    // Returns true if `other` has the exact same `paths` in order.
    + fn equals(other: FieldMask) bool
    // Decodes canonical proto3 JSON text into a `FieldMask`.
    + static fn from_json(text: String, options: ?JsonOptions (null)) FieldMask !Error
    // Decodes a canonical proto3 comma-separated JSON string into a `FieldMask`.
    + static fn from_json_value(val: Value, options: ?JsonOptions (null)) FieldMask !Error
    // Creates a `FieldMask` from `paths`.
    + static fn from_paths(paths: Array[String]) FieldMask
    // Validates that every path in this `FieldMask` resolves to a valid field in `desc`.
    + fn is_valid(desc: MessageDescriptor, file: ?FileDescriptor (null), registry: ?SchemaRegistry (null)) bool
    // Appends all paths from `other` into this `FieldMask`.
    + fn merge_from(other: FieldMask) void
    // Merges protobuf wire fields from `r`.
    + fn merge_proto_reader(r: Reader) void !Error
    // Returns a deduplicated `FieldMask` with redundant child paths removed (when a parent path is present).
    + fn normalize() FieldMask
    // Returns the encoded protobuf wire size in bytes.
    + fn proto_size() uint
    // Serializes this `FieldMask` into canonical proto3 JSON text.
    + fn to_json(options: ?JsonOptions (null)) String
    // Converts this `FieldMask` into its canonical proto3 comma-separated camelCase JSON string.
    + fn to_json_value(options: ?JsonOptions (null)) Value
    // Encodes this `FieldMask` into protobuf wire bytes.
    + fn to_proto_bytes() String
}
```

### FieldMask

Well-Known Type `google.protobuf.FieldMask`: set of symbolic field paths.

#### paths

Field mask paths (e.g., `"user.display_name"`).

#### apply_to

Copies only the fields selected by this `FieldMask` from `src` into `dst`.

#### clear

Clears all paths from this `FieldMask`.

#### clone

Returns a copy of this `FieldMask`.

#### contains

Returns true if `path` is present in `this.paths` (or covered by a parent prefix path).

#### decode_proto

Decodes a `FieldMask` from wire bytes.

#### decode_proto_reader

Decodes a `FieldMask` from `r`.

#### decode_proto_slice

Decodes a `FieldMask` from a heap-backed byte slice.

#### encode_proto

Encodes this `FieldMask` into `w`.

#### encode_to

Encodes this `FieldMask` directly into `buf`.

#### equals

Returns true if `other` has the exact same `paths` in order.

#### from_json

Decodes canonical proto3 JSON text into a `FieldMask`.

#### from_json_value

Decodes a canonical proto3 comma-separated JSON string into a `FieldMask`.

#### from_paths

Creates a `FieldMask` from `paths`.

#### is_valid

Validates that every path in this `FieldMask` resolves to a valid field in `desc`.

#### merge_from

Appends all paths from `other` into this `FieldMask`.

#### merge_proto_reader

Merges protobuf wire fields from `r`.

#### normalize

Returns a deduplicated `FieldMask` with redundant child paths removed (when a parent path is present).

#### proto_size

Returns the encoded protobuf wire size in bytes.

#### to_json

Serializes this `FieldMask` into canonical proto3 JSON text.

#### to_json_value

Converts this `FieldMask` into its canonical proto3 comma-separated camelCase JSON string.

#### to_proto_bytes

Encodes this `FieldMask` into protobuf wire bytes.

```js
// Root AST representing a parsed `.proto` file.
+ class FileDescriptor {
    // Leading file-level documentation comment, if any.
    + doc: String
    // Top-level `enum` definitions.
    + enums: Array[EnumDescriptor]
    // Top-level `extend` blocks.
    + extensions: Array[ExtendDescriptor]
    // `import` statements.
    + imports: Array[ImportDescriptor]
    // Top-level `message` definitions.
    + messages: Array[MessageDescriptor]
    // File name or import path, if known.
    + name: String
    // File-level `option` declarations.
    + options: Array[ProtoOption]
    // Declared `package` name, or empty string if omitted.
    + package_name: String
    // Top-level `service` definitions.
    + services: Array[ServiceDescriptor]
    // Declared syntax version (e.g., `"proto3"` or `"proto2"`).
    + syntax: String

    // Finds an enum by unqualified, dotted nested, or package-qualified name.
    + fn find_enum(name: String) ?EnumDescriptor
    // Finds a message by unqualified, dotted nested, or package-qualified name.
    + fn find_message(name: String) ?MessageDescriptor
    // Returns the enclosing message scope path (e.g., `["Outer", "Inner"]`) for `target`, or `null` if `target` does not belong to this file.
    + fn find_message_scope(target: MessageDescriptor) ?Array[String]
    // Decodes a binary `google.protobuf.FileDescriptorProto` wire message into a `FileDescriptor`.
    + static fn from_descriptor_proto_bytes(data: local &[u8]) FileDescriptor !Error
    // Looks up a file-level option by name, or returns `null`.
    + fn get_option(name: String) ?String
    // Returns true if this file declares `syntax = "proto2"`.
    + get is_proto2: bool
    // Returns true if this file uses proto3 semantics (default when `syntax` is `"proto3"` or empty).
    + get is_proto3: bool
    // Resolves an enum type name starting from an enclosing message `scope` (innermost outward), following protobuf lexical scoping rules.
    + fn resolve_enum_in_scope(name: String, scope: Array[String]) ?EnumDescriptor
    // Resolves a message type name starting from an enclosing message `scope` (innermost outward), following protobuf lexical scoping rules.
    + fn resolve_message_in_scope(name: String, scope: Array[String]) ?MessageDescriptor
    // Encodes this file as a binary `google.protobuf.FileDescriptorProto` wire message.
    + fn to_descriptor_proto_bytes(registry: ?SchemaRegistry (null)) String
    // Validates all messages and enums in this file for duplicate names/numbers, reserved range/name collisions, invalid field numbers, and proto3 enum zero-value rules.
    + fn validate() void !Error
}
```

### FileDescriptor

Root AST representing a parsed `.proto` file.

#### doc

Leading file-level documentation comment, if any.

#### enums

Top-level `enum` definitions.

#### extensions

Top-level `extend` blocks.

#### imports

`import` statements.

#### messages

Top-level `message` definitions.

#### name

File name or import path, if known.

#### options

File-level `option` declarations.

#### package_name

Declared `package` name, or empty string if omitted.

#### services

Top-level `service` definitions.

#### syntax

Declared syntax version (e.g., `"proto3"` or `"proto2"`).

#### find_enum

Finds an enum by unqualified, dotted nested, or package-qualified name.

#### find_message

Finds a message by unqualified, dotted nested, or package-qualified name.

#### find_message_scope

Returns the enclosing message scope path (e.g., `["Outer", "Inner"]`) for `target`,
or `null` if `target` does not belong to this file.

#### from_descriptor_proto_bytes

Decodes a binary `google.protobuf.FileDescriptorProto` wire message into a `FileDescriptor`.

#### get_option

Looks up a file-level option by name, or returns `null`.

#### is_proto2

Returns true if this file declares `syntax = "proto2"`.

#### is_proto3

Returns true if this file uses proto3 semantics (default when `syntax` is `"proto3"` or empty).

#### resolve_enum_in_scope

Resolves an enum type name starting from an enclosing message `scope` (innermost outward),
following protobuf lexical scoping rules.

#### resolve_message_in_scope

Resolves a message type name starting from an enclosing message `scope` (innermost outward),
following protobuf lexical scoping rules.

#### to_descriptor_proto_bytes

Encodes this file as a binary `google.protobuf.FileDescriptorProto` wire message.

#### validate

Validates all messages and enums in this file for duplicate names/numbers, reserved
range/name collisions, invalid field numbers, and proto3 enum zero-value rules.

```js
// Well-Known Type `google.protobuf.FloatValue`: wrapper message for `float`.
+ class FloatValue is ProtoMessage {
    + value: f32

    + fn clear() void
    + fn clone() FloatValue
    + static fn decode_proto(data: local &[u8]) FloatValue !Error
    + static fn decode_proto_reader(r: Reader) FloatValue !Error
    + static fn decode_proto_slice(data: &[u8]) FloatValue !Error
    + fn encode_proto(w: Writer) void
    + fn encode_to(buf: ByteBuffer) void
    + fn equals(other: FloatValue) bool
    + static fn from_json(text: String, options: ?JsonOptions (null)) FloatValue !Error
    + static fn from_json_value(val: Value, options: ?JsonOptions (null)) FloatValue !Error
    + fn merge_from(other: FloatValue) void
    + fn merge_proto_reader(r: Reader) void !Error
    + fn proto_size() uint
    + fn to_json(options: ?JsonOptions (null)) String
    + fn to_json_value(options: ?JsonOptions (null)) Value
    + fn to_proto_bytes() String
}
```

### FloatValue

Well-Known Type `google.protobuf.FloatValue`: wrapper message for `float`.

```js
// A `.proto` `import` declaration.
+ class ImportDescriptor {
    // True for `import public "..."`.
    + is_public: bool
    // True for `import weak "..."`.
    + is_weak: bool
    // Imported `.proto` path.
    + path: String
}
```

### ImportDescriptor

A `.proto` `import` declaration.

#### is_public

True for `import public "..."`.

#### is_weak

True for `import weak "..."`.

#### path

Imported `.proto` path.

```js
// Well-Known Type `google.protobuf.Int32Value`: wrapper message for `int32`.
+ class Int32Value is ProtoMessage {
    + value: i32

    + fn clear() void
    + fn clone() Int32Value
    + static fn decode_proto(data: local &[u8]) Int32Value !Error
    + static fn decode_proto_reader(r: Reader) Int32Value !Error
    + static fn decode_proto_slice(data: &[u8]) Int32Value !Error
    + fn encode_proto(w: Writer) void
    + fn encode_to(buf: ByteBuffer) void
    + fn equals(other: Int32Value) bool
    + static fn from_json(text: String, options: ?JsonOptions (null)) Int32Value !Error
    + static fn from_json_value(val: Value, options: ?JsonOptions (null)) Int32Value !Error
    + fn merge_from(other: Int32Value) void
    + fn merge_proto_reader(r: Reader) void !Error
    + fn proto_size() uint
    + fn to_json(options: ?JsonOptions (null)) String
    + fn to_json_value(options: ?JsonOptions (null)) Value
    + fn to_proto_bytes() String
}
```

### Int32Value

Well-Known Type `google.protobuf.Int32Value`: wrapper message for `int32`.

```js
// Well-Known Type `google.protobuf.Int64Value`: wrapper message for `int64`.
+ class Int64Value is ProtoMessage {
    + value: i64

    + fn clear() void
    + fn clone() Int64Value
    + static fn decode_proto(data: local &[u8]) Int64Value !Error
    + static fn decode_proto_reader(r: Reader) Int64Value !Error
    + static fn decode_proto_slice(data: &[u8]) Int64Value !Error
    + fn encode_proto(w: Writer) void
    + fn encode_to(buf: ByteBuffer) void
    + fn equals(other: Int64Value) bool
    + static fn from_json(text: String, options: ?JsonOptions (null)) Int64Value !Error
    + static fn from_json_value(val: Value, options: ?JsonOptions (null)) Int64Value !Error
    + fn merge_from(other: Int64Value) void
    + fn merge_proto_reader(r: Reader) void !Error
    + fn proto_size() uint
    + fn to_json(options: ?JsonOptions (null)) String
    + fn to_json_value(options: ?JsonOptions (null)) Value
    + fn to_proto_bytes() String
}
```

### Int64Value

Well-Known Type `google.protobuf.Int64Value`: wrapper message for `int64`.

```js
// Configuration options for canonical proto3 JSON serialization and deserialization.
+ class JsonOptions {
    // Emit proto3 default scalar values for implicit-presence fields.
    + emit_default_values: bool
    // Emit enum values as numeric integers instead of enum value names.
    + enums_as_ints: bool
    // Ignore unknown JSON object fields when decoding.
    + ignore_unknown_fields: bool
    // Format output with indentation and newlines.
    + pretty: bool
    // Emit original `.proto` field names (e.g., `snake_case`) instead of `lowerCamelCase`.
    + use_proto_names: bool
}
```

### JsonOptions

Configuration options for canonical proto3 JSON serialization and deserialization.

#### emit_default_values

Emit proto3 default scalar values for implicit-presence fields.

#### enums_as_ints

Emit enum values as numeric integers instead of enum value names.

#### ignore_unknown_fields

Ignore unknown JSON object fields when decoding.

#### pretty

Format output with indentation and newlines.

#### use_proto_names

Emit original `.proto` field names (e.g., `snake_case`) instead of `lowerCamelCase`.

```js
// Well-Known Type `google.protobuf.ListValue`: ordered list of dynamically typed `Value`s.
+ class ListValue is ProtoMessage {
    // Repeated list of dynamically typed values.
    + values: Array[Value]

    // Appends `v` to `values`.
    + fn append(v: Value) void
    // Clears all elements from `values`.
    + fn clear() void
    // Returns a deep copy of this `ListValue`.
    + fn clone() ListValue
    // Decodes a `ListValue` from wire bytes.
    + static fn decode_proto(data: local &[u8]) ListValue !Error
    // Decodes a `ListValue` from `r`.
    + static fn decode_proto_reader(r: Reader) ListValue !Error
    // Decodes a `ListValue` from a heap-backed byte slice.
    + static fn decode_proto_slice(data: &[u8]) ListValue !Error
    // Encodes this `ListValue` into `w`.
    + fn encode_proto(w: Writer) void
    // Encodes this `ListValue` directly into `buf`.
    + fn encode_to(buf: ByteBuffer) void
    // Returns true if `other` has equal elements in the same order.
    + fn equals(other: ListValue) bool
    // Decodes canonical proto3 JSON text into a `ListValue`.
    + static fn from_json(text: String, options: ?JsonOptions (null)) ListValue !Error
    // Decodes a JSON array into a `ListValue`.
    + static fn from_json_value(val: Value, options: ?JsonOptions (null)) ListValue !Error
    // Returns the number of elements in `values`.
    + get length: uint
    // Appends cloned elements from `other` into this `ListValue`.
    + fn merge_from(other: ListValue) void
    // Merges protobuf wire fields from `r`.
    + fn merge_proto_reader(r: Reader) void !Error
    // Returns the encoded protobuf wire size in bytes.
    + fn proto_size() uint
    // Serializes this `ListValue` as canonical proto3 JSON text.
    + fn to_json(options: ?JsonOptions (null)) String
    // Converts this `ListValue` into a canonical proto3 JSON array.
    + fn to_json_value(options: ?JsonOptions (null)) Value
    // Encodes this `ListValue` into protobuf wire bytes.
    + fn to_proto_bytes() String
}
```

### ListValue

Well-Known Type `google.protobuf.ListValue`: ordered list of dynamically typed `Value`s.

#### values

Repeated list of dynamically typed values.

#### append

Appends `v` to `values`.

#### clear

Clears all elements from `values`.

#### clone

Returns a deep copy of this `ListValue`.

#### decode_proto

Decodes a `ListValue` from wire bytes.

#### decode_proto_reader

Decodes a `ListValue` from `r`.

#### decode_proto_slice

Decodes a `ListValue` from a heap-backed byte slice.

#### encode_proto

Encodes this `ListValue` into `w`.

#### encode_to

Encodes this `ListValue` directly into `buf`.

#### equals

Returns true if `other` has equal elements in the same order.

#### from_json

Decodes canonical proto3 JSON text into a `ListValue`.

#### from_json_value

Decodes a JSON array into a `ListValue`.

#### length

Returns the number of elements in `values`.

#### merge_from

Appends cloned elements from `other` into this `ListValue`.

#### merge_proto_reader

Merges protobuf wire fields from `r`.

#### proto_size

Returns the encoded protobuf wire size in bytes.

#### to_json

Serializes this `ListValue` as canonical proto3 JSON text.

#### to_json_value

Converts this `ListValue` into a canonical proto3 JSON array.

#### to_proto_bytes

Encodes this `ListValue` into protobuf wire bytes.

```js
// A parsed `.proto` `message` definition.
+ class MessageDescriptor {
    // Leading documentation comment, if any.
    + doc: String
    // Declared proto2 `extensions` field-number ranges.
    + extension_ranges: Array[ReservedRange]
    // Nested `extend` blocks.
    + extensions: Array[ExtendDescriptor]
    // All fields declared in this message (including `oneof` member fields).
    + fields: Array[FieldDescriptor]
    // Unqualified message name.
    + name: String
    // Nested `enum` definitions.
    + nested_enums: Array[EnumDescriptor]
    // Nested `message` definitions.
    + nested_messages: Array[MessageDescriptor]
    // `oneof` groups declared in this message.
    + oneofs: Array[OneofDescriptor]
    // Message-level options.
    + options: Array[ProtoOption]
    // Reserved field names.
    + reserved_names: Array[String]
    // Reserved field number ranges.
    + reserved_ranges: Array[ReservedRange]

    // Finds a field by `name`, or returns `null`.
    + fn field_by_name(name: String) ?FieldDescriptor
    // Finds a field by tag `number`, or returns `null`.
    + fn field_by_number(number: u32) ?FieldDescriptor
    // Finds a nested enum by direct or dotted relative `name`, or returns `null`.
    + fn find_enum(name: String) ?EnumDescriptor
    // Finds a nested message by direct or dotted relative `name`, or returns `null`.
    + fn find_message(name: String) ?MessageDescriptor
    // Looks up a message option by name, or returns `null`.
    + fn get_option(name: String) ?String
    // Validates this message definition and all nested messages and enums.
    + fn validate(is_proto3: bool (true)) void !Error
}
```

### MessageDescriptor

A parsed `.proto` `message` definition.

#### doc

Leading documentation comment, if any.

#### extension_ranges

Declared proto2 `extensions` field-number ranges.

#### extensions

Nested `extend` blocks.

#### fields

All fields declared in this message (including `oneof` member fields).

#### name

Unqualified message name.

#### nested_enums

Nested `enum` definitions.

#### nested_messages

Nested `message` definitions.

#### oneofs

`oneof` groups declared in this message.

#### options

Message-level options.

#### reserved_names

Reserved field names.

#### reserved_ranges

Reserved field number ranges.

#### field_by_name

Finds a field by `name`, or returns `null`.

#### field_by_number

Finds a field by tag `number`, or returns `null`.

#### find_enum

Finds a nested enum by direct or dotted relative `name`, or returns `null`.

#### find_message

Finds a nested message by direct or dotted relative `name`, or returns `null`.

#### get_option

Looks up a message option by name, or returns `null`.

#### validate

Validates this message definition and all nested messages and enums.

```js
// A parsed `oneof` group inside a `.proto` `message`.
+ class OneofDescriptor {
    // Leading documentation comment, if any.
    + doc: String
    // Member fields belonging to this `oneof`.
    + fields: Array[FieldDescriptor]
    // Oneof group name.
    + name: String
    // Oneof-level options.
    + options: Array[ProtoOption]
}
```

### OneofDescriptor

A parsed `oneof` group inside a `.proto` `message`.

#### doc

Leading documentation comment, if any.

#### fields

Member fields belonging to this `oneof`.

#### name

Oneof group name.

#### options

Oneof-level options.

```js
// Interface implemented by generated and hand-written Protocol Buffers messages.
+ interface ProtoMessage {
    // Writes this message's fields into `w`.
    + fn encode_proto(w: Writer) void
    // Encodes this message into a wire-format byte string.
    + fn to_proto_bytes() String
}
```

### ProtoMessage

Interface implemented by generated and hand-written Protocol Buffers messages.

#### encode_proto

Writes this message's fields into `w`.

#### to_proto_bytes

Encodes this message into a wire-format byte string.

```js
// A `.proto` option entry (`name = value`).
+ class ProtoOption {
    // Option name (may include parenthesized custom option segments).
    + name: String
    // Raw or unquoted option value representation.
    + value: String
}
```

### ProtoOption

A `.proto` option entry (`name = value`).

#### name

Option name (may include parenthesized custom option segments).

#### value

Raw or unquoted option value representation.

```js
// Bounds- and depth-checked Protocol Buffers wire-format reader.
+ class Reader {
    // Current submessage nesting depth.
    + depth: uint
    // Maximum allowed submessage nesting depth.
    + max_depth: uint
    // Maximum allowed decoded elements across repeated/dynamic fields (`0` disables).
    + max_elements: uint
    // Maximum allowed byte length for a single length-delimited payload or frame (`0` disables).
    + max_message_bytes: uint
    // Current byte offset in `source`.
    + pos: uint
    // Source byte view.
    + source: &[u8]
    // When true, `read_string()` and `read_string_view()` enforce strict UTF-8 validation.
    + validate_utf8: bool

    // Accounts for one decoded element against `max_elements`, throwing `.length_overflow` when the configured DoS limit is exceeded.
    + fn count_element() void !Error
    // Verifies that the decoded wire type `actual` matches `expected`, throwing `.wire_type_mismatch` otherwise.
    + fn expect_wire_type(actual: WireType, expected: WireType) void !Error
    // Creates a new reader from any byte slice (including stack-local slices).
    + static fn from_bytes(data: local &[u8], max_depth: uint (MAX_DEPTH), max_elements: uint (DEFAULT_MAX_ELEMENTS), max_message_bytes: uint (DEFAULT_MAX_MESSAGE_BYTES), validate_utf8: bool (false)) Reader
    // Returns true when all bytes in the current reader slice have been consumed.
    + get is_eof: bool
    // Creates a new zero-copy reader over heap-backed `data`.
    + static fn new(data: &[u8], max_depth: uint (MAX_DEPTH), max_elements: uint (DEFAULT_MAX_ELEMENTS), max_message_bytes: uint (DEFAULT_MAX_MESSAGE_BYTES), validate_utf8: bool (false)) Reader
    // Reads the next `(field_number, wire_type)` tag, or returns `null` at EOF.
    + fn next_tag() ?(u32, WireType) !Error
    // Reads a protobuf `bool` varint.
    + fn read_bool() bool !Error
    // Reads a length-delimited byte slice as a `String`.
    + fn read_bytes() String !Error
    // Reads a length-delimited byte payload as a zero-copy view into `source`.
    + fn read_bytes_view() &[u8] !Error
    // Reads a varint-length-prefixed message frame as a zero-copy byte view, or returns `null` at EOF.
    + fn read_delimited_bytes() ?&[u8] !Error
    // Reads a varint-length-prefixed message frame as a bounded `Reader`, or returns `null` at EOF.
    + fn read_delimited_reader() ?Reader !Error
    // Reads an IEEE-754 64-bit little-endian `double`.
    + fn read_double() f64 !Error
    // Reads a protobuf `enum` value as a 32-bit signed integer.
    + fn read_enum() i32 !Error
    // Reads a 32-bit little-endian `fixed32` integer.
    + fn read_fixed32() u32 !Error
    // Reads a 64-bit little-endian `fixed64` integer.
    + fn read_fixed64() u64 !Error
    // Reads an IEEE-754 32-bit little-endian `float`.
    + fn read_float() f32 !Error
    // Reads a protobuf `int32` varint.
    + fn read_int32() i32 !Error
    // Reads a protobuf `int64` varint.
    + fn read_int64() i64 !Error
    // Reads a packed repeated `bool` field.
    + fn read_packed_bool() Array[bool] !Error
    // Appends a packed repeated `bool` field into `out`.
    + fn read_packed_bool_into(out: Array[bool]) void !Error
    // Reads a packed repeated `double` field.
    + fn read_packed_double() Array[f64] !Error
    // Appends a packed repeated `double` field into `out`.
    + fn read_packed_double_into(out: Array[f64]) void !Error
    // Reads a packed repeated `enum` field.
    + fn read_packed_enum() Array[i32] !Error
    // Appends a packed repeated `enum` field into `out`.
    + fn read_packed_enum_into(out: Array[i32]) void !Error
    // Reads a packed repeated `fixed32` field.
    + fn read_packed_fixed32() Array[u32] !Error
    // Appends a packed repeated `fixed32` field into `out`.
    + fn read_packed_fixed32_into(out: Array[u32]) void !Error
    // Reads a packed repeated `fixed64` field.
    + fn read_packed_fixed64() Array[u64] !Error
    // Appends a packed repeated `fixed64` field into `out`.
    + fn read_packed_fixed64_into(out: Array[u64]) void !Error
    // Reads a packed repeated `float` field.
    + fn read_packed_float() Array[f32] !Error
    // Appends a packed repeated `float` field into `out`.
    + fn read_packed_float_into(out: Array[f32]) void !Error
    // Reads a packed repeated `int32` field.
    + fn read_packed_int32() Array[i32] !Error
    // Appends a packed repeated `int32` field into `out`.
    + fn read_packed_int32_into(out: Array[i32]) void !Error
    // Reads a packed repeated `int64` field.
    + fn read_packed_int64() Array[i64] !Error
    // Appends a packed repeated `int64` field into `out`.
    + fn read_packed_int64_into(out: Array[i64]) void !Error
    // Reads a packed repeated `sfixed32` field.
    + fn read_packed_sfixed32() Array[i32] !Error
    // Appends a packed repeated `sfixed32` field into `out`.
    + fn read_packed_sfixed32_into(out: Array[i32]) void !Error
    // Reads a packed repeated `sfixed64` field.
    + fn read_packed_sfixed64() Array[i64] !Error
    // Appends a packed repeated `sfixed64` field into `out`.
    + fn read_packed_sfixed64_into(out: Array[i64]) void !Error
    // Reads a packed repeated `sint32` field.
    + fn read_packed_sint32() Array[i32] !Error
    // Appends a packed repeated `sint32` field into `out`.
    + fn read_packed_sint32_into(out: Array[i32]) void !Error
    // Reads a packed repeated `sint64` field.
    + fn read_packed_sint64() Array[i64] !Error
    // Appends a packed repeated `sint64` field into `out`.
    + fn read_packed_sint64_into(out: Array[i64]) void !Error
    // Reads a packed repeated `uint32` field.
    + fn read_packed_uint32() Array[u32] !Error
    // Appends a packed repeated `uint32` field into `out`.
    + fn read_packed_uint32_into(out: Array[u32]) void !Error
    // Reads a packed repeated `uint64` field.
    + fn read_packed_uint64() Array[u64] !Error
    // Appends a packed repeated `uint64` field into `out`.
    + fn read_packed_uint64_into(out: Array[u64]) void !Error
    // Reads the raw wire payload bytes for a field of wire type `wt` without copying.
    + fn read_raw_field(wt: WireType) &[u8] !Error
    // Reads a 32-bit little-endian `sfixed32` integer.
    + fn read_sfixed32() i32 !Error
    // Reads a 64-bit little-endian `sfixed64` integer.
    + fn read_sfixed64() i64 !Error
    // Reads a ZigZag-encoded `sint32` varint.
    + fn read_sint32() i32 !Error
    // Reads a ZigZag-encoded `sint64` varint.
    + fn read_sint64() i64 !Error
    // Reads a length-delimited UTF-8 `string` field.
    + fn read_string() String !Error
    // Reads a length-delimited `string` field as a zero-copy byte view.
    + fn read_string_view() &[u8] !Error
    // Reads a length-delimited submessage and returns a bounded sub-`Reader` with incremented depth.
    + fn read_submessage() Reader !Error
    // Reads a protobuf `uint32` varint.
    + fn read_uint32() u32 !Error
    // Reads a protobuf `uint64` varint.
    + fn read_uint64() u64 !Error
    // Reads a length-delimited `string` field, always validating UTF-8.
    + fn read_utf8_string() String !Error
    // Reads a length-delimited `string` field as a zero-copy view, always validating UTF-8.
    + fn read_utf8_string_view() &[u8] !Error
    // Reads a base-128 varint up to 64 bits.
    + fn read_varint() u64 !Error
    // Returns the number of unread bytes remaining.
    + get remaining: uint
    // Rebinds this reader to a new heap-backed slice `data` and resets offset, depth, and element count while preserving configured limits and `validate_utf8`.
    + fn reset(data: &[u8]) void
    // Rebinds this reader to any byte slice (including stack-local slices) and resets offset, depth, and element count while preserving configured limits and `validate_utf8`.
    + fn reset_bytes(data: local &[u8]) void
    // Skips an unknown field's value according to its `wire_type`.
    + fn skip_field(wire_type: WireType) void !Error
}
```

### Reader

Bounds- and depth-checked Protocol Buffers wire-format reader.

#### depth

Current submessage nesting depth.

#### max_depth

Maximum allowed submessage nesting depth.

#### max_elements

Maximum allowed decoded elements across repeated/dynamic fields (`0` disables).

#### max_message_bytes

Maximum allowed byte length for a single length-delimited payload or frame (`0` disables).

#### pos

Current byte offset in `source`.

#### source

Source byte view.

#### validate_utf8

When true, `read_string()` and `read_string_view()` enforce strict UTF-8 validation.

#### count_element

Accounts for one decoded element against `max_elements`, throwing `.length_overflow`
when the configured DoS limit is exceeded.

#### expect_wire_type

Verifies that the decoded wire type `actual` matches `expected`, throwing
`.wire_type_mismatch` otherwise.

#### from_bytes

Creates a new reader from any byte slice (including stack-local slices).

#### is_eof

Returns true when all bytes in the current reader slice have been consumed.

#### new

Creates a new zero-copy reader over heap-backed `data`.

#### next_tag

Reads the next `(field_number, wire_type)` tag, or returns `null` at EOF.

#### read_bool

Reads a protobuf `bool` varint.

#### read_bytes

Reads a length-delimited byte slice as a `String`.

#### read_bytes_view

Reads a length-delimited byte payload as a zero-copy view into `source`.

#### read_delimited_bytes

Reads a varint-length-prefixed message frame as a zero-copy byte view, or returns `null` at EOF.

#### read_delimited_reader

Reads a varint-length-prefixed message frame as a bounded `Reader`, or returns `null` at EOF.

#### read_double

Reads an IEEE-754 64-bit little-endian `double`.

#### read_enum

Reads a protobuf `enum` value as a 32-bit signed integer.

#### read_fixed32

Reads a 32-bit little-endian `fixed32` integer.

#### read_fixed64

Reads a 64-bit little-endian `fixed64` integer.

#### read_float

Reads an IEEE-754 32-bit little-endian `float`.

#### read_int32

Reads a protobuf `int32` varint.

#### read_int64

Reads a protobuf `int64` varint.

#### read_packed_bool

Reads a packed repeated `bool` field.

#### read_packed_bool_into

Appends a packed repeated `bool` field into `out`.

#### read_packed_double

Reads a packed repeated `double` field.

#### read_packed_double_into

Appends a packed repeated `double` field into `out`.

#### read_packed_enum

Reads a packed repeated `enum` field.

#### read_packed_enum_into

Appends a packed repeated `enum` field into `out`.

#### read_packed_fixed32

Reads a packed repeated `fixed32` field.

#### read_packed_fixed32_into

Appends a packed repeated `fixed32` field into `out`.

#### read_packed_fixed64

Reads a packed repeated `fixed64` field.

#### read_packed_fixed64_into

Appends a packed repeated `fixed64` field into `out`.

#### read_packed_float

Reads a packed repeated `float` field.

#### read_packed_float_into

Appends a packed repeated `float` field into `out`.

#### read_packed_int32

Reads a packed repeated `int32` field.

#### read_packed_int32_into

Appends a packed repeated `int32` field into `out`.

#### read_packed_int64

Reads a packed repeated `int64` field.

#### read_packed_int64_into

Appends a packed repeated `int64` field into `out`.

#### read_packed_sfixed32

Reads a packed repeated `sfixed32` field.

#### read_packed_sfixed32_into

Appends a packed repeated `sfixed32` field into `out`.

#### read_packed_sfixed64

Reads a packed repeated `sfixed64` field.

#### read_packed_sfixed64_into

Appends a packed repeated `sfixed64` field into `out`.

#### read_packed_sint32

Reads a packed repeated `sint32` field.

#### read_packed_sint32_into

Appends a packed repeated `sint32` field into `out`.

#### read_packed_sint64

Reads a packed repeated `sint64` field.

#### read_packed_sint64_into

Appends a packed repeated `sint64` field into `out`.

#### read_packed_uint32

Reads a packed repeated `uint32` field.

#### read_packed_uint32_into

Appends a packed repeated `uint32` field into `out`.

#### read_packed_uint64

Reads a packed repeated `uint64` field.

#### read_packed_uint64_into

Appends a packed repeated `uint64` field into `out`.

#### read_raw_field

Reads the raw wire payload bytes for a field of wire type `wt` without copying.

#### read_sfixed32

Reads a 32-bit little-endian `sfixed32` integer.

#### read_sfixed64

Reads a 64-bit little-endian `sfixed64` integer.

#### read_sint32

Reads a ZigZag-encoded `sint32` varint.

#### read_sint64

Reads a ZigZag-encoded `sint64` varint.

#### read_string

Reads a length-delimited UTF-8 `string` field.

Validates UTF-8 when `this.validate_utf8` is enabled; use `read_utf8_string()` to always
enforce UTF-8 validation.

#### read_string_view

Reads a length-delimited `string` field as a zero-copy byte view.

Validates UTF-8 when `this.validate_utf8` is enabled.

#### read_submessage

Reads a length-delimited submessage and returns a bounded sub-`Reader` with incremented depth.

Throws `.depth_limit` when nesting depth exceeds `max_depth`.

#### read_uint32

Reads a protobuf `uint32` varint.

#### read_uint64

Reads a protobuf `uint64` varint.

#### read_utf8_string

Reads a length-delimited `string` field, always validating UTF-8.

#### read_utf8_string_view

Reads a length-delimited `string` field as a zero-copy view, always validating UTF-8.

#### read_varint

Reads a base-128 varint up to 64 bits.

Throws `.truncated` on premature EOF and `.varint_overflow` if the varint exceeds 64 bits.

#### remaining

Returns the number of unread bytes remaining.

#### reset

Rebinds this reader to a new heap-backed slice `data` and resets offset, depth, and
element count while preserving configured limits and `validate_utf8`.

#### reset_bytes

Rebinds this reader to any byte slice (including stack-local slices) and resets offset,
depth, and element count while preserving configured limits and `validate_utf8`.

#### skip_field

Skips an unknown field's value according to its `wire_type`.

```js
// An inclusive reserved field-number range (`start` ..= `end`).
+ class ReservedRange {
    // Last reserved number (inclusive).
    + end: i32
    // First reserved number (inclusive).
    + start: i32
}
```

### ReservedRange

An inclusive reserved field-number range (`start` ..= `end`).

#### end

Last reserved number (inclusive).

#### start

First reserved number (inclusive).

```js
// A parsed `rpc` method inside a `.proto` `service`.
+ class RpcDescriptor {
    // True if the request type is marked `stream`.
    + client_streaming: bool
    // Leading documentation comment, if any.
    + doc: String
    // Request message type name.
    + input_type: String
    // Method name.
    + name: String
    // RPC-level options.
    + options: Array[ProtoOption]
    // Response message type name.
    + output_type: String
    // True if the response type is marked `stream`.
    + server_streaming: bool
}
```

### RpcDescriptor

A parsed `rpc` method inside a `.proto` `service`.

#### client_streaming

True if the request type is marked `stream`.

#### doc

Leading documentation comment, if any.

#### input_type

Request message type name.

#### name

Method name.

#### options

RPC-level options.

#### output_type

Response message type name.

#### server_streaming

True if the response type is marked `stream`.

```js
// Multi-file Protocol Buffers schema registry (`FileDescriptorSet`) supporting cross-file import resolution, protobuf lexical type scoping, and built-in Google Well-Known Types.
+ class SchemaRegistry {
    // Import paths corresponding to `files`.
    + file_paths: Array[String]
    // Registered `.proto` files in registration order.
    + files: Array[FileDescriptor]
    // Automatically resolve built-in `google/protobuf/*.proto` Well-Known Types when imported.
    + include_well_known: bool

    // Decodes a binary `google.protobuf.FileDescriptorSet` and registers all files in this registry.
    + fn add_descriptor_set_bytes(data: local &[u8]) void !Error
    // Registers a parsed `FileDescriptor` under `path` and indexes all of its messages, enums, and services.
    + fn add_file(path: String, file: FileDescriptor) void
    // Parses `.proto` `source`, registers it under `path`, and returns the `FileDescriptor`.
    + fn add_source(path: String, source: String) FileDescriptor !Error
    // Returns the `FileDescriptor` that defines the fully-qualified type `full_name`, or `null`.
    + fn file_for_type(full_name: String) ?FileDescriptor
    // Looks up an enum by fully-qualified protobuf name (with or without leading `.`).
    + fn find_enum(full_name: String) ?EnumDescriptor
    // Looks up a message by fully-qualified protobuf name (with or without leading `.`).
    + fn find_message(full_name: String) ?MessageDescriptor
    // Looks up a service by fully-qualified protobuf name (with or without leading `.`).
    + fn find_service(full_name: String) ?ServiceDescriptor
    // Decodes a binary `google.protobuf.FileDescriptorSet` into a new `SchemaRegistry`.
    + static fn from_descriptor_set_bytes(data: local &[u8], include_well_known: bool (true)) SchemaRegistry !Error
    // Returns a previously registered `FileDescriptor` by `path`, or `null`.
    + fn get_file(path: String) ?FileDescriptor
    // Loads a `.proto` file from disk, resolving all `import` statements across `include_paths` and built-in Well-Known Types.
    + fn load_file(path: String, include_paths: ?Array[String] (null)) FileDescriptor !Error
    // Creates a new schema registry.
    + static fn new(include_well_known: bool (true)) SchemaRegistry
    // Resolves an enum type name from `from_file` and enclosing message `scope` according to protobuf lexical scoping rules.
    + fn resolve_enum(type_name: String, from_file: ?FileDescriptor (null), scope: ?Array[String] (null)) ?EnumDescriptor
    // Resolves an enum type name to its canonical fully-qualified protobuf name (no leading `.`).
    + fn resolve_enum_full_name(type_name: String, from_file: ?FileDescriptor (null), scope: ?Array[String] (null)) ?String
    // Resolves a message type name from `from_file` and enclosing message `scope` according to protobuf lexical scoping rules (innermost enclosing message outward, then package scopes outward, then root).
    + fn resolve_message(type_name: String, from_file: ?FileDescriptor (null), scope: ?Array[String] (null)) ?MessageDescriptor
    // Resolves a message type name to its canonical fully-qualified protobuf name (no leading `.`).
    + fn resolve_message_full_name(type_name: String, from_file: ?FileDescriptor (null), scope: ?Array[String] (null)) ?String
    // Encodes all files registered in this registry into a binary `google.protobuf.FileDescriptorSet`.
    + fn to_descriptor_set_bytes() String
    // Validates all registered files and verifies that every referenced field and map value type resolves to a known scalar, enum, or message type.
    + fn validate_all() void !Error
}
```

### SchemaRegistry

Multi-file Protocol Buffers schema registry (`FileDescriptorSet`) supporting cross-file
import resolution, protobuf lexical type scoping, and built-in Google Well-Known Types.

#### file_paths

Import paths corresponding to `files`.

#### files

Registered `.proto` files in registration order.

#### include_well_known

Automatically resolve built-in `google/protobuf/*.proto` Well-Known Types when imported.

#### add_descriptor_set_bytes

Decodes a binary `google.protobuf.FileDescriptorSet` and registers all files in this registry.

#### add_file

Registers a parsed `FileDescriptor` under `path` and indexes all of its messages, enums, and services.

#### add_source

Parses `.proto` `source`, registers it under `path`, and returns the `FileDescriptor`.

#### file_for_type

Returns the `FileDescriptor` that defines the fully-qualified type `full_name`, or `null`.

#### find_enum

Looks up an enum by fully-qualified protobuf name (with or without leading `.`).

#### find_message

Looks up a message by fully-qualified protobuf name (with or without leading `.`).

#### find_service

Looks up a service by fully-qualified protobuf name (with or without leading `.`).

#### from_descriptor_set_bytes

Decodes a binary `google.protobuf.FileDescriptorSet` into a new `SchemaRegistry`.

#### get_file

Returns a previously registered `FileDescriptor` by `path`, or `null`.

#### load_file

Loads a `.proto` file from disk, resolving all `import` statements across `include_paths`
and built-in Well-Known Types.

#### new

Creates a new schema registry.

#### resolve_enum

Resolves an enum type name from `from_file` and enclosing message `scope` according to
protobuf lexical scoping rules.

#### resolve_enum_full_name

Resolves an enum type name to its canonical fully-qualified protobuf name (no leading `.`).

#### resolve_message

Resolves a message type name from `from_file` and enclosing message `scope` according to
protobuf lexical scoping rules (innermost enclosing message outward, then package scopes
outward, then root).

#### resolve_message_full_name

Resolves a message type name to its canonical fully-qualified protobuf name (no leading `.`).

#### to_descriptor_set_bytes

Encodes all files registered in this registry into a binary `google.protobuf.FileDescriptorSet`.

#### validate_all

Validates all registered files and verifies that every referenced field and map value type
resolves to a known scalar, enum, or message type.

```js
// A parsed `.proto` `service` definition.
+ class ServiceDescriptor {
    // Leading documentation comment, if any.
    + doc: String
    // RPC methods in declaration order.
    + methods: Array[RpcDescriptor]
    // Service name.
    + name: String
    // Service-level options.
    + options: Array[ProtoOption]

    // Finds an RPC method by `name`, or returns `null`.
    + fn method_by_name(name: String) ?RpcDescriptor
    // Validates this service definition (checks for duplicate RPC method names).
    + fn validate() void !Error
}
```

### ServiceDescriptor

A parsed `.proto` `service` definition.

#### doc

Leading documentation comment, if any.

#### methods

RPC methods in declaration order.

#### name

Service name.

#### options

Service-level options.

#### method_by_name

Finds an RPC method by `name`, or returns `null`.

#### validate

Validates this service definition (checks for duplicate RPC method names).

```js
// Well-Known Type `google.protobuf.StringValue`: wrapper message for `string`.
+ class StringValue is ProtoMessage {
    + value: String

    + fn clear() void
    + fn clone() StringValue
    + static fn decode_proto(data: local &[u8]) StringValue !Error
    + static fn decode_proto_reader(r: Reader) StringValue !Error
    + static fn decode_proto_slice(data: &[u8]) StringValue !Error
    + fn encode_proto(w: Writer) void
    + fn encode_to(buf: ByteBuffer) void
    + fn equals(other: StringValue) bool
    + static fn from_json(text: String, options: ?JsonOptions (null)) StringValue !Error
    + static fn from_json_value(val: Value, options: ?JsonOptions (null)) StringValue !Error
    + fn merge_from(other: StringValue) void
    + fn merge_proto_reader(r: Reader) void !Error
    + fn proto_size() uint
    + fn to_json(options: ?JsonOptions (null)) String
    + fn to_json_value(options: ?JsonOptions (null)) Value
    + fn to_proto_bytes() String
}
```

### StringValue

Well-Known Type `google.protobuf.StringValue`: wrapper message for `string`.

```js
// Well-Known Type `google.protobuf.Struct`: structured key-value JSON-like object.
+ class Struct is ProtoMessage {
    // Unordered map of dynamically typed values.
    + fields: Map[Value]

    // Removes all entries from `fields`.
    + fn clear() void
    // Returns a deep copy of this `Struct`.
    + fn clone() Struct
    // Decodes a `Struct` from wire bytes.
    + static fn decode_proto(data: local &[u8]) Struct !Error
    // Decodes a `Struct` from `r`.
    + static fn decode_proto_reader(r: Reader) Struct !Error
    // Decodes a `Struct` from a heap-backed byte slice.
    + static fn decode_proto_slice(data: &[u8]) Struct !Error
    // Encodes this `Struct` into `w`.
    + fn encode_proto(w: Writer) void
    // Encodes this `Struct` directly into `buf`.
    + fn encode_to(buf: ByteBuffer) void
    // Returns true if `other` has identical keys and equal `Value`s.
    + fn equals(other: Struct) bool
    // Decodes canonical proto3 JSON text into a `Struct`.
    + static fn from_json(text: String, options: ?JsonOptions (null)) Struct !Error
    // Decodes a JSON object into a `Struct`.
    + static fn from_json_value(val: Value, options: ?JsonOptions (null)) Struct !Error
    // Returns the `Value` for `name`, or `null`.
    + fn get(name: String) ?Value
    // Returns true if `name` exists in `fields`.
    + fn has(name: String) bool
    // Merges entries from `other` into this `Struct`.
    + fn merge_from(other: Struct) void
    // Merges protobuf wire fields from `r`.
    + fn merge_proto_reader(r: Reader) void !Error
    // Returns the encoded protobuf wire size in bytes.
    + fn proto_size() uint
    // Removes `name` from `fields`.
    + fn remove(name: String) void
    // Sets key `name` to `val`.
    + fn set(name: String, val: Value) void
    // Serializes this `Struct` as canonical proto3 JSON text.
    + fn to_json(options: ?JsonOptions (null)) String
    // Converts this `Struct` into a canonical proto3 JSON object.
    + fn to_json_value(options: ?JsonOptions (null)) Value
    // Encodes this `Struct` into protobuf wire bytes.
    + fn to_proto_bytes() String
}
```

### Struct

Well-Known Type `google.protobuf.Struct`: structured key-value JSON-like object.

#### fields

Unordered map of dynamically typed values.

#### clear

Removes all entries from `fields`.

#### clone

Returns a deep copy of this `Struct`.

#### decode_proto

Decodes a `Struct` from wire bytes.

#### decode_proto_reader

Decodes a `Struct` from `r`.

#### decode_proto_slice

Decodes a `Struct` from a heap-backed byte slice.

#### encode_proto

Encodes this `Struct` into `w`.

#### encode_to

Encodes this `Struct` directly into `buf`.

#### equals

Returns true if `other` has identical keys and equal `Value`s.

#### from_json

Decodes canonical proto3 JSON text into a `Struct`.

#### from_json_value

Decodes a JSON object into a `Struct`.

#### get

Returns the `Value` for `name`, or `null`.

#### has

Returns true if `name` exists in `fields`.

#### merge_from

Merges entries from `other` into this `Struct`.

#### merge_proto_reader

Merges protobuf wire fields from `r`.

#### proto_size

Returns the encoded protobuf wire size in bytes.

#### remove

Removes `name` from `fields`.

#### set

Sets key `name` to `val`.

#### to_json

Serializes this `Struct` as canonical proto3 JSON text.

#### to_json_value

Converts this `Struct` into a canonical proto3 JSON object.

#### to_proto_bytes

Encodes this `Struct` into protobuf wire bytes.

```js
// Configuration options for Protocol Buffers TextFormat (`textproto`) encoding and decoding.
+ class TextFormatOptions {
    // Emit preserved unknown fields by numeric tag when formatting.
    + emit_unknown_fields: bool
    // Ignore unknown field names when parsing TextFormat.
    + ignore_unknown_fields: bool
    // Indentation string per nesting level when `pretty` is true.
    + indent: String
    // Format output across multiple lines with indentation.
    + pretty: bool
}
```

### TextFormatOptions

Configuration options for Protocol Buffers TextFormat (`textproto`) encoding and decoding.

#### emit_unknown_fields

Emit preserved unknown fields by numeric tag when formatting.

#### ignore_unknown_fields

Ignore unknown field names when parsing TextFormat.

#### indent

Indentation string per nesting level when `pretty` is true.

#### pretty

Format output across multiple lines with indentation.

```js
// Well-Known Type `google.protobuf.Timestamp`: UTC point in time independent of timezone.
+ class Timestamp is ProtoMessage {
    // Non-negative fractions of a second at nanosecond resolution (`0 ..= 999_999_999`).
    + nanos: i32
    // Seconds of UTC time since Unix epoch `1970-01-01T00:00:00Z`.
    + seconds: i64

    // Returns a new `Timestamp` offset by `d`.
    + fn add_duration(d: Duration) Timestamp
    // Resets this timestamp to the Unix epoch (`0`, `0`).
    + fn clear() void
    // Returns a copy of this timestamp.
    + fn clone() Timestamp
    // Compares this timestamp with `other`, returning `-1`, `0`, or `1`.
    + fn compare(other: Timestamp) i32
    // Decodes a `Timestamp` from protobuf wire bytes.
    + static fn decode_proto(data: local &[u8]) Timestamp !Error
    // Decodes a `Timestamp` from a `Reader`.
    + static fn decode_proto_reader(r: Reader) Timestamp !Error
    // Decodes a `Timestamp` from a heap-backed byte slice without copying.
    + static fn decode_proto_slice(data: &[u8]) Timestamp !Error
    // Returns the signed `Duration` `this - other`.
    + fn diff(other: Timestamp) Duration
    // Encodes this timestamp into `w`.
    + fn encode_proto(w: Writer) void
    // Encodes this timestamp directly into `buf`.
    + fn encode_to(buf: ByteBuffer) void
    // Returns true if `other` represents the exact same instant.
    + fn equals(other: Timestamp) bool
    // Parses canonical proto3 JSON text into a `Timestamp`.
    + static fn from_json(text: String, options: ?JsonOptions (null)) Timestamp !Error
    // Parses a canonical proto3 JSON `json.Value` (RFC 3339 string) into a `Timestamp`.
    + static fn from_json_value(val: Value, options: ?JsonOptions (null)) Timestamp !Error
    // Creates a `Timestamp` from Unix epoch milliseconds.
    + static fn from_millis(millis: i64) Timestamp
    // Creates a `Timestamp` from Unix epoch nanoseconds.
    + static fn from_nanos(nanos: i64) Timestamp
    // Parses an RFC 3339 timestamp string into a `Timestamp`.
    + static fn from_rfc3339(text: String) Timestamp !Error
    // Returns true if `seconds` is within `0001-01-01T00:00:00Z ..= 9999-12-31T23:59:59Z` and `nanos` is within `0 ..= 999_999_999`.
    + fn is_valid() bool
    // Merges non-default fields from `other` into this timestamp.
    + fn merge_from(other: Timestamp) void
    // Merges protobuf wire fields from `r`.
    + fn merge_proto_reader(r: Reader) void !Error
    // Returns the encoded protobuf wire size in bytes.
    + fn proto_size() uint
    // Serializes this timestamp as a canonical proto3 JSON string.
    + fn to_json(options: ?JsonOptions (null)) String
    // Converts this timestamp into its canonical proto3 JSON RFC 3339 string value.
    + fn to_json_value(options: ?JsonOptions (null)) Value
    // Converts this `Timestamp` to Unix epoch milliseconds (truncating sub-millisecond nanos).
    + fn to_millis() i64
    // Converts this `Timestamp` to Unix epoch nanoseconds.
    + fn to_nanos() i64
    // Encodes this timestamp into protobuf wire bytes.
    + fn to_proto_bytes() String
    // Formats this timestamp as a canonical proto3 RFC 3339 UTC string (e.g., `"2026-01-01T00:00:00Z"`).
    + fn to_rfc3339() String
}
```

### Timestamp

Well-Known Type `google.protobuf.Timestamp`: UTC point in time independent of timezone.

#### nanos

Non-negative fractions of a second at nanosecond resolution (`0 ..= 999_999_999`).

#### seconds

Seconds of UTC time since Unix epoch `1970-01-01T00:00:00Z`.

#### add_duration

Returns a new `Timestamp` offset by `d`.

#### clear

Resets this timestamp to the Unix epoch (`0`, `0`).

#### clone

Returns a copy of this timestamp.

#### compare

Compares this timestamp with `other`, returning `-1`, `0`, or `1`.

#### decode_proto

Decodes a `Timestamp` from protobuf wire bytes.

#### decode_proto_reader

Decodes a `Timestamp` from a `Reader`.

#### decode_proto_slice

Decodes a `Timestamp` from a heap-backed byte slice without copying.

#### diff

Returns the signed `Duration` `this - other`.

#### encode_proto

Encodes this timestamp into `w`.

#### encode_to

Encodes this timestamp directly into `buf`.

#### equals

Returns true if `other` represents the exact same instant.

#### from_json

Parses canonical proto3 JSON text into a `Timestamp`.

#### from_json_value

Parses a canonical proto3 JSON `json.Value` (RFC 3339 string) into a `Timestamp`.

#### from_millis

Creates a `Timestamp` from Unix epoch milliseconds.

#### from_nanos

Creates a `Timestamp` from Unix epoch nanoseconds.

#### from_rfc3339

Parses an RFC 3339 timestamp string into a `Timestamp`.

#### is_valid

Returns true if `seconds` is within `0001-01-01T00:00:00Z ..= 9999-12-31T23:59:59Z` and
`nanos` is within `0 ..= 999_999_999`.

#### merge_from

Merges non-default fields from `other` into this timestamp.

#### merge_proto_reader

Merges protobuf wire fields from `r`.

#### proto_size

Returns the encoded protobuf wire size in bytes.

#### to_json

Serializes this timestamp as a canonical proto3 JSON string.

#### to_json_value

Converts this timestamp into its canonical proto3 JSON RFC 3339 string value.

#### to_millis

Converts this `Timestamp` to Unix epoch milliseconds (truncating sub-millisecond nanos).

#### to_nanos

Converts this `Timestamp` to Unix epoch nanoseconds.

#### to_proto_bytes

Encodes this timestamp into protobuf wire bytes.

#### to_rfc3339

Formats this timestamp as a canonical proto3 RFC 3339 UTC string (e.g., `"2026-01-01T00:00:00Z"`).

```js
// Well-Known Type `google.protobuf.UInt32Value`: wrapper message for `uint32`.
+ class UInt32Value is ProtoMessage {
    + value: u32

    + fn clear() void
    + fn clone() UInt32Value
    + static fn decode_proto(data: local &[u8]) UInt32Value !Error
    + static fn decode_proto_reader(r: Reader) UInt32Value !Error
    + static fn decode_proto_slice(data: &[u8]) UInt32Value !Error
    + fn encode_proto(w: Writer) void
    + fn encode_to(buf: ByteBuffer) void
    + fn equals(other: UInt32Value) bool
    + static fn from_json(text: String, options: ?JsonOptions (null)) UInt32Value !Error
    + static fn from_json_value(val: Value, options: ?JsonOptions (null)) UInt32Value !Error
    + fn merge_from(other: UInt32Value) void
    + fn merge_proto_reader(r: Reader) void !Error
    + fn proto_size() uint
    + fn to_json(options: ?JsonOptions (null)) String
    + fn to_json_value(options: ?JsonOptions (null)) Value
    + fn to_proto_bytes() String
}
```

### UInt32Value

Well-Known Type `google.protobuf.UInt32Value`: wrapper message for `uint32`.

```js
// Well-Known Type `google.protobuf.UInt64Value`: wrapper message for `uint64`.
+ class UInt64Value is ProtoMessage {
    + value: u64

    + fn clear() void
    + fn clone() UInt64Value
    + static fn decode_proto(data: local &[u8]) UInt64Value !Error
    + static fn decode_proto_reader(r: Reader) UInt64Value !Error
    + static fn decode_proto_slice(data: &[u8]) UInt64Value !Error
    + fn encode_proto(w: Writer) void
    + fn encode_to(buf: ByteBuffer) void
    + fn equals(other: UInt64Value) bool
    + static fn from_json(text: String, options: ?JsonOptions (null)) UInt64Value !Error
    + static fn from_json_value(val: Value, options: ?JsonOptions (null)) UInt64Value !Error
    + fn merge_from(other: UInt64Value) void
    + fn merge_proto_reader(r: Reader) void !Error
    + fn proto_size() uint
    + fn to_json(options: ?JsonOptions (null)) String
    + fn to_json_value(options: ?JsonOptions (null)) Value
    + fn to_proto_bytes() String
}
```

### UInt64Value

Well-Known Type `google.protobuf.UInt64Value`: wrapper message for `uint64`.

```js
// A parsed unknown wire field entry preserved during decoding.
+ class UnknownField {
    // Decoded payload bytes when `wire_type == WireType.len`.
    + bytes_value: String
    // Field tag number.
    + field_number: u32
    // Decoded value when `wire_type == WireType.fixed32`.
    + fixed32_value: u32
    // Decoded value when `wire_type == WireType.fixed64`.
    + fixed64_value: u64
    // Decoded value when `wire_type == WireType.varint`.
    + varint_value: u64
    // Wire type of the unknown field.
    + wire_type: WireType
}
```

### UnknownField

A parsed unknown wire field entry preserved during decoding.

#### bytes_value

Decoded payload bytes when `wire_type == WireType.len`.

#### field_number

Field tag number.

#### fixed32_value

Decoded value when `wire_type == WireType.fixed32`.

#### fixed64_value

Decoded value when `wire_type == WireType.fixed64`.

#### varint_value

Decoded value when `wire_type == WireType.varint`.

#### wire_type

Wire type of the unknown field.

```js
// Well-Known Type `google.protobuf.Value`: dynamically typed JSON-like value.
+ class Value is ProtoMessage {
    // Boolean value when `kind == ValueKind.bool_val`.
    + bool_value: bool
    // Active variant kind.
    + kind: ValueKind
    // List value when `kind == ValueKind.list_val`.
    + list_value: ?ListValue
    // Numeric value when `kind == ValueKind.number_val`.
    + number_value: f64
    // String value when `kind == ValueKind.string_val`.
    + string_value: String
    // Object value when `kind == ValueKind.struct_val`.
    + struct_value: ?Struct

    // Resets this `Value` to empty (`ValueKind.none`).
    + fn clear() void
    // Returns a deep copy of this `Value`.
    + fn clone() Value
    // Decodes a `Value` from wire bytes.
    + static fn decode_proto(data: local &[u8]) Value !Error
    // Decodes a `Value` from `r`.
    + static fn decode_proto_reader(r: Reader) Value !Error
    // Decodes a `Value` from a heap-backed byte slice.
    + static fn decode_proto_slice(data: &[u8]) Value !Error
    // Encodes this `Value` into `w`.
    + fn encode_proto(w: Writer) void
    // Encodes this `Value` directly into `buf`.
    + fn encode_to(buf: ByteBuffer) void
    // Returns true if `other` is structurally equal to this `Value`.
    + fn equals(other: Value) bool
    // Creates a boolean `Value`.
    + static fn from_bool(v: bool) Value
    // Decodes canonical proto3 JSON text into a `Value`.
    + static fn from_json(text: String, options: ?JsonOptions (null)) Value !Error
    // Decodes a canonical proto3 `json.Value` into a `Value`.
    + static fn from_json_value(val: Value, options: ?JsonOptions (null)) Value !Error
    // Creates a `ListValue` array `Value`.
    + static fn from_list(v: ListValue) Value
    // Creates a numeric `Value`.
    + static fn from_number(v: f64) Value
    // Creates a string `Value`.
    + static fn from_string(v: String) Value
    // Creates a `Struct` object `Value`.
    + static fn from_struct(v: Struct) Value
    // Merges `other` into this `Value`.
    + fn merge_from(other: Value) void
    // Merges protobuf wire fields from `r`.
    + fn merge_proto_reader(r: Reader) void !Error
    // Creates a JSON `null` `Value`.
    + static fn null_value() Value
    // Returns the encoded protobuf wire size in bytes.
    + fn proto_size() uint
    // Serializes this `Value` as canonical proto3 JSON text.
    + fn to_json(options: ?JsonOptions (null)) String
    // Converts this `Value` to its canonical proto3 `json.Value`.
    + fn to_json_value(options: ?JsonOptions (null)) Value
    // Encodes this `Value` into protobuf wire bytes.
    + fn to_proto_bytes() String
}
```

### Value

Well-Known Type `google.protobuf.Value`: dynamically typed JSON-like value.

#### bool_value

Boolean value when `kind == ValueKind.bool_val`.

#### kind

Active variant kind.

#### list_value

List value when `kind == ValueKind.list_val`.

#### number_value

Numeric value when `kind == ValueKind.number_val`.

#### string_value

String value when `kind == ValueKind.string_val`.

#### struct_value

Object value when `kind == ValueKind.struct_val`.

#### clear

Resets this `Value` to empty (`ValueKind.none`).

#### clone

Returns a deep copy of this `Value`.

#### decode_proto

Decodes a `Value` from wire bytes.

#### decode_proto_reader

Decodes a `Value` from `r`.

#### decode_proto_slice

Decodes a `Value` from a heap-backed byte slice.

#### encode_proto

Encodes this `Value` into `w`.

#### encode_to

Encodes this `Value` directly into `buf`.

#### equals

Returns true if `other` is structurally equal to this `Value`.

#### from_bool

Creates a boolean `Value`.

#### from_json

Decodes canonical proto3 JSON text into a `Value`.

#### from_json_value

Decodes a canonical proto3 `json.Value` into a `Value`.

#### from_list

Creates a `ListValue` array `Value`.

#### from_number

Creates a numeric `Value`.

#### from_string

Creates a string `Value`.

#### from_struct

Creates a `Struct` object `Value`.

#### merge_from

Merges `other` into this `Value`.

#### merge_proto_reader

Merges protobuf wire fields from `r`.

#### null_value

Creates a JSON `null` `Value`.

#### proto_size

Returns the encoded protobuf wire size in bytes.

#### to_json

Serializes this `Value` as canonical proto3 JSON text.

#### to_json_value

Converts this `Value` to its canonical proto3 `json.Value`.

#### to_proto_bytes

Encodes this `Value` into protobuf wire bytes.

```js
// Streaming Protocol Buffers wire-format writer backed by a `ByteBuffer`.
+ class Writer {
    // Underlying output byte buffer.
    + buffer: ByteBuffer

    // Returns a zero-copy byte view of the written bytes without copying or consuming the buffer.
    + fn as_bytes() &[u8]
    // Begins a length-prefixed payload (without a field tag) directly in `this.buffer`.
    + fn begin_delimited() uint
    // Writes a length-delimited field tag and begins an in-place length-prefixed payload.
    + fn begin_len_delimited(field: u32) uint
    // Copies all currently buffered bytes into `out` and returns the byte count copied.
    + fn copy_to(out: local mut &[u8]) uint !Error
    // Encodes a top-level `ProtoMessage` directly into this writer without length framing.
    + fn encode_message(msg: ProtoMessage) void
    // Finalizes a length-prefixed payload started by `begin_delimited(mark)`.
    + fn end_delimited(len_pos: uint) void
    // Finalizes a length-delimited field started by `begin_len_delimited(field)`.
    + fn end_len_delimited(len_pos: uint) void
    // Consumes the buffer and returns the written wire bytes as a `String`.
    + fn into_bytes() String
    // Returns the number of bytes written so far.
    + get length: uint
    // Creates a new writer with an initial buffer capacity.
    + static fn new(capacity: uint (128)) Writer
    // Clears all written bytes while keeping the allocated buffer capacity.
    + fn reset() void
    // Creates a writer that appends directly into an existing `ByteBuffer`.
    + static fn to_buffer(buffer: ByteBuffer) Writer
    // Returns a copy of the written wire bytes as a `String`.
    + fn to_bytes() String
    // Writes a tagged `bool` field.
    + fn write_bool(field: u32, v: bool) void
    // Writes a tagged `bytes` field.
    + fn write_bytes(field: u32, v: local &[u8]) void
    // Writes a varint-length-prefixed `ProtoMessage` frame (zero intermediate allocations).
    + fn write_delimited(msg: ProtoMessage) void
    // Writes pre-encoded message bytes with a varint length prefix.
    + fn write_delimited_bytes(data: local &[u8]) void
    // Writes a tagged `double` field.
    + fn write_double(field: u32, v: f64) void
    // Writes a tagged `enum` field.
    + fn write_enum(field: u32, v: i32) void
    // Writes a tagged `fixed32` field.
    + fn write_fixed32(field: u32, v: u32) void
    // Writes a tagged `fixed64` field.
    + fn write_fixed64(field: u32, v: u64) void
    // Writes a tagged `float` field.
    + fn write_float(field: u32, v: f32) void
    // Writes a tagged `int32` field.
    + fn write_int32(field: u32, v: i32) void
    // Writes a tagged `int64` field.
    + fn write_int64(field: u32, v: i64) void
    // Writes an embedded message field implementing `ProtoMessage` without intermediate allocations.
    + fn write_message(field: u32, msg: ProtoMessage) void
    // Writes pre-encoded bytes as an embedded message field.
    + fn write_message_bytes(field: u32, data: local &[u8]) void
    // Writes a packed repeated `bool` field directly without intermediate allocation.
    + fn write_packed_bool(field: u32, values: Array[bool]) void
    // Writes a packed repeated `bool` slice without intermediate allocation.
    + fn write_packed_bool_slice(field: u32, values: local &[bool]) void
    // Writes a packed repeated `double` field directly without intermediate allocation.
    + fn write_packed_double(field: u32, values: Array[f64]) void
    // Writes a packed repeated `double` slice without intermediate allocation.
    + fn write_packed_double_slice(field: u32, values: local &[f64]) void
    // Writes a packed repeated `enum` field. Empty arrays emit nothing.
    + fn write_packed_enum(field: u32, values: Array[i32]) void
    // Writes a packed repeated `enum` slice without intermediate allocation.
    + fn write_packed_enum_slice(field: u32, values: local &[i32]) void
    // Writes a packed repeated `fixed32` field directly without intermediate allocation.
    + fn write_packed_fixed32(field: u32, values: Array[u32]) void
    // Writes a packed repeated `fixed32` slice without intermediate allocation.
    + fn write_packed_fixed32_slice(field: u32, values: local &[u32]) void
    // Writes a packed repeated `fixed64` field directly without intermediate allocation.
    + fn write_packed_fixed64(field: u32, values: Array[u64]) void
    // Writes a packed repeated `fixed64` slice without intermediate allocation.
    + fn write_packed_fixed64_slice(field: u32, values: local &[u64]) void
    // Writes a packed repeated `float` field directly without intermediate allocation.
    + fn write_packed_float(field: u32, values: Array[f32]) void
    // Writes a packed repeated `float` slice without intermediate allocation.
    + fn write_packed_float_slice(field: u32, values: local &[f32]) void
    // Writes a packed repeated `int32` field. Empty arrays emit nothing.
    + fn write_packed_int32(field: u32, values: Array[i32]) void
    // Writes a packed repeated `int32` slice without intermediate allocation.
    + fn write_packed_int32_slice(field: u32, values: local &[i32]) void
    // Writes a packed repeated `int64` field. Empty arrays emit nothing.
    + fn write_packed_int64(field: u32, values: Array[i64]) void
    // Writes a packed repeated `int64` slice without intermediate allocation.
    + fn write_packed_int64_slice(field: u32, values: local &[i64]) void
    // Writes a packed repeated `sfixed32` field directly without intermediate allocation.
    + fn write_packed_sfixed32(field: u32, values: Array[i32]) void
    // Writes a packed repeated `sfixed32` slice without intermediate allocation.
    + fn write_packed_sfixed32_slice(field: u32, values: local &[i32]) void
    // Writes a packed repeated `sfixed64` field directly without intermediate allocation.
    + fn write_packed_sfixed64(field: u32, values: Array[i64]) void
    // Writes a packed repeated `sfixed64` slice without intermediate allocation.
    + fn write_packed_sfixed64_slice(field: u32, values: local &[i64]) void
    // Writes a packed repeated `sint32` field. Empty arrays emit nothing.
    + fn write_packed_sint32(field: u32, values: Array[i32]) void
    // Writes a packed repeated `sint32` slice without intermediate allocation.
    + fn write_packed_sint32_slice(field: u32, values: local &[i32]) void
    // Writes a packed repeated `sint64` field. Empty arrays emit nothing.
    + fn write_packed_sint64(field: u32, values: Array[i64]) void
    // Writes a packed repeated `sint64` slice without intermediate allocation.
    + fn write_packed_sint64_slice(field: u32, values: local &[i64]) void
    // Writes a packed repeated `uint32` field. Empty arrays emit nothing.
    + fn write_packed_uint32(field: u32, values: Array[u32]) void
    // Writes a packed repeated `uint32` slice without intermediate allocation.
    + fn write_packed_uint32_slice(field: u32, values: local &[u32]) void
    // Writes a packed repeated `uint64` field. Empty arrays emit nothing.
    + fn write_packed_uint64(field: u32, values: Array[u64]) void
    // Writes a packed repeated `uint64` slice without intermediate allocation.
    + fn write_packed_uint64_slice(field: u32, values: local &[u64]) void
    // Writes a raw `bool` varint (`0` or `1`).
    + fn write_raw_bool(v: bool) void
    // Writes a length-prefixed byte slice (length varint followed by raw bytes).
    + fn write_raw_bytes(data: local &[u8]) void
    // Writes a raw little-endian IEEE-754 64-bit double.
    + fn write_raw_double(v: f64) void
    // Writes a raw `enum` value as a sign-extended varint.
    + fn write_raw_enum(v: i32) void
    // Writes a tagged raw field payload (matching `Reader.read_raw_field`).
    + fn write_raw_field(field: u32, wire_type: WireType, raw_payload: local &[u8]) void
    // Writes a raw little-endian 32-bit unsigned integer.
    + fn write_raw_fixed32(v: u32) void
    // Writes a raw little-endian 64-bit unsigned integer.
    + fn write_raw_fixed64(v: u64) void
    // Writes a raw little-endian IEEE-754 32-bit float.
    + fn write_raw_float(v: f32) void
    // Writes a raw `int32` varint (sign-extended to 64 bits for negative values per protobuf spec).
    + fn write_raw_int32(v: i32) void
    // Writes a raw `int64` varint.
    + fn write_raw_int64(v: i64) void
    // Writes a raw little-endian 32-bit signed integer.
    + fn write_raw_sfixed32(v: i32) void
    // Writes a raw little-endian 64-bit signed integer.
    + fn write_raw_sfixed64(v: i64) void
    // Writes a raw ZigZag-encoded `sint32` varint.
    + fn write_raw_sint32(v: i32) void
    // Writes a raw ZigZag-encoded `sint64` varint.
    + fn write_raw_sint64(v: i64) void
    // Writes a raw `uint32` varint.
    + fn write_raw_uint32(v: u32) void
    // Writes a raw `uint64` varint.
    + fn write_raw_uint64(v: u64) void
    // Writes a tagged `sfixed32` field.
    + fn write_sfixed32(field: u32, v: i32) void
    // Writes a tagged `sfixed64` field.
    + fn write_sfixed64(field: u32, v: i64) void
    // Writes a tagged ZigZag `sint32` field.
    + fn write_sint32(field: u32, v: i32) void
    // Writes a tagged ZigZag `sint64` field.
    + fn write_sint64(field: u32, v: i64) void
    // Writes a tagged `string` field.
    + fn write_string(field: u32, v: local &[u8]) void
    // Writes a field tag `(field << 3) | wire_type`.
    + fn write_tag(field: u32, wire_type: WireType) void
    // Writes all currently buffered bytes to `out` and returns the byte count written.
    + fn write_to(out: Writer) uint !io:IoError
    // Writes a tagged `uint32` field.
    + fn write_uint32(field: u32, v: u32) void
    // Writes a tagged `uint64` field.
    + fn write_uint64(field: u32, v: u64) void
    // Writes a raw unsigned 64-bit base-128 varint (LEB128).
    + fn write_varint(v: u64) void
}
```

### Writer

Streaming Protocol Buffers wire-format writer backed by a `ByteBuffer`.

#### buffer

Underlying output byte buffer.

#### as_bytes

Returns a zero-copy byte view of the written bytes without copying or consuming the buffer.

#### begin_delimited

Begins a length-prefixed payload (without a field tag) directly in `this.buffer`.

Pair with `end_delimited(mark)` after writing the payload bytes.

#### begin_len_delimited

Writes a length-delimited field tag and begins an in-place length-prefixed payload.

Pair with `end_len_delimited(mark)` after writing the field's payload directly into `this`.

#### copy_to

Copies all currently buffered bytes into `out` and returns the byte count copied.

Throws `.length_overflow` if `out.length < this.length`.

#### encode_message

Encodes a top-level `ProtoMessage` directly into this writer without length framing.

#### end_delimited

Finalizes a length-prefixed payload started by `begin_delimited(mark)`.

#### end_len_delimited

Finalizes a length-delimited field started by `begin_len_delimited(field)`.

#### into_bytes

Consumes the buffer and returns the written wire bytes as a `String`.

#### length

Returns the number of bytes written so far.

#### new

Creates a new writer with an initial buffer capacity.

#### reset

Clears all written bytes while keeping the allocated buffer capacity.

#### to_buffer

Creates a writer that appends directly into an existing `ByteBuffer`.

#### to_bytes

Returns a copy of the written wire bytes as a `String`.

#### write_bool

Writes a tagged `bool` field.

#### write_bytes

Writes a tagged `bytes` field.

#### write_delimited

Writes a varint-length-prefixed `ProtoMessage` frame (zero intermediate allocations).

#### write_delimited_bytes

Writes pre-encoded message bytes with a varint length prefix.

#### write_double

Writes a tagged `double` field.

#### write_enum

Writes a tagged `enum` field.

#### write_fixed32

Writes a tagged `fixed32` field.

#### write_fixed64

Writes a tagged `fixed64` field.

#### write_float

Writes a tagged `float` field.

#### write_int32

Writes a tagged `int32` field.

#### write_int64

Writes a tagged `int64` field.

#### write_message

Writes an embedded message field implementing `ProtoMessage` without intermediate allocations.

#### write_message_bytes

Writes pre-encoded bytes as an embedded message field.

#### write_packed_bool

Writes a packed repeated `bool` field directly without intermediate allocation.

#### write_packed_bool_slice

Writes a packed repeated `bool` slice without intermediate allocation.

#### write_packed_double

Writes a packed repeated `double` field directly without intermediate allocation.

#### write_packed_double_slice

Writes a packed repeated `double` slice without intermediate allocation.

#### write_packed_enum

Writes a packed repeated `enum` field. Empty arrays emit nothing.

#### write_packed_enum_slice

Writes a packed repeated `enum` slice without intermediate allocation.

#### write_packed_fixed32

Writes a packed repeated `fixed32` field directly without intermediate allocation.

#### write_packed_fixed32_slice

Writes a packed repeated `fixed32` slice without intermediate allocation.

#### write_packed_fixed64

Writes a packed repeated `fixed64` field directly without intermediate allocation.

#### write_packed_fixed64_slice

Writes a packed repeated `fixed64` slice without intermediate allocation.

#### write_packed_float

Writes a packed repeated `float` field directly without intermediate allocation.

#### write_packed_float_slice

Writes a packed repeated `float` slice without intermediate allocation.

#### write_packed_int32

Writes a packed repeated `int32` field. Empty arrays emit nothing.

#### write_packed_int32_slice

Writes a packed repeated `int32` slice without intermediate allocation.

#### write_packed_int64

Writes a packed repeated `int64` field. Empty arrays emit nothing.

#### write_packed_int64_slice

Writes a packed repeated `int64` slice without intermediate allocation.

#### write_packed_sfixed32

Writes a packed repeated `sfixed32` field directly without intermediate allocation.

#### write_packed_sfixed32_slice

Writes a packed repeated `sfixed32` slice without intermediate allocation.

#### write_packed_sfixed64

Writes a packed repeated `sfixed64` field directly without intermediate allocation.

#### write_packed_sfixed64_slice

Writes a packed repeated `sfixed64` slice without intermediate allocation.

#### write_packed_sint32

Writes a packed repeated `sint32` field. Empty arrays emit nothing.

#### write_packed_sint32_slice

Writes a packed repeated `sint32` slice without intermediate allocation.

#### write_packed_sint64

Writes a packed repeated `sint64` field. Empty arrays emit nothing.

#### write_packed_sint64_slice

Writes a packed repeated `sint64` slice without intermediate allocation.

#### write_packed_uint32

Writes a packed repeated `uint32` field. Empty arrays emit nothing.

#### write_packed_uint32_slice

Writes a packed repeated `uint32` slice without intermediate allocation.

#### write_packed_uint64

Writes a packed repeated `uint64` field. Empty arrays emit nothing.

#### write_packed_uint64_slice

Writes a packed repeated `uint64` slice without intermediate allocation.

#### write_raw_bool

Writes a raw `bool` varint (`0` or `1`).

#### write_raw_bytes

Writes a length-prefixed byte slice (length varint followed by raw bytes).

#### write_raw_double

Writes a raw little-endian IEEE-754 64-bit double.

#### write_raw_enum

Writes a raw `enum` value as a sign-extended varint.

#### write_raw_field

Writes a tagged raw field payload (matching `Reader.read_raw_field`).

#### write_raw_fixed32

Writes a raw little-endian 32-bit unsigned integer.

#### write_raw_fixed64

Writes a raw little-endian 64-bit unsigned integer.

#### write_raw_float

Writes a raw little-endian IEEE-754 32-bit float.

#### write_raw_int32

Writes a raw `int32` varint (sign-extended to 64 bits for negative values per protobuf spec).

#### write_raw_int64

Writes a raw `int64` varint.

#### write_raw_sfixed32

Writes a raw little-endian 32-bit signed integer.

#### write_raw_sfixed64

Writes a raw little-endian 64-bit signed integer.

#### write_raw_sint32

Writes a raw ZigZag-encoded `sint32` varint.

#### write_raw_sint64

Writes a raw ZigZag-encoded `sint64` varint.

#### write_raw_uint32

Writes a raw `uint32` varint.

#### write_raw_uint64

Writes a raw `uint64` varint.

#### write_sfixed32

Writes a tagged `sfixed32` field.

#### write_sfixed64

Writes a tagged `sfixed64` field.

#### write_sint32

Writes a tagged ZigZag `sint32` field.

#### write_sint64

Writes a tagged ZigZag `sint64` field.

#### write_string

Writes a tagged `string` field.

#### write_tag

Writes a field tag `(field << 3) | wire_type`.

#### write_to

Writes all currently buffered bytes to `out` and returns the byte count written.

#### write_uint32

Writes a tagged `uint32` field.

#### write_uint64

Writes a tagged `uint64` field.

#### write_varint

Writes a raw unsigned 64-bit base-128 varint (LEB128).

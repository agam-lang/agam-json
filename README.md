# agam-json

> JSON parsing, serialization, and streaming for Agam — fast, safe, and ergonomic.

[![CI](https://github.com/agam-lang/agam-json/actions/workflows/ci.yml/badge.svg)](https://github.com/agam-lang/agam-json/actions)
[![License: MIT/Apache-2.0](https://img.shields.io/badge/license-MIT%2FApache--2.0-blue.svg)](LICENSE)

## Overview

`agam-json` is Agam's standard JSON library — the equivalent of Python's `json` + `orjson` with compile-time schema validation. Supports parsing, serialization, streaming, JSON Path queries, and schema-driven codegen.

## Features

- **Parse & Serialize** — Bidirectional JSON ↔ Agam types
- **Streaming** — SAX-style event parser for large documents
- **JSON Path** — Query nested structures with `$.store.book[*].author`
- **Schema Validation** — JSON Schema draft 2020-12 support
- **Derive Macros** — `@json` annotation for automatic serialization
- **Pretty Print** — Configurable formatting and indentation
- **SIMD-Accelerated** — Vectorized parsing for maximum throughput
- **Zero-Copy** — Borrow from input buffer when possible

## Quick Start

```agam
import json

@json
struct User:
    name: str
    age: i32
    email: str?  # Optional field

fn main():
    # Parse
    let data = json.parse('{"name": "Alice", "age": 30}')
    print(data["name"])  # "Alice"

    # Typed deserialization
    let user: User = json.decode('{"name": "Bob", "age": 25}')
    print(user.name)  # "Bob"

    # Serialize
    let output = json.encode(user, pretty=true)
    print(output)

    # Streaming large files
    for event in json.stream("large_file.json"):
        match event:
            .StartObject(key) => print(f"Object: {key}")
            .Value(key, val) => print(f"  {key} = {val}")
```

## Performance

Targets competitive performance with `simdjson` and `serde_json` through SIMD acceleration and zero-copy parsing.

## License

MIT / Apache 2.0

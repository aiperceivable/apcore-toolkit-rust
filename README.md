> [!WARNING]
> **This repository is no longer maintained.**
>
> The Rust SDK for `apcore-toolkit` has been migrated and consolidated into **[apstack/apcore-kit](https://github.com/apstack/apcore-kit)** (under [`rust/src/toolkit`](https://github.com/apstack/apcore-kit/tree/main/rust/src/toolkit)).
>
> This repository is kept for historical reference only and will not receive further updates, bug fixes, security patches, or releases. Please open all issues, discussions, and pull requests in the new repository.
>
> - **New repository:** [apstack/apcore-kit](https://github.com/apstack/apcore-kit)
> - **Replacement package:** `cargo add apcore-kit` (import from `apcore_kit::toolkit`)
> - **Documentation:** [kit.apstack.org/toolkit/](https://kit.apstack.org/toolkit/)
> - **Migration guide:** [Upgrade to the unified SDK](https://kit.apstack.org/migration/unified-sdk/)

---

<div align="center">
  <img src="https://raw.githubusercontent.com/aiperceivable/apcore-toolkit/main/apcore-toolkit-logo.svg" alt="apcore-toolkit logo" width="200"/>
</div>

# apcore-toolkit

Rust toolkit for building [APCore](https://github.com/aiperceivable/apcore-rust) framework integrations. Scan web framework endpoints (Axum, Actix, Rocket, etc.), extract JSON Schemas, infer behavioral annotations, and output APCore-compatible module definitions — as YAML binding files, direct registry entries, or HTTP proxy modules.

If you're building an APCore adapter for a Rust web framework, this crate provides all the shared infrastructure so you only need to write the framework-specific scanning logic.

## Installation

```toml
[dependencies]
apcore-toolkit = { git = "https://github.com/aiperceivable/apcore-toolkit-rust" }
```

`http-proxy` (which provides `HTTPProxyRegistryWriter`) is a **default** feature, so
the plain dependency line above already includes it — matching the public surface of
the Python and TypeScript SDKs. To opt out and drop the `reqwest` dependency for a
leaner build:

```toml
[dependencies]
apcore-toolkit = { git = "https://github.com/aiperceivable/apcore-toolkit-rust", default-features = false }
```

## Core Modules

| Module | Description |
|--------|-------------|
| `ScannedModule` | Canonical struct representing a scanned endpoint |
| `BaseScanner<App>` | Async trait for framework scanners, generic over the `App` type with default `()` (e.g., `BaseScanner<axum::Router>`); `scan` is fallible, returning `Result<Vec<ScannedModule>, Self::Error>` with an implementation-chosen `type Error` |
| `filter_modules` | Regex-based include/exclude filtering for scanned modules |
| `deduplicate_ids` | Resolves duplicate module IDs by appending `_2`, `_3`, etc. |
| `infer_annotations_from_method` | Maps HTTP methods to behavioral `ModuleAnnotations` |
| `OpenAPIScanner` | Scans an OpenAPI spec into `ScannedModule` values; configured via `ScanOptions` (hooks: `DeriveModuleIdHook`, `TransformOperationHook`, `TransformModuleHook`) |
| `ScanOptions` / `ScannerError` | Configuration struct and `thiserror`-derived error enum for `OpenAPIScanner` |
| `derive_module_id` | Default module-ID derivation for an OpenAPI operation (`operationId`, else path + method), in apcore's Canonical ID alphabet (`getUserById` → `get_user_by_id`) |
| `load_spec` / `load_spec_with_options` | Loads an OpenAPI spec document from a file or URL (feature: `http-proxy`) |
| `YAMLWriter` | Generates `.binding.yaml` files for `apcore::BindingLoader` |
| `BindingLoader` | Parses `.binding.yaml` files back into `ScannedModule` values (pure-data inverse of `YAMLWriter`, with loose/strict modes) |
| `BindingLoadError` | `thiserror`-derived error enum: `PathNotFound`, `FileRead`, `FileTooLarge`, `TooManyFiles`, `YamlParse`, `MissingFields`, `InvalidStructure` |
| `RegistryWriter` | Registers modules directly into an `apcore::Registry` with pluggable `HandlerFactory` |
| `HTTPProxyRegistryWriter` | Registers HTTP proxy modules that forward requests to a running API (feature: `http-proxy`) |
| `RustWriter` | Generates Rust handler stub files — the language-native counterpart to Python's `PythonWriter` / TypeScript's `TypeScriptWriter` |
| `assert_annotations_preserved` | Conformance check for adapter tests: registers a module and asserts its behavioral annotations (`requires_approval` / `destructive`) survive `get_definition`; panics otherwise. Guards against a writer silently disabling approval/ACL gating |
| `Enhancer` | Pluggable trait for metadata enhancement |
| `AIEnhancer` | SLM-based metadata enhancement for scanned modules |
| `WriteResult` | Structured result type for all writer operations |
| `WriteError` | Typed error (via `thiserror`) for I/O failures during write |
| `Verifier` | Pluggable trait for validating written artifacts |
| `VerifyResult` | Result type for verification operations |
| `YAMLVerifier` | Verifies YAML files parse correctly with required fields |
| `RegistryVerifier` | Verifies modules are registered and retrievable |
| `MagicBytesVerifier` | Verifies file headers match expected magic bytes |
| `JSONVerifier` | Verifies JSON files parse correctly |
| `to_markdown` | Converts JSON objects to Markdown with depth control and table heuristics |
| `format_csv` _(v0.7.0)_ | Byte-equivalent RFC 4180 CSV emitter — header = union of keys; canonical JSON for nested cells; CRLF terminator |
| `format_jsonl` _(v0.7.0)_ | Byte-equivalent JSON Lines emitter — canonical compact JSON per row, LF terminator |
| `format_module` / `format_schema` | Surface-aware formatters for a `ScannedModule` / JSON Schema — styles: `ModuleStyle` (`Markdown`, `Skill`, `TableRow`, `Json`) / `SchemaStyle` (`Prose`, `Table`, `Json`); see also `format_modules`, `FormatOutput`, `FormatError` |
| `TuiViewModel` | Tier-1 byte-equivalent module-list view-model wire format, shared across the Python/TypeScript/Rust SDKs |
| `modules_to_view_model` | Builds a `TuiViewModel` from `&[ScannedModule]` per `ModulesToViewModelOptions` |
| `format_view_model` | Canonical, byte-identical compact-JSON encoding of a `TuiViewModel` |
| `ModulesToViewModelOptions` | Configuration for `modules_to_view_model` (view kind, columns, filter, sort, grouping, tone rules) |
| `Column` / `Cell` | View-model column definitions and per-row cell values |
| `Sort` / `Filter` / `Group` | Applied-sort, applied-filter, and group-bucket metadata carried on a `TuiViewModel` |
| `ViewGroupBy` | Group-by axis for grouped view models |
| `enrich_schema_descriptions` | Merges descriptions into JSON Schema properties |
| `DisplayResolver` | Sparse binding.yaml overlay — resolves alias, description, guidance, tags into `metadata["display"]` |
| `SyntaxVerifier` | Verifies Rust source files parse without syntax errors (via `syn`) |
| `deep_resolve_refs` | Recursively resolves all `$ref` pointers in a JSON Schema (depth-limited to 16) |
| `resolve_target` | Validates and parses `module_path:qualname` target strings |
| `get_writer` | Factory function mapping format strings to `OutputFormat` variants |

## Usage

### Scanning and Writing

```rust
use async_trait::async_trait;
use apcore_toolkit::{BaseScanner, ScannedModule, YAMLWriter, filter_modules, deduplicate_ids};
use serde_json::json;

struct MyScanner;

#[async_trait]
impl BaseScanner<()> for MyScanner {
    // A scanner that cannot fail says so; one that can names its error type.
    type Error = std::convert::Infallible;

    async fn scan(&self, _app: &()) -> Result<Vec<ScannedModule>, Self::Error> {
        Ok(vec![
            ScannedModule::new(
                "users.get_user".into(),
                "Get a user by ID".into(),
                json!({"type": "object", "properties": {"id": {"type": "integer"}}, "required": ["id"]}),
                json!({"type": "object", "properties": {"name": {"type": "string"}}}),
                vec!["users".into()],
                "myapp:get_user".into(),
            )
        ])
    }

    fn source_name(&self) -> &str {
        "my-framework"
    }
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let scanner = MyScanner;
    let modules = scanner.scan(&()).await?;

    // Filter and deduplicate
    let modules = filter_modules(&modules, Some(r"^users\."), None)?;
    let modules = deduplicate_ids(modules);

    // Write YAML binding files
    let writer = YAMLWriter;
    writer.write(&modules, "./bindings", false, false, None)?;
    Ok(())
}
```

`BaseScanner::scan` returns `Result<Vec<ScannedModule>, Self::Error>`: each
implementation declares its own `type Error` (any `std::error::Error + Send +
Sync + 'static`), and one that cannot fail uses `std::convert::Infallible`.
The trait stays object-safe — `Box<dyn BaseScanner<App, Error = E>>` works.

### Framework-Specific Scanner (Axum Example)

```rust,ignore
use apcore_toolkit::{BaseScanner, ScannedModule};
use async_trait::async_trait;

struct AxumScanner;

#[derive(Debug, thiserror::Error)]
enum AxumScanError {
    #[error("invalid include/exclude pattern: {0}")]
    Pattern(#[from] regex::Error),
}

#[async_trait]
impl BaseScanner<axum::Router> for AxumScanner {
    type Error = AxumScanError;

    async fn scan(&self, app: &axum::Router) -> Result<Vec<ScannedModule>, Self::Error> {
        // Extract routes from Axum router and convert to ScannedModule instances
        todo!("Implement route extraction")
    }

    fn source_name(&self) -> &str { "axum" }
}
```

### OpenAPI Documents

`OpenAPIScanner` scans an OpenAPI 3.0/3.1 document rather than a framework
application, so it is a standalone struct with an inherent, fallible `scan`
method, not a `BaseScanner` impl: its input is a document plus `ScanOptions`,
and nothing in the ecosystem dispatches over `BaseScanner` implementations
polymorphically. Every emitted `module_id` is normalised into apcore's
Canonical ID alphabet (`listPets` → `list_pets`, `/user-profiles/{userId}` →
`user_profiles.user_id.get`), and an ID apcore already accepts is never
rewritten (FastAPI's `read_item_items__item_id__get` passes through as is).
An ID that normalisation cannot make legal (a segment beginning with a digit,
such as `v1.2fa.post`) is still emitted, with a warning in
`ScannedModule::warnings`. The raw `operationId` stays in
`metadata["openapi"]["operation_id"]`.

```rust,ignore
use apcore_toolkit::{OpenAPIScanner, ScanOptions};

let spec: serde_json::Value = serde_json::from_str(&std::fs::read_to_string("openapi.json")?)?;
let modules = OpenAPIScanner::new().scan(&spec, &ScanOptions::new()).await?;
for module in &modules {
    for warning in &module.warnings {
        eprintln!("{}: {warning}", module.module_id);
    }
}
```

For proxy imports, opt in with
`OpenAPIScanner::scan_with_effective_parameters(&spec, &options)`.
Path Item parameters are inherited, an operation overrides an inherited
parameter with the same name and location, and same-document parameter
references are resolved. Modules that previously omitted those inputs can
gain fields, including required ones. The ordinary `scan` method continues
to use only directly declared operation parameters.

The opt-in scanner records effective path/query names and JSON body
properties in `OpenApiProxyInputs`. A flat field name can occur in more than
one location. Before registering selected modules for HTTP forwarding,
validate these inputs using `OpenApiProxyInputs::from_module` and report
operation-local parameter problems as well as any unrepresentable location
collisions. The proxy continues to support the existing path/query and JSON
body formats.

### Direct Registry Registration

```rust
use apcore::Registry;
use apcore_toolkit::RegistryWriter;

let mut registry = Registry::new();
let writer = RegistryWriter::new();
writer.write(&modules, &mut registry, false, false, None);
```

### Conformance Verification

Approval and ACL gating key on a module's `requires_approval` annotation, which is
only reachable if annotations survive `scan → register → get_definition`. A writer
that drops them disables that gate **silently**. Call the shared check from an
adapter's `#[test]` so any such regression fails loudly:

```rust
use apcore::module::ModuleAnnotations;
use apcore::Registry;
use apcore_toolkit::{assert_annotations_preserved, RegistryWriter};

let mut module = my_scanned_module();
module.annotations = Some(ModuleAnnotations { destructive: true, requires_approval: true, ..Default::default() });

// Panics if annotations were dropped or changed during registration.
assert_annotations_preserved(&RegistryWriter::new(), &module, &Registry::new());
```

### Registry with Custom Handler Factory

```rust,ignore
use std::sync::Arc;
use apcore_toolkit::{RegistryWriter, HandlerFactory};

let factory: HandlerFactory = Arc::new(|target: &str| {
    let handler = lookup_handler(target)?;
    Some(Arc::new(move |inputs, _ctx| {
        let h = handler.clone();
        Box::pin(async move { h.call(inputs).await })
    }))
});

let writer = RegistryWriter::with_handler_factory(factory);
writer.write(&modules, &mut registry, false, false, None);
```

### Output Format Factory

```rust
use apcore_toolkit::{get_writer, OutputFormat};

let format = get_writer("yaml").unwrap();       // OutputFormat::Yaml
let format = get_writer("registry").unwrap();   // OutputFormat::Registry
let format = get_writer("http-proxy").unwrap(); // OutputFormat::HTTPProxy
```

### OpenAPI Schema Extraction

```rust
use apcore_toolkit::{extract_input_schema, extract_output_schema};

let input_schema = extract_input_schema(&operation, Some(&openapi_doc));
let output_schema = extract_output_schema(&operation, Some(&openapi_doc));
```

### Schema Enrichment

```rust
use std::collections::HashMap;
use apcore_toolkit::enrich_schema_descriptions;

let mut descs = HashMap::new();
descs.insert("user_id".into(), "The user ID".into());
let enriched = enrich_schema_descriptions(&schema, &descs, false);
```

### Markdown Formatting

```rust
use apcore_toolkit::formatting::{to_markdown, MarkdownOptions};
use serde_json::json;

let data = json!({"name": "Alice", "role": "admin"});
let opts = MarkdownOptions {
    title: Some("User Info".into()),
    ..Default::default()
};
let md = to_markdown(&data, &opts).unwrap();
```

### Tabular Formats (v0.7.0)

Byte-equivalent CSV / JSONL emitters with a cross-SDK conformance contract — Rust, Python, and TypeScript produce identical bytes for the same input.

```rust
use apcore_toolkit::{format_csv, format_jsonl};
use serde_json::{json, Map, Value};

let rows: Vec<Map<String, Value>> = vec![
    json!({"sn": 1, "title": "First", "score": 78}).as_object().unwrap().clone(),
    json!({"sn": 2, "title": "Second", "score": 82, "description": "later-only field"})
        .as_object().unwrap().clone(),
];

// CSV: header = union of keys across all rows (no silent data loss on
// heterogeneous rows); nested values serialized as canonical compact JSON;
// RFC 4180 CRLF line terminator.
print!("{}", format_csv(&rows, /*bom=*/ false));
// sn,title,score,description\r\n1,First,78,\r\n2,Second,82,later-only field\r\n

// JSONL: canonical compact JSON per row, LF terminator, no trailing blank.
print!("{}", format_jsonl(&rows));

// UTF-8 BOM for Excel locales (default off for pipeline consumers):
print!("{}", format_csv(&rows, true));
```

> **Note** — this crate enables the `serde_json/preserve_order` feature, required for canonical insertion-order key emission. Transitively affects ALL `serde_json::Map` iteration in your dependency tree; downstream code that relied on alphabetical iteration must re-sort explicitly.

See `apcore-toolkit/docs/features/formatting.md` § Tabular Formats for the full contract and `apcore-toolkit/conformance/fixtures/format_csv.json` / `format_jsonl.json` for the shared cross-SDK test corpus.

## Requirements

- See `Cargo.toml` for full dependency list

## Features

| Feature | Description |
|---------|-------------|
| `http-proxy` | **Enabled by default.** Provides `HTTPProxyRegistryWriter` (adds the `reqwest` dependency). Disable with `default-features = false` for a leaner build. |

## Documentation

Full documentation is available at [https://github.com/aiperceivable/apcore-toolkit](https://github.com/aiperceivable/apcore-toolkit).

## License

Apache-2.0

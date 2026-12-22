# Source Schema JSON Schema Files

Wheneber publishes one contributor-facing JSON Schema file for `schemaDefinition`: the v3 pipeline contract. It covers every source type (`Ics`, `Rss`, `JsonApi` and `HtmlLite`).

Use it to help humans and AI generate more accurate schemas before calling the API.

## Available Files

| Type | Rendered link | Raw GitHub link (for AI / direct fetch) |
|---|---|---|
| All types (`schemaVersion = 3`) | [v3/source-schema-v3.schema.json](v3/source-schema-v3.schema.json) | [raw](https://raw.githubusercontent.com/Wheneber/wheneber-docs/main/docs/source-schemas/v3/source-schema-v3.schema.json) |

Use the **raw** links when programmatically loading schemas into an AI tool or validation pipeline — they return plain JSON without HTML or JavaScript.

## Which File To Use

Use the [Pipeline V3 JSON Schema](v3/source-schema-v3.schema.json) for every source type. The source type is selected by `pipeline.calendar.type` (`Ics`, `Rss`, `Json` or `Html`).

## v3 Contract Status

`PipelineV3` is the active clean-break schemaDefinition model.

- It is the only accepted shape: submissions must set `schemaVersion` to `3`.
- See [v3 pipeline overview](v3/pipeline-overview.md) for the contract model and [v3 examples](v3/pipeline-examples.md).

## Important Scope Note

This file validates the inner `schemaDefinition` object only.

It does not validate the full outer API request body that contains fields such as:

- `name`
- `description`
- `type`
- `feedUrl`
- `schemaDefinition`
- `metadata`

It also does not replace backend validation.

Backend validation remains authoritative for:

- network and host restrictions
- some cross-field rules and runtime constraints
- parser-specific behavior
- final validation and test-fetch outcomes

Use this schema file as an authoring aid, then confirm the result with `POST /api/source-schemas/test-fetch`.
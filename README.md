# Structured Output Schema Preflight

A small checklist for debugging JSON Schema compatibility issues with
OpenAI-style structured outputs.

Use it when a Zod, Pydantic, or JSON Schema shape works in your app but fails at
the provider/API boundary with errors such as:

- `Invalid schema for response_format`
- `additionalProperties is required to be supplied and to be false`
- `required is required to be supplied and to be an array including every key in properties`
- optional/nullable fields that behave differently after SDK or model changes

This is a debugging aid, not an official compatibility guarantee. Always verify
against the current provider documentation before shipping.

## Quick Triage

| Check | Why it matters |
| --- | --- |
| Provider/API surface | OpenAI, Azure OpenAI, wrappers, and OpenAI-compatible providers can differ. |
| SDK and wrapper versions | Defaults and schema converters change over time. |
| Model name | Schema support can vary by provider/model. |
| Generated JSON Schema | Debug the schema sent over the wire, not only the Zod/Pydantic source. |
| All object fields listed in `required` | Strict structured outputs commonly require every object property to be required. |
| Optional fields represented intentionally | Prefer explicit nullable unions where supported instead of ordinary app optional fields. |
| `additionalProperties: false` on every object | Missing this is one of the most common strict-schema failures. |
| Root schema is an object | Avoid root-level `anyOf`; keep unions inside fields. |
| Unsupported keywords removed | Defaults, refs, transforms, rich validations, and constraints may not survive conversion. |
| Minimal repro created | One model call and one tiny schema beats debugging inside a full app. |

## Minimal Known-Good Shape

Start tiny. Add fields back one at a time.

```json
{
  "type": "object",
  "properties": {
    "name": { "type": "string" },
    "notes": {
      "type": ["string", "null"],
      "description": "Use null when notes are not available."
    }
  },
  "required": ["name", "notes"],
  "additionalProperties": false
}
```

## Debugging Order

1. Reproduce with hand-written JSON Schema.
2. Add `additionalProperties: false` to every object.
3. List every object property in `required`.
4. Replace optional fields with nullable unions where the provider supports it.
5. Remove defaults, transforms, refinements, regex/pattern constraints, and advanced validation keywords.
6. Flatten nested objects and remove refs/defs.
7. Test the provider SDK directly, bypassing wrapper libraries.
8. Pin SDK versions in the repro.
9. Reintroduce wrapper SDK/provider options after the direct provider call works.
10. Port the fix back to the app schema.

## Examples

- [Missing `additionalProperties: false`](examples/missing-additional-properties.json)
- [Optional field as nullable union](examples/nullable-optional-field.json)
- [Nested object with all fields required](examples/nested-required-fields.json)

## Repro Template

Use [the issue template](.github/ISSUE_TEMPLATE/structured-output-schema.yml) or
copy [docs/repro-template.md](docs/repro-template.md) into your bug report.

## Sources

See [docs/sources.md](docs/sources.md) for official docs and representative
public issue evidence.

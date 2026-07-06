# Structured Output Schema Repro Template

## Problem

One sentence:

## Environment

- Provider/API surface:
- Model:
- Direct provider SDK and version:
- Wrapper SDK/framework and version:
- Runtime:
- Schema source: Zod / Pydantic / hand-written JSON Schema / generated / other

## Exact Error

Paste the smallest error message that includes the schema path/context.
Do not paste API keys, full prompts, private data, or production logs.

```text

```

## Minimal Schema

Paste the actual JSON Schema sent to the provider, not only the Zod/Pydantic
source. If a wrapper generates it, log the generated schema.

```json

```

## Source Schema

Paste the smallest Zod/Pydantic/source schema that generates the issue.

```ts

```

## Minimal Call

Paste one model call with unrelated app code removed.

```ts

```

## Preflight Checks

- [ ] Every object property is listed in `required`.
- [ ] Every object has `additionalProperties: false`.
- [ ] Optional fields are represented intentionally, usually with nullable unions.
- [ ] Root schema is not `anyOf`.
- [ ] Defaults, transforms, refs, rich validation keywords, and deep nesting were removed or tested separately.
- [ ] The same schema was tested with the direct provider SDK, without wrapper SDKs.
- [ ] Provider/model/wrapper versions are pinned in the repro.

## Expected

## Actual

## Links

- Minimal reproduction repo:
- Related issue or docs link:

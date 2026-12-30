# schema

JSON Schema validation for tool arguments and structured configuration.

## API

- `SchemaError { path, keyword, message }`
- `validate(schema_value, value) -> Vec<SchemaError>`
- `validate_text(schema_text, value_json) -> Vec<SchemaError>`

Supported keywords: `type` (`null`, `boolean`, `number`, `integer`, `string`,
`array`, `object`), `required`, `properties`, `additionalProperties`, `items`,
`minItems`, `maxItems`, `enum`, `minimum`, `maximum`, `minLength`, `maxLength`,
`anyOf`, nested object/array paths, and boolean `false` schemas.

```blood
let errors = schema.validate_text(
    "{\"type\":\"object\",\"required\":[\"path\"]}",
    "{}",
)
assert errors[0].path == "/path"
```

## Verify

```sh
blood check
blood test
blood lint
```

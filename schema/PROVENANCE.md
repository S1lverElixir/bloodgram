# Bot API schema snapshot provenance

- File: `schema/botapi-10.5.json`
- Bot API version: 10.5 (release date 2026-11-22, from `api.version` / `api.release_date`)
- SHA-256: `fac91caf6eb7522ab7ae6e5441f30cdab49f258e5c94e1e1124d662aa2ae612a`
- Size: 2,146,927 bytes
- Source: aiogram repository `.butcher/schema/schema.json`, commit `5071b9ba0c982d369ef000334b7c51434c8475b6` (2026-12-14)
- Upstream origin: Telegram Bot API documentation, converted to JSON by aiogram's butcher tool.

`schema/botapi-10.5.json` is vendored unchanged. `tools/botapi_gen` reads it together with
`schema/unions.json`, `schema/enums.json` and `schema/methods.json` (metadata derived from the same aiogram snapshot) and
writes the generated Blood modules under `src/generated/types/`, `src/generated/enums/` and `src/generated/methods/`.

Regeneration is deterministic: the generator emits names, fields, variants and ordering from
these inputs only, so running it twice produces byte-identical output.

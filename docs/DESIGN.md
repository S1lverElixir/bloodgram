# bloodgram design notes

## Goals

- Provide a complete, typed Telegram Bot API 10.5 client and runtime for Blood.
- Keep I/O at the edges and make protocol logic deterministic and testable offline.
- Match aiogram's concepts without copying Python runtime introspection.
- Zero `std.Unsafe`; explicit `needs`/`fails` in signatures.

## Layering

```
examples/          runnable programs
tests/             offline unit/integration suites
src/test/          fake updates and action accessors
src/util/          pure text, entities, keyboards, links, webapp crypto helpers
src/dispatcher/    handlers, filters, middleware, actions, update events
src/fsm/           FsmStorage contract, MemoryStorage, SQLite, Redis, scenes, context
src/polling.blood  getUpdates loop
src/webhook.blood  webhook handler + http.App layer
src/bot/           Bot client, transport, multipart, convenience helpers
src/types/         handwritten InputFile and union helpers
src/generated/     generated code only (enums, types, methods)
tools/             deterministic generator
schema/            pinned Bot API 10.5 snapshot + metadata
```

Layer dependencies: `util` is pure (apart from shared types); the `bloodgram.fsm` storage/context core depends only on std/p`bsqlite`; `bloodgram.scenes` takes `dispatcher.EventContext` for session-style scene helpers; `dispatcher` depends on bot, types, fsm and util; `polling`/`webhook` compose dispatcher and bot; `bot` depends on transport and generated methods.

## Generated data model

- Concrete Bot API types are Blood structs generated from `schema/botapi-10.5.json`. Required fields are plain types; optional fields are `Option<T>` with `.None` defaults and `@std.Json(omit_empty: true)` so requests omit unset fields.
- String enums from Bot API are generated as Blood enums with `@std.Json(rename: ...)` values.
- Union types are generated as Blood enums with payload variants and a handwritten `std.Json` implementation: tagged by the discriminator field where the Bot API defines one, try-decode for untagged object unions, and explicit handling for `ChatIdUnion`, `InputFileUnion`, `MaybeInaccessibleMessageUnion` and `RichTextUnion`.
- `InputFile` is a handwritten upload descriptor (`attach_name`, `filename`, `data`, `mime_type`) serialized as `attach://<name>` with multipart file parts.
- The generator is a deterministic Blood program (`tools/botapi_gen`); regenerating from the pinned schema reproduces `src/generated/` byte-for-byte.

## Bot client and transport

- `Bot` owns token, transport configuration, retry policy, defaults and cached profile. Generated wrappers apply `DefaultBotProperties` for fields the method supports and route requests with files through `call_with_files`.
- `transport.execute_with_retry` classifies failures: retryable API statuses (`429`, `5xx`) and retryable transport failures use exponential backoff bounded by `retry_max_ms`, honouring `retry_after` hints.
- `multipart.build` turns top-level `attach://` fields into file parts and sends remaining files by `attach_name`.
- Errors are typed: `TelegramError` preserves code, description, `retry_after`, `migrate_to_chat_id`; `BotError` wraps API, transport, token, response, decode and storage failures.

## Dispatcher and actions

- Handlers are plain function pointers with no capture and no effects; they return `HandlerOutput` containing result, declarative `Action`s and FSM changes. This keeps dispatch deterministic and handlers trivially testable.
- `dispatch` loads FSM record before middleware, runs matching handlers in registration order, applies FSM changes after each handler, executes returned actions through the bot and stops according to `Handled`/`Stop`/`Skip` semantics.
- `Skip` executes its actions then continues to later matching handlers; `Stop` cancels the update; `Handled` stops after actions.
- Callback auto-answering is opt-in via `Dispatcher.auto_answer_callbacks` and only answers when neither the handler nor an error handler already answered.
- `Dispatcher.merge` appends handler lists from another dispatcher. Function-pointer vectors are copied via the standard library clone safely; middleware stays on the source dispatcher to avoid moving closure state across borrow boundaries.
- Filters are enums of pure predicates (`matches_message`, etc.) with combinators (`AnyOf`, `AllOf`, `NoneOf`). Chat member filters inspect status transitions with `MemberStatusMatch`.

## FSM and scenes

- `FsmStorage` is a shareable service with six operations (`load`, `save`, `clear`, `set_state`, `set_data`, `clear_data`). `MemoryStorage` uses a shared mutex map; `SqliteStorage` opens the database file per operation with `pkg/bsqlite`, stores state nullable and data as JSON and runs schema migrations; `SqliteStorageTtl` adds sliding expiry and `RedisFsmStorage` stores records in Redis hashes over a `RedisLink`.
- `FsmStrategy` determines the key layout through `key_for`: user-in-chat (default), chat-wide, forum-topic, global-user and global.
- Scenes are encoded in the FSM state string as `scene:<name>` or `scene:<name>:<step>`. Navigation history lives in FSM data and pure helpers return `FsmChange` or `Vec<FsmChange>` so handlers stay effect-free.

## Webhooks and threading

- `http.App` layers may serve requests on worker threads. Handler function pointers are not Portable across threads, so `WebhookApp` does not store a dispatcher. Instead it requires a user-provided `WebhookRouter` service layer whose `build()` returns a fresh dispatcher per request inside the worker. Shared bot/secret state is held in a mutex-protected snapshot cloned per request.
- Secret comparison uses the configured secret token (when non-empty) and returns `403` on mismatch; a malformed update returns `400`; dispatch failure returns `500`.

## Utilities

- UTF-16 helpers convert between Telegram entity offsets and Blood byte indexes, accounting for UTF-16 surrogate pairs (emoji).
- HTML/MarkdownV2 parsers produce `ParsedText { text, entities }` with strict error reporting; unparsers rebuild markup with a stack that handles nested and crossing entities and HTML-only blocks.
- Callback data uses `:`-separated parts with a 64-byte budget, checked at pack time.
- WebApp `initData` and Login Widget verification implement Telegram HMAC-SHA256 algorithms with reference vectors in tests.

## Deviations from aiogram

- No runtime introspection or pydantic-style dynamic validation: filtering, dependency injection and middleware are typed Blood constructs.
- Timestamps and durations are integers (Unix time) at the API boundary.
- The generator is a Blood program (`tools/botapi_gen`), not Python codegen.
- Webhook layer requires a router service layer because Blood function pointers cannot cross worker threads.
- Error handling uses Blood `fails` rows (`BotError`) rather than exception classes.

## Testing strategy

- Protocol logic is tested offline with `http.Client.Stub`, fixed clocks and in-memory/temp SQLite storage.
- Generated codecs are covered by JSON roundtrip tests.
- Entity parsers/unparsers use reference and roundtrip corpora.
- Every feature batch adds meaningful assertions; lint flags tests that cannot fail.
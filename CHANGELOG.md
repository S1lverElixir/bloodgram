# Changelog

All notable changes to `bloodgram` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Patch releases contain backward-compatible fixes, minor releases add backward-compatible features, and major releases are reserved for breaking changes.

## [Unreleased]

### Added
- `parse_html` and `unparse_html` support for Telegram `<span class="tg-spoiler">` and `<tg-time>` (`date_time` entities).
- Optional Redis-backed FSM storage: `RedisLink` service, `RedisTcp` transport layer, RESP2 command encoder/reply decoder and `RedisFsmStorage(prefix)` FSM layer.
- SQLite FSM schema versioning and automatic migration of legacy `fsm` tables to add `expires_at`, plus `SqliteStorageTtl(path, ttl_secs)` sliding-TTL layer with expiry checks and refresh on writes.
- Tests for RESP encoding/decoding, Redis FSM semantics, legacy SQLite migration and TTL expiry/refresh using `std.sys.Clock.Test`.
- Dispatcher error handlers: `ErrorHandler`, `Dispatcher.on_error` invoked when handler actions fail with a `BotError`; `Skip` tries the next error handler, `Handled`/`Stop` swallows the failure, error-handler FSM changes are persisted, and unresolved failures re-raise the original error.
- Tests for error-handler recovery, propagation without handlers and persisted error-handler FSM changes.
- Payment and game helpers on `Bot`: `send_invoice_of`, `answer_pre_checkout_of`, `answer_shipping_of`, `send_game_to`, `set_game_score_of` and `get_game_high_scores_of`.
- Deterministic property corpus tests for UTF-16 splitting/truncation, HTML escape/parse roundtrips and callback-data packing, including a fix so `split_text` never drops a code point when `max_utf16` is smaller than the next surrogate pair.

### Fixed
- Fixed automatic callback answering sending a duplicate `answerCallbackQuery` when a handler or error handler already answered.
- Imported PR #4 follow-ups: chat boost updates populate `ctx.user` from the boost source; HTML numeric character references apply HTML5 replacement rules for NUL, surrogates, out-of-range values and C1 controls; added `InputFile` sticker upload regression tests.
- Imported the audit fixes from PR #3 (merged): safe `retry_after` cap without integer overflow; MIME header CRLF sanitization; `InputFile` attachment collection for `setChatPhoto`, `setWebhook` and `uploadStickerFile`; `RichTextMention` uses the `mention` tag while `text_mention` stays for user mentions; venue variants decode before location subsets; `EventContext` fills user/chat/thread for all update payloads; case-insensitive command mentions; root scene detection in `is_in_scene`; accurate `scene_leave` docs; UTF-16 slice overflow guard; strict deep-link username validation; whitespace-aware `parse_command` trimming; HTML quoted-attribute tag ends and numeric character references; MarkdownV2 pre escapes, link labels with formatting/code spans/escapes, identical-span closing order and missing-user mentions; LivePhoto media conversion.
- Fixed `split_text` to include the next whole code point when `max_utf16` cannot fit it instead of stopping early and dropping remaining text.

## [1.1.0] - 2026-12-28

Additive release on Blood 0.0.25. Suite: **196 tests**.

### Added
- `Dispatcher.merge` combines handlers from another dispatcher/router into an existing dispatcher (middleware remains on the source dispatcher).
- `util.parse_command` parses `/command@username args` into the command name and argument tail.
- Tests for dispatcher merging and command parsing.

### Changed
- Documentation, toolchain references and package metadata synchronized across `README.md`, `docs/GUIDE.md`, `AGENTS.md`, `package.blood`, `blood-resource.json`, `docs/PLAN.md`, `docs/ROADMAP.md` and `CHANGELOG.md`.
- Package version on `main` is `1.1.0`; install commands reference `@v1.1.0`.
- Expanded the documentation set with getting-started, cookbook and testing guides plus consolidated release notes.
- Restored consistent status, version, install tag, test count and feature descriptions across all documents.

### Fixed
- Corrected generated type count from 393 to 395 structs (plus 37 unions, 38 enums, 194 method parameter structs and 193 typed `Bot` wrappers).
- Fixed the non-compiling FSM strategy example in `docs/GUIDE.md`.
- Reordered changelog entries newest-first and moved stale `Unreleased` items into the `1.0.0` release where they shipped.
- Removed stale Blood `0.0.23` references in favor of the pinned `0.0.25` toolchain.

## [1.0.0] - 2026-12-28

First stable release on Blood 0.0.25, pinned to Telegram Bot API 10.5. Suite: **194 tests** at the release commit.

### Added

#### Generated Bot API 10.5 surface
- Pinned Bot API 10.5 schema snapshot under `schema/` and deterministic Blood generator under `tools/botapi_gen`.
- 38 enums, 395 structs, 37 unions, 194 method parameter structs, method catalog and 193 typed `Bot` wrappers generated under `src/generated/`.

#### Bot client and transport
- `bloodgram.bot.Bot` with typed calls, raw calls, file uploads/downloads, cached `get_me`/`username` and `DefaultBotProperties` application.
- HTTP transport on `pkg/http` with JSON and multipart bodies, timeouts, retry classification, exponential backoff, response-size limits and typed `TelegramError`/`BotError`.
- Token validation and redaction helpers, multipart encoder with `attach://` handling and file quoting.
- Convenience helpers for text/HTML/MarkdownV2 messages, URL media of all kinds, media groups, locations, contacts, polls/quizzes, dice, video notes, long messages, chat actions, webhook setup/removal, message forwarding/copy/edit/delete/pin, chat management, member moderation and callback answers.

#### Dispatcher, filters and actions
- Dispatcher with typed handlers for messages, callbacks, inline queries, chosen inline results, polls, poll answers, pre-checkout, shipping, join requests, reactions, business connections, chat member updates and generic updates.
- Handler results (`Handled`, `Skip`, `Stop`), declarative actions, middleware chain with `Continue`/`Stop`, workflow data, FSM loading/applying and automatic callback answering.
- Filters for commands, command start, text, chat type, update kind, callback data, inline query prefixes, state, scenes, chat member transitions, chat/user ids, custom predicates and `AnyOf`/`AllOf`/`NoneOf` combinators.

#### FSM and scenes
- `FsmStorage` service contract, `MemoryStorage` and SQLite-backed `SqliteStorage` on `pkg/bsqlite`.
- `FsmStrategy` isolation modes, typed `FsmContext` helpers and scene/wizard state helpers with history.

#### Polling and webhooks
- Long polling with `poll_once` and `run_polling`.
- Webhook handler with secret-token validation and `WebhookApp` layer using `WebhookRouter` to build a stateless dispatcher per request.

#### Utilities and formatting
- UTF-16 length/to-byte/slice helpers, `truncate_text`, `split_text`, HTML and MarkdownV2 escaping.
- Entity builders, `parse_html`, `parse_markdown_v2`, `unparse_html` and `unparse_markdown_v2` with nested/crossing entity support.
- Inline/reply keyboard builders including WebApp, switch-inline, contact and location buttons; media group builders.
- Callback-data pack/unpack helpers, deep-link and start-payload helpers.
- WebApp `initData` HMAC validation and Telegram Login Widget verification.

#### Testing, examples and tooling
- Offline update builders and action inspection helpers in `bloodgram.test`.
- Runnable examples: `echo`, `echo_bot`, `fsm_form`, `webhook_bot`.
- CI workflow pinned to Blood 0.0.25 with lock check, check/test/lint, smoke example build/run and daily cache pruning.
- Documentation set (`README`, guides, design notes, roadmap, plan, security policy, development log) and Awesome Blood manifest.

### Fixed
- Restored passing lint/check/test gates after Blood 0.0.25 upgrade and documentation corrections.

## [0.1.0] - 2026-12-27

First public pre-alpha preview on Blood 0.0.23.

### Added
- Initial Bot API 10.5 schema snapshot and code generator.
- Typed errors, token utilities, HTTP transport, multipart uploads and typed `Bot` client.
- Dispatcher core with typed handlers, filters, actions, middleware and `EventContext`.
- FSM storage contract with in-memory and SQLite backends, scene helpers.
- Long polling, webhook handling and `WebhookApp`.
- Initial formatting, keyboard, callback, deep-link and WebApp utilities.
- Offline test helpers, examples, CI workflow and initial documentation.

[Unreleased]: https://github.com/BlindMaster24/bloodgram/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/BlindMaster24/bloodgram/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/BlindMaster24/bloodgram/compare/v0.1.0...v1.0.0
[0.1.0]: https://github.com/BlindMaster24/bloodgram/releases/tag/v0.1.0
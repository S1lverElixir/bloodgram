# Development log

Chronological record of changes, the reason for each, and how it was verified. Newest entries at the bottom.

## 2026-12-25 — scaffold and Bot API 10.5 code generator
- Created bloodgram workspace, package manifests, schema snapshot, provenance, MIT license, CI workflow; pinned toolchain 0.0.23. Verified with blood check/test/build.
- Built Blood generator `tools/botapi_gen` (enums, structs, unions, method structs, catalog, typed Bot wrappers). Reason: keep Bot API 10.5 coverage reproducible from the pinned schema. Verified by regenerating and running JSON roundtrip tests.

## 2026-12-26/27 — runtime foundation
- `errors.blood`, `token.blood`: typed Telegram errors, error envelope parsing, token shape validation and redaction. Reason: single canonical error model and safe logs. Verified: 8 tests.
- `transport.blood`, `multipart.blood`: HTTP transport on pkg/http, JSON/multipart requests, retry classification and backoff, upload/download. Reason: isolate protocol details and make failures testable offline. Verified: 11 transport tests + 7 multipart tests with http.Client.Stub.
- `bot.blood` + generated wrappers: Bot config/defaults, cached getMe, download, 193 typed method wrappers and InputFile attachments. Verified: 8 bot tests.
- Dispatcher, filters, middleware, actions, EventContext; polling loop and webhook handler/layer. Verified: 14 dispatcher tests + 9 polling/webhook tests.

## 2026-12-27 — restructure, FSM, CI fixes
- Moved sources to `src/` and generated code to `src/generated/`; updated generator paths and docs. Reason: keep root clean and generated code visibly isolated. Verified: check/test pass, git records 100% renames.
- FSM storage contract, MemoryStorage, dispatcher FSM integration, SqliteStorage on pkg/bsqlite, FsmContext helpers and scene state helpers. Verified: 9 + 6 + 3 SQLite tests.
- CI fixes: fetch packages before lock check; cache BLOOD_DB; daily cache prune; pin setup-blood to commit; add SECURITY.md. Verified: CI run 52107816476 success (SQLite commit), 52108280893 success.
- Utilities: UTF-16 helpers, HTML/MarkdownV2 escaping, entity builders, keyboards, callback data codec, deep links, WebApp initData HMAC. Verified: 12 tests; lint clean.
- Awesome Blood PR #137 opened and issue #1 answered.
- In progress: offline testing helpers (src/test/fake.blood) — action accessors were adjusted to return owned values; waiting for check.

## 2026-12-27 — testing helpers, examples, docs
- Added bloodgram.test update builders and action assertions (5 tests). Reason: offline tests without HTTP boilerplate. Verified: blood check/test/lint.
- Closed Awesome Blood tracking issue #1 after opening PR #137.
- Added real examples echo_bot, fsm_form, webhook_bot; fixed webhook example to provide http.Client.Host. Reason: smoke example alone did not show real usage. Verified: blood check, lint clean, echo_bot/fsm_form/webhook_bot build.
- Added blood-resource.json manifest for Awesome Blood and rewrote README with layout, examples, library tour and aiogram inspiration note.
- Added src/util/unparse.blood: unparse_html and unparse_markdown_v2 with UTF-16 spans, nested/crossing entity stack, code/pre escaping, links, mentions, blockquotes/custom emoji (HTML); 7 tests. Full suite 138 tests pass.
- Telegram Login Widget verification: auth_widget_check_string, verify_auth_widget, verify_auth_widget_query with percent-decoding and HMAC-SHA256 reference vector tests (2 tests). Suite 140 tests.
- ChatMemberFilter (Any, State, Transition with MemberStatusMatch Any/One/Many, Custom) replacing BasicFilter for chat_member handlers; 3 tests incl. dispatcher routing.
- Added HTML to text+entities parser parse_html in src/util/html_parse.blood: tags b/strong/i/em/u/ins/s/strike/del/tg-spoiler/code/pre (language via nested code class)/a (href and tg://user?id mention)/blockquote expandable/tg-emoji emoji-id, entity decoding, UTF-16 offsets with emoji surrogate-pair accounting, strict error reporting; 5 tests incl. unparse roundtrip and malformed markup.
- Added pure scene/wizard helpers in src/fsm/scenes.blood: scene:<name>[:<step>] parsing, enter/enter_step/leave/step_change FSM changes, history stack in FSM data, HandlerOutput.with_fsm_changes, 3 tests incl. dispatcher integration; plus Blood 0.0.25 upgrade (toolchain/packages/CI).
- Added parse_markdown_v2 in src/util/markdown_parse.blood: formatting markers (* _ __ ~ ||), code/pre with language, links/mentions, escapes, UTF-16 offsets, malformed-input errors; 4 tests incl. unparse roundtrip.
- Added src/util/media.blood: media_photo/video/document/audio build MediaUnion items for sendMediaGroup, as_input_media conversion for editMessageMedia; 2 tests (157 total).
- Added Action.answer_callback/chat_action and HandlerOutput.answer_callback helpers; 1 test (158 total).
- Added src/util/split.blood: truncate_text and split_text with UTF-16/emoji-safe boundaries and entity clipping/shifting; 2 tests (160 total).
- Added inline_web_app_button and inline_switch_inline_button helpers; 1 test (161 total).
- Added Action.edit_text and Action.delete_message helpers; 1 test (162 total).
- Added Scene and SceneStep filters to MessageFilter/CallbackFilter; 1 test (163 total).
- Added Bot.send_long_text chunked sender preserving entities; 1 test (164 total).
- Added FsmContext typed helpers set_str/get_str/set_i64/get_i64; 1 test (165 total).
- Added reply_contact_button and reply_location_button helpers; 1 test (166 total).
- Added MessageFilter.ChatId/UserId filters; 1 test (167 total).
- Added bold/italic/code/pre/link entity builder helpers; 1 test (168 total).
- Added Bot.send_action and Bot.typing chat action helpers; 1 test (169 total).
- Added Dispatcher auto_answer_callbacks option and auto answerCallbackQuery after handled callbacks; 1 test (170 total).
- Added Bot.send_html and Bot.send_markdown_v2 parse_mode helpers; 1 test (171 total).
- Added FsmContext.set_bool/get_bool helpers; 1 test (172 total); README feature summary updated.
- Added Bot.set_webhook_url and Bot.remove_webhook helpers; 1 test (173 total).
- Added callback_pack_i64/callback_unpack_i64 helpers; 1 test (174 total).
- Added callback_parts raw splitter; 1 test (175 total).
- Added HTML/MarkdownV2 entity roundtrip tests with emoji; 2 tests (177 total).
- Refreshed docs/PLAN.md roadmap and CHANGELOG Unreleased; tests refreshed.
- Added entity helpers underline/strikethrough/spoiler; roadmap/changelog refreshed.
- Added callback_prefix helper; 1 test (179 total).
- Added Bot.send_photo_url helper; 1 test (180 total).
- Added Action.answer_callback_url helper; 1 test (181 total).
- Added Bot.download_to_file helper; 1 test (182 total).
- Added Bot.send_media_group_of helper; 1 test (183 total).
- Added Bot.send_location_to helper; 1 test (184 total).
- Added callback_matches_prefix helper; 1 test (185 total).
- Big batch: Bot.send_document_url, send_video_url, send_voice_url; callback helpers/tests; docs/ROADMAP.md 1.0 versioning plan.
- DEVLOG: docs/ROADMAP.md added with versioning policy and targets through 1.0.0.
- Added send_audio_url/send_animation_url/send_sticker_url, forward/copy/edit/delete/pin/unpin/ban/unban helpers; 2 tests (189 total).
- Added set_commands_of/get_webhook_info_of/answer_callback_text helpers and test (190 total).
- Added send_poll_regular/send_quiz/send_contact_of helpers and test (191 total).
- Added dice/video_note/chat/member helpers + deterministic callback/UTF-16 corpus tests; 2 tests (193 total).
- Prepared stable v1.0.0 documentation: updated CHANGELOG, README status and ROADMAP with post-1.0 additive backlog.
- Added Dispatcher.merge handler aggregation and test (195 total).
- Added util.parse_command(text) helper and test (196 total).
- Prepared additive v1.1.0 release notes and README status update.
- Merged community PR #2 (docs sync: Blood 0.0.25 references, install tag, counts, GUIDE FSM snippet).
- Consolidated documentation for the single v1.0.0 release: rewrote README, GUIDE, DESIGN, ROADMAP, PLAN, SECURITY, AGENTS, CHANGELOG (Keep a Changelog categories) and blood-resource.json; aligned package version to 1.0.0.
- Merged PR #2 (documentation sync: Blood 0.0.25, install tag, struct count, GUIDE FSM example, release metadata); thanked contributor in English.
- Consolidated documentation suite before further feature work: rewrote README, CHANGELOG (Keep a Changelog categories, Unreleased + 1.1.0/1.0.0/0.1.0), GUIDE, DESIGN, ROADMAP, PLAN, SECURITY, blood-resource.json (version 1.1.0, maturity beta), added GETTING_STARTED/COOKBOOK/TESTING guides and examples/README.md; verified build/test/lint gates.
- Added Redis FSM storage (RESP2 codec, RedisLink/RedisTcp, RedisFsmStorage) and SQLite migrations/TTL layer (SqliteStorageTtl, schema_version, expires_at migration); 5 new tests.
- Added Dispatcher error handlers (on_error, ErrorHandler, merge support, FSM changes) and 3 tests.
- Reviewed, approved and merged PR #3 (20 bug fixes, 37 regression tests): verified clean merge with main, 241 tests, lint clean, deterministic generator output; commented in English.
- Added payment/game Bot helpers (1 test), deterministic property corpus tests for UTF-16/HTML/callback invariants (4 tests), and fixed split_text surrogate-pair progress.
- Merged PR #4 follow-ups: chat boost updates populate ctx.user, HTML5 numeric character references, InputFile sticker upload coverage (254 tests).

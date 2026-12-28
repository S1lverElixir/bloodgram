# bloodgram guide

Walkthrough and reference for the public API of `bloodgram` on Blood 0.0.25 (Bot API 10.5). For installation and a first bot see [GETTING_STARTED.md](GETTING_STARTED.md); for task recipes see [COOKBOOK.md](COOKBOOK.md); for offline testing see [TESTING.md](TESTING.md). This guide tracks `main`; items marked **Unreleased** are not in the `v1.1.0` tag.

## 1. Bot client

```blood
let bot = bloodgram.bot.Bot.new(token)
let msg = bot.send_message(bloodgram.methods.SendMessage {
    text: "hi",
    chat_id: Option.Some(bloodgram.types.ChatIdUnion.Integer(10)),
})?
```

- `Bot.new(token)` creates a client with default transport, retry settings and defaults.
- `Bot.from_config(BotConfig { token, transport, max_retries, retry_base_ms, retry_max_ms, defaults })` customizes the client. `Bot` exposes its public fields `token`, `transport`, `max_retries`, `retry_base_ms`, `retry_max_ms`, `defaults`, `bot_id` and `cached_me`.
- `DefaultBotProperties { parse_mode, disable_notification, protect_content }` are applied by generated wrappers when the corresponding method field is unset.
- Generated wrappers cover 193 Bot API 10.5 methods (for example `send_message`, `get_updates`, `answer_callback_query`, `send_photo`). Zero-argument methods take only `b`.
- `bot.call<P, R>(method, params)` encodes typed parameters and decodes a typed result; `bot.call_empty<R>(method)` is for methods without parameters.
- `bot.call_with_files<P, R>(method, params, files)` sends multipart requests. Upload methods with `InputFileUnion.File(InputFile { attach_name, filename, data, mime_type })` switch to multipart automatically.
- `bot.call_raw(method, params_json, files)` returns `std.json.Value` for unmodelled or experimental methods.
- `bot.get_me()` caches the bot profile and `bot.username()` returns the cached username; `bot.download_file(file_path)` and `bot.download_to_file(file_path, dest_path)` fetch files.
- `token_bot_id(token)` extracts the numeric prefix without performing I/O. `valid_token` and `redact_token` live in `bloodgram`.

### Convenience helpers on `Bot`

Helpers are thin typed wrappers over generated methods and live in `src/bot/actions.blood` and `src/bot/send_long.blood`:

- Text and formatting: `send_html`, `send_markdown_v2`, `send_long_text` (splits at UTF-16 boundaries preserving entities).
- Actions: `send_action`, `typing`.
- URLs and media: `send_photo_url`, `send_document_url`, `send_video_url`, `send_voice_url`, `send_audio_url`, `send_animation_url`, `send_sticker_url`, `send_video_note_url`, `send_media_group_of`, `send_location_to`.
- Interactive: `send_poll_regular`, `send_quiz`, `send_contact_of`, `send_dice_of`, `answer_callback_text`.
- Payments and games (unreleased on `main`): `send_invoice_of`, `answer_pre_checkout_of`, `answer_shipping_of`, `send_game_to`, `set_game_score_of`, `get_game_high_scores_of`.
- Management: `forward_message_to`, `copy_message_to`, `edit_message_text_of`, `delete_message_of`, `pin_message_of`, `unpin_message_of`, `ban_member_of`, `unban_member_of`, `set_commands_of`, `get_webhook_info_of`, `set_webhook_url`, `remove_webhook`.
- Chats: `set_chat_title_of`, `set_chat_description_of`, `leave_chat_of`, `get_chat_member_of`.

## 2. Transport and errors

- `bloodgram.transport.TransportConfig` controls base URL, connect/headers/total/idle timeouts and maximum response size. `endpoint`, `build_request`, `parse_response`, `execute_raw` and `execute_with_retry` handle request building, response decoding and retries; `retryable`, `retry_after_hint` and `retry_delay_ms` expose the retry policy.
- Retryable failures are API `429`/`5xx` responses and transport errors marked retryable; `retry_after` is honoured and delays back off exponentially up to `retry_max_ms`.
- `bloodgram.errors.TelegramError` carries `code`, `description`, `retry_after` and `migrate_to_chat_id`; `BotError` wraps `Api`, `Transport`, `InvalidToken`, `BadResponse`, `Decode` and `Storage` failures. `error_from_value` and `parse_error_body` parse error envelopes; `BotError.describe` renders a one-line description.
- `bloodgram.multipart.build(params_json, files, boundary)` encodes multipart bodies; `content_type(boundary)` returns the header value.

## 3. Dispatcher

```blood
priv fn on_ping(_ctx: bloodgram.dispatcher.EventContext, msg: bloodgram.types.Message) -> bloodgram.dispatcher.HandlerOutput {
    bloodgram.dispatcher.HandlerOutput.text(bloodgram.types.ChatIdUnion.Integer(msg.chat.id), "pong")
}

let d = bloodgram.dispatcher.Dispatcher.new()
d.on_message(bloodgram.dispatcher.MessageFilter.Command { name: "ping" }, on_ping)
let report = d.dispatch(bot, update)?
```

- Handlers are plain functions `fn(EventContext, Event) -> HandlerOutput`; they cannot capture or have `needs`/`fails`, so side effects are returned as `Action` values executed by the dispatcher with the bot.
- `HandlerResult`: `Handled` stops after this handler, `Skip` runs its actions and continues to the next matching handler, `Stop` cancels the update.
- `HandlerOutput` builders: `handled()`, `skip()`, `stop()`, `text(chat_id, text)`, `answer_callback(id, text)`, `with_fsm_changes(changes)`.
- Actions: `Action.call<P>(method, params)`, `Action.call_with_files`, `Action.answer_callback`, `Action.answer_callback_url`, `Action.chat_action`, `Action.edit_text`, `Action.delete_message`.
- Registration methods: `use_middleware`, `on_message`, `on_callback_query`, `on_inline_query`, `on_chosen_inline_result`, `on_chat_member`, `on_poll`, `on_poll_answer`, `on_pre_checkout_query`, `on_shipping_query`, `on_chat_join_request`, `on_message_reaction`, `on_business_connection` and `on_update`.
- Middleware is `fn(EventContext, Update) -> MiddlewareOutcome`; register it with `d.use_middleware(mw)` and return `Continue { ctx, update }` to enrich context or replace the update, or `Stop { ctx }`.
- `EventContext` carries `update_id`, `update_kind`, `bot_id`, `bot_username`, `user`, `chat`, `thread_id`, `state`, `fsm_data` and free-form `data`. `bot_username` is read from the cached `get_me` profile, so call `bot.get_me()` once before polling or handling updates if you use `@botusername` command mention matching.
- `d.set_auto_answer_callbacks(true)` answers handled callback queries automatically with `answerCallbackQuery` (and skips the automatic answer when the handler or an error handler already answered).
- `d.on_error(handler)` registers `fn(EventContext, BotError) -> HandlerOutput` error handlers (unreleased on `main`). When executing handler actions raises `BotError`, error handlers run in order: `Skip` continues to the next error handler, `Handled`/`Stop` swallows the error, and their FSM changes and actions are applied; if none handles it, the original error is re-raised.
- `d.merge(other)` appends every handler list from another dispatcher/router into `d` (source middleware stays on the source dispatcher).
- `dispatch` needs `http.Client`, `std.sys.Clock` and `bloodgram.fsm.FsmStorage`; `DispatchReport` reports `update_id`, `kind`, `handled` and `actions_run`.

### Filters

- Message: `Any`, `Command { name, require_mention }`, `CommandStart`, `Text { exact }`, `TextContains { needle }`, `ChatType { kind }`, `UpdateKind { kind }`, `State { state }`, `ChatId { chat_id }`, `UserId { user_id }`, `Scene { name }`, `SceneStep { name, step }`, `Custom { func }`, and `AnyOf`/`AllOf`/`NoneOf` combinators.
- Callback: `Any`, `Equals { data }`, `Prefix { prefix }`, `State { state }`, `Scene { name }`, `SceneStep { name, step }`, `Custom { func }` and `AnyOf`/`AllOf`/`NoneOf` combinators.
- Inline: `Any`, `QueryPrefix { prefix }`, `State { state }`, `Custom { func }` and combinators.
- Generic: `UpdateFilter` with `Any`, `Kind { kind }`, `State { state }`, `Custom { func }` and combinators; typed event kinds use `BasicFilter<T>` (`Any`, `State` or `Custom`).
- Chat member: `ChatMemberFilter` with `Any`, `State`, `Transition` (status matchers `Any`/`One`/`Many`) and `Custom`; helpers `chat_member_transition` and `chat_member_status`.

## 4. FSM and storage

```blood
let ctx = bloodgram.fsm.open_context(key)?
ctx.set_state(Option.Some("scene:form:name"))?
ctx.set_data("name", std.json.Value.Str { value: "Ann" })?
```

- `FsmStorage` is a service with `load`, `save`, `clear`, `set_state`, `set_data`, `clear_data`; shipped layers are `MemoryStorage`, `SqliteStorage(path)` (on `pkg/bsqlite`), `SqliteStorageTtl(path, ttl_secs)` (sliding expiry, requires `std.sys.Clock`; unreleased on `main`) and `RedisFsmStorage(prefix)` (requires a `RedisLink` layer such as `RedisTcp(addr, port)` and a `std.sys.Net` provider; unreleased on `main`).
- `SqliteStorage` migrates legacy `fsm` tables automatically, adds `expires_at` and records `schema_version` in `fsm_meta`; migrations are unreleased on `main`.
- Redis storage speaks RESP2; `encode_resp_command` and `decode_resp_reply` are public for reusable client code (unreleased on `main`).

For Redis, construct the address bits and provide the live network layer with both Redis layers:

```blood
let addr = std.sys.Ipv4Addr.from_octets([127u8, 0u8, 0u8, 1u8])
provide {
    std.sys.Net = std.sys.Net.Live,
    bloodgram.fsm.RedisTcp(addr.bits(), 6379u16),
    bloodgram.fsm.RedisFsmStorage("app:"),
} {
    let key = bloodgram.fsm.key_for(.UserInChat, 1i64, 2i64, 3i64, 0i64)
    let _ = bloodgram.fsm.FsmStorage.load(key)?
}
```
- Provide a storage layer: `provide { http.Client.Host, bloodgram.fsm.MemoryStorage }`.
- Storage keys isolate records by bot, chat, user and thread; `d.set_fsm_strategy(.UserInChat)` selects the default strategy (`UserInChat`), alternatives are `.Chat`, `.ChatTopic`, `.GlobalUser` and `.Global`.
- Dispatcher loads the record into `ctx.state`/`ctx.fsm_data`, then applies `HandlerOutput.fsm` changes (`SetState`, `ClearState`, `SetData`, `ClearData`, `Keep`).
- `FsmContext` typed helpers: `set_str`/`get_str`, `set_i64`/`get_i64`, `set_bool`/`get_bool`; it also provides `reload`, `clear_state`, `clear`, `get` and `is`.
- SQLite schema is created automatically on first open and data is stored as JSON.

### Scenes and wizard history

- Scenes are state strings `scene:<name>` or `scene:<name>:<step>`.
- `bloodgram.scenes` provides `scene_state(name)`, `scene_step_state(name, step)`, `parse_scene(state)`, `is_in_scene(ctx, name)`, `current_scene(ctx)`, `current_step(ctx)`, `enter(ctx, name)`, `enter_step(ctx, name, step)`, `step_change(name, step)`, `leave(ctx)`, `enter_changes`, `leave_changes`, `history(ctx)` and `history_from_data(data)`.
- `enter`, `enter_step` and `leave` return `Vec<FsmChange>`; `step_change` returns a single `FsmChange`. `enter_changes`/`leave_changes` are the pure variants.
- `history` and `history_from_data` expose the navigation stack stored under the reserved FSM data key (`bloodgram.scenes.HISTORY_FIELD`); `bloodgram.scenes.SceneInfo` is the parsed scene/step value.
- `bloodgram.fsm` also exposes step-oriented helpers: `scene_state(scene, step)`, `parse_scene_state(state)`, `is_in_scene(state, scene)`, `scene_enter(scene, step)` and `scene_leave()`.

## 5. Polling and webhooks

- `bloodgram.polling.poll_once(d, bot, cfg, offset)` returns `PollOutcome { reports, errors, next_offset }`; `run_polling(d, bot, cfg, max_batches)` loops (`0` = run until failure).
- `PollingConfig { timeout_secs, limit, allowed_updates }` defaults to 30 seconds, 100 updates and no filter.
- `bloodgram.webhook.handle_webhook(d, bot, secret, header_secret, body)` returns a status/body reply: `403` bad secret (when a secret is configured), `400` malformed update, `500` dispatch failure, `200` ok.
- `WebhookApp(bot, secret)` is an `http.App` layer serving `POST /webhook` and checking `X-Telegram-Bot-Api-Secret-Token`.
- Because handler function pointers are not Portable across worker threads, the layer needs a user-provided `bloodgram.webhook.WebhookRouter` service whose stateless layer returns a fresh `Dispatcher` in `build()`; see `examples/webhook_bot.blood`.

## 6. Formatting, entities and splitting

- Escaping: `escape_html`, `escape_markdown_v2`.
- UTF-16: `utf16_len`, `utf16_to_byte`, `utf16_slice`.
- Entity builders: `entity(kind, offset, length)`, `text_link_entity`, `bold_entity`, `italic_entity`, `code_entity`, `pre_entity(offset, length, language)`, `link_entity`, `underline_entity`, `strikethrough_entity`, `spoiler_entity`.
- Parsing formatted text into plain text plus entities: `parse_html(input)` and `parse_markdown_v2(input)` return `ParsedText` and fail with typed errors on malformed markup.
- Rendering plain text plus entities back to markup: `unparse_html(text, entities)` and `unparse_markdown_v2(text, entities)` handle nested/crossing entities, links, mentions, code/pre language and HTML-only blockquote/custom emoji.
- Splitting: `truncate_text(text, entities, max_utf16)` and `split_text(text, entities, max_utf16)` return `TextChunk` values with entities clipped/shifted; `Bot.send_long_text` sends all chunks. For a positive `max_utf16`, `split_text` does not drop text: if the limit is smaller than the next code point (for example 1 with an emoji), that chunk includes the whole surrogate pair; for `max_utf16 == 0`, it returns no chunks.

## 7. Keyboards, media, callbacks and links

- Keyboards: `inline_button`, `inline_url_button`, `inline_web_app_button`, `inline_switch_inline_button`, `inline_keyboard`, `reply_button`, `reply_contact_button`, `reply_location_button`, `reply_keyboard`, `remove_keyboard`.
- Media: `media_photo`, `media_video`, `media_document`, `media_audio`, `as_input_media`.
- Callback data: `callback_pack(prefix, parts)`, `callback_unpack(prefix, data)` (':' separator, 64-byte limit), `callback_pack_i64`, `callback_unpack_i64`, `callback_parts`, `callback_prefix`, `callback_matches_prefix`.
- Deep links: `deep_link(username, payload)` accepts only ASCII letters, digits and `_` in the username (optionally prefixed with `@`) and validates the payload with `valid_start_payload(payload)`.
- Commands: `bloodgram.util.parse_command("/ban@mybot user 1")` returns `Some(("ban", "user 1"))`, splitting on any whitespace and trimming the argument tail; `bloodgram.dispatcher.parse_command` returns `Option<CommandMatch>` with the mention.

## 8. WebApp and Login Widget verification

- `verify_webapp_init_data(init_data, bot_token)` checks the HMAC-SHA256 signature and returns `Option<WebAppInitData>` (`Some` when valid).
- `auth_widget_check_string(data)` builds the canonical check string from `AuthWidgetData`.
- `verify_auth_widget(data, bot_token)` returns `bool` and verifies an already parsed `AuthWidgetData`; `verify_auth_widget_query(query, bot_token)` returns `Option<AuthWidgetData>`, percent-decodes the raw query string and verifies its HMAC-SHA256 signature. Both check the signature.

## 9. Offline testing

See [TESTING.md](TESTING.md) for the full workflow. At a glance:

- `bloodgram.test` provides `user`, `private_chat`, `message_update`, `chat_message_update`, `callback_update`, `test_context`, and action accessors `action_method`, `action_params_json`, `action_param_str`, `action_param_i64`, `action_files`.
- Provide `http.Client.Stub(http.ClientStubConfig.empty())`, `std.sys.Clock.Fixed` and `bloodgram.fsm.MemoryStorage` for offline bot/dispatcher tests.
- SQLite tests use `std.sys.SystemFs`, `std.sys.SystemEnv` and `std.r#test.TempDir`.

## 10. Additional public API reference

- Root: `bloodgram.api_version()`, `bloodgram.valid_token(token)`, `bloodgram.redact_token(text, token)`.
- Generated surface: `bloodgram.enums`, `bloodgram.types` and `bloodgram.methods` contain the Bot API 10.5 enums, structs, unions and method parameter structs; `bloodgram.methods.ALL_METHODS` and `bloodgram.methods.return_type(method)` expose the catalog.
- Events: `bloodgram.events.UpdateKind`, `kind_of(update)`, `is_message_kind(kind)` and `message_of(update)`.
- Types: `bloodgram.types.InputFile` (with `InputFile.attach_uri`), `InputFileUnion` and `MessageOrBoolUnion`.
- Dispatch helpers: `bloodgram.dispatcher.parse_command` returns `Option<CommandMatch>`; `matches_message`, `matches_callback`, `matches_inline`, `matches_update`, `matches_basic` and `matches_chat_member` are public predicates. The handler structs (`MessageHandler`, `CallbackHandler`, `InlineHandler`, `ChosenInlineHandler`, `PollHandler`, `PollAnswerHandler`, `PreCheckoutHandler`, `ShippingHandler`, `JoinRequestHandler`, `ReactionHandler`, `BusinessConnectionHandler`, `ChatMemberHandler`, `UpdateHandler`, `ErrorHandler`) are exposed in the `Dispatcher` fields.
- FSM: `FsmRecord`, `StorageKey` (with `StorageKey.text`), `StorageError`, `load_record(key)`, `FsmChange`, `SceneState`; Redis types `RedisReply`, `RedisLink` and `RedisTcp`.
- Parsing/formatting types: `ParsedText`, `HtmlParseError`, `MarkdownParseError`, `TextChunk`, `bloodgram.util.CALLBACK_DATA_MAX_BYTES`.
- WebApp/Login: `WebAppInitData`, `AuthWidgetData`.
- Webhooks: `WebhookReply`, `handle_webhook`, `WebhookRouter`, `WebhookApp`.
- Testing: `bloodgram.test` provides update builders and action accessors listed in [TESTING.md](TESTING.md).
# bloodgram cookbook

Task-oriented recipes built on the public API. Each snippet shows the relevant exported calls and assumes surrounding setup such as `bot`, `d` and handler variables unless defined in the snippet. This guide tracks `main`; sections labeled `unreleased on main` require `main` and are not in the `v1.1.0` tag.

## Commands with arguments

```blood
priv fn on_ban(_ctx: bloodgram.dispatcher.EventContext, msg: bloodgram.types.Message) -> bloodgram.dispatcher.HandlerOutput {
    match bloodgram.util.parse_command(msg.text ?? "") {
        .Some(parsed) => bloodgram.dispatcher.HandlerOutput.text(
            bloodgram.types.ChatIdUnion.Integer(msg.chat.id),
            "banning: ${parsed.1}",
        ),
        .None => bloodgram.dispatcher.HandlerOutput.handled(),
    }
}

d.on_message(bloodgram.dispatcher.MessageFilter.Command { name: "ban" }, on_ban)
```

Use `MessageFilter.CommandStart` for `/start`; to require an explicit `@botusername` (for example in groups), use `MessageFilter.Command { name: "start", require_mention: true }`. Mention matching compares against `ctx.bot_username`, which is empty until `bot.get_me()` has cached the bot profile; call `bot.get_me()` once before polling or handling updates if you rely on `@botusername` commands.

## Callback buttons

```blood
d.set_auto_answer_callbacks(true)

priv fn on_page(_ctx: bloodgram.dispatcher.EventContext, cq: bloodgram.types.CallbackQuery) -> bloodgram.dispatcher.HandlerOutput {
    let out = bloodgram.dispatcher.HandlerOutput.handled()
    out.actions.push(bloodgram.dispatcher.Action.edit_text(
        bloodgram.types.ChatIdUnion.Integer(10),
        5i64,
        "page 2",
    ))
    out
}

d.on_callback_query(bloodgram.dispatcher.CallbackFilter.Prefix { prefix: "page:" }, on_page)
```

Pack and unpack callback payloads with `bloodgram.util.callback_pack("page", parts)` and `callback_unpack("page", data)`; values are capped at 64 bytes.

## Keyboards

```blood
let markup = bloodgram.util.inline_keyboard([
    [bloodgram.util.inline_button("Yes", "answer:yes"), bloodgram.util.inline_button("No", "answer:no")],
    [bloodgram.util.inline_url_button("Docs", "https://core.telegram.org/bots/api")],
])
```

Reply keyboards: `reply_keyboard(rows, resize, one_time)`, `reply_contact_button`, `reply_location_button`, `remove_keyboard()`.
WebApp and switch-inline buttons: `inline_web_app_button`, `inline_switch_inline_button`.

## Formatting text safely

```blood
let text = bloodgram.util.escape_html("1 < 2 & 3 > 2")
let entities = bloodgram.util.parse_html("<b>hello</b> <a href=\"https://example.com\">world</a>")?
let rendered = bloodgram.util.unparse_markdown_v2(entities.text, entities.entities)
```

`parse_html` / `parse_markdown_v2` produce UTF-16 offsets with emoji surrogate-pair accounting. `unparse_html` / `unparse_markdown_v2` handle nested and crossing entities. Use `Bot.send_long_text` to send text longer than 4096 UTF-16 units while keeping entities intact. For `max_utf16 == 0`, `split_text` returns no chunks.

## Sending media groups

```blood
let media: Vec<bloodgram.types.MediaUnion> = [
    bloodgram.util.media_photo("https://example.com/1.jpg", Option.Some("One")),
    bloodgram.util.media_photo("https://example.com/2.jpg", Option.Some("Two")),
]
let messages = bot.send_media_group_of(bloodgram.types.ChatIdUnion.Integer(10), media)?
```

Edit existing media with `as_input_media(media_item)`.

## Polls and quizzes

```blood
let options: Vec<str> = ["Red", "Blue"]
let poll = bot.send_poll_regular(bloodgram.types.ChatIdUnion.Integer(10), "Pick a color", options)?
let quiz = bot.send_quiz(bloodgram.types.ChatIdUnion.Integer(10), "2 + 2?", options, 1i64)?
```

## Scenes and multi-step forms

```blood
priv fn on_start(_ctx: bloodgram.dispatcher.EventContext, msg: bloodgram.types.Message) -> bloodgram.dispatcher.HandlerOutput {
    let out = bloodgram.dispatcher.HandlerOutput.text(bloodgram.types.ChatIdUnion.Integer(msg.chat.id), "What is your name?")
    out.fsm.push(bloodgram.fsm.scene_enter("form", "name"))
    out
}

d.on_message(bloodgram.dispatcher.MessageFilter.Scene { name: "form" }, on_step)
```

Use `MessageFilter.SceneStep { name: "form", step: "name" }` to route exact steps, `bloodgram.fsm.scene_leave()` to clear the state, and `bloodgram.scenes.leave(ctx)` to return to the previous scene from history; read stored answers with `ctx.fsm_data` (or `FsmContext` helpers).

## Stateful data helpers

```blood
let key = bloodgram.fsm.key_for(.UserInChat, 123482, 10i64, 42i64, 0i64)
let fctx = bloodgram.fsm.open_context(key)?
fctx.set_str("name", "Ann")?
let name = fctx.get_str("name") ?? ""
```

`StorageKey` can also be built directly; `StorageKey.text()` produces the canonical key used by storage backends.

## Webhooks with WebhookRouter

```blood
priv layer AppRouter: bloodgram.webhook.WebhookRouter {
    fn build() -> bloodgram.dispatcher.Dispatcher {
        let d = bloodgram.dispatcher.Dispatcher.new()
        d.on_message(bloodgram.dispatcher.MessageFilter.Any, on_any)
        d
    }
}

provide { http.Client.Host, bloodgram.fsm.MemoryStorage, AppRouter, bloodgram.webhook.WebhookApp(bot, secret) } {
    http.serve(8080)?
}
```

`handle_webhook` returns `403` for a wrong secret (when a secret is configured), `400` for a malformed update, `500` for dispatch errors and `200` on success.

## Validating WebApp and Login Widget data

```blood
match bloodgram.util.verify_webapp_init_data(init_data, bot_token) {
    .Some(data) => { /* trust data.user, data.auth_date, data.fields after checking freshness */ }
    .None => { /* reject the request */ }
}
let login = bloodgram.util.verify_auth_widget_query(query, bot_token)
```

Always verify signatures on the server before trusting user fields.

## Composing dispatchers

```blood
let app = bloodgram.dispatcher.Dispatcher.new()
let admin = bloodgram.dispatcher.Dispatcher.new()
admin.on_message(bloodgram.dispatcher.MessageFilter.Command { name: "ban" }, on_ban)
app.merge(admin)
```

`merge` appends all handler lists from `admin` into `app`. Register middleware on the target dispatcher.

## Handling errors and retries

- Catch `bloodgram.errors.BotError`; inspect `TelegramError.retry_after` and `migrate_to_chat_id` for API failures.
- The transport already retries `429` and `5xx` responses when retry budget remains; tune via `BotConfig.max_retries`, `retry_base_ms` and `retry_max_ms`.
- In polling, `run_polling` propagates fatal `BotError`s; use `poll_once` directly if you want to inspect per-batch `errors`.
## Error handlers (unreleased on main)

```blood
priv fn on_action_error(_ctx: bloodgram.dispatcher.EventContext, err: bloodgram.errors.BotError) -> bloodgram.dispatcher.HandlerOutput {
    match err {
        .Api(t) => if t.code == 400i64 {
            bloodgram.dispatcher.HandlerOutput { result: .Handled, actions: [bloodgram.dispatcher.Action.call("sendChatAction", bloodgram.methods.SendChatAction { chat_id: bloodgram.types.ChatIdUnion.Integer(10), action: "typing" })] }
        } else { bloodgram.dispatcher.HandlerOutput.skip() },
        _ => bloodgram.dispatcher.HandlerOutput.skip(),
    }
}

d.on_error(on_action_error)
```

Errors raised while executing handler actions are passed to registered error handlers. Error handlers may persist FSM changes and run fallback actions; unhandled errors keep propagating.

## Payments and games (unreleased on main)

```blood
let prices: Vec<bloodgram.types.LabeledPrice> = Vec.new()
prices.push(bloodgram.types.LabeledPrice { label: "Premium", amount: 500i64 })
let invoice = bot.send_invoice_of(cid, "Order", "Order description", "order:42", "USD", prices, Option.Some(provider_token))?
let accepted = bot.answer_pre_checkout_of("checkout-query-id", true)?
let game = bot.send_game_to(cid, "my_game")?
let score = bot.set_game_score_of(user_id, 120i64, Option.Some(chat_id), Option.Some(message_id))?
let highs = bot.get_game_high_scores_of(user_id, Option.Some(chat_id), Option.Some(message_id))?
```

For rejected queries pass `ok = false` plus `error_message`; flexible shipping uses `answer_shipping_of(query_id, true, Option.Some(options))`.

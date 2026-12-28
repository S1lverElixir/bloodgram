# Getting started with bloodgram

This guide takes you from an empty Blood project to a running Telegram bot and explains the deployment choices.

## 1. Prerequisites

- Blood `0.0.25`. The repository pins it in `workspace.blood`; in non-interactive shells export `BLOOD_TOOLCHAIN_AUTO=1`.
- Clang 16+ for native binaries.
- A Telegram bot token from [@BotFather](https://t.me/BotFather).

Verify the toolchain:

```sh
blood --version
```

## 2. Install the library

```sh
blood pkg add github:BlindMaster24/bloodgram@v1.1.0
```

Or work inside this repository directly. Run the full verification gate:

```sh
blood check
blood test
blood lint
blood build bloodgram.examples.echo.main -o echo
./echo
```

Expected output: `hello from bloodgram (Telegram Bot API 10.5)`.

## 3. Your first bot

Create `app.blood`:

```blood
namespace app

priv fn on_message(_ctx: bloodgram.dispatcher.EventContext, msg: bloodgram.types.Message) -> bloodgram.dispatcher.HandlerOutput {
    let text = msg.text ?? ""
    bloodgram.dispatcher.HandlerOutput.text(bloodgram.types.ChatIdUnion.Integer(msg.chat.id), "echo: ${text}")
}

pub fn main() needs { std.sys.Env, std.sys.Stdio } fails { std.sys.IoError, bloodgram.errors.BotError } {
    let token = std.sys.Env.var_non_empty("TELEGRAM_BOT_TOKEN") ?? ""
    if token.len() == 0 {
        std.sys.Stdio.eprintln("set TELEGRAM_BOT_TOKEN first")
        return
    }
    provide { http.Client.Host, bloodgram.fsm.MemoryStorage } {
        let bot = bloodgram.bot.Bot.new(token)
        let d = bloodgram.dispatcher.Dispatcher.new()
        d.on_message(bloodgram.dispatcher.MessageFilter.Any, on_message)
        let _ = bloodgram.polling.run_polling(d, bot, bloodgram.polling.PollingConfig {}, 0)?
    }
}
```

Set the token and run:

```sh
export TELEGRAM_BOT_TOKEN="123456:your-token"
blood run app.blood
```

Send any message to the bot; it replies with `echo: <your text>`.

## 4. What just happened?

1. `provide` supplies the two required capabilities: a live HTTP client (`http.Client.Host`) and FSM storage (`bloodgram.fsm.MemoryStorage`).
2. `Bot.new(token)` parses the numeric bot id and prepares the HTTP transport with retries.
3. `Dispatcher.new()` collects typed handlers. `on_message` registers our handler with the `Any` filter.
4. `run_polling` calls `getUpdates`, dispatches each update and executes actions returned by handlers through the bot.

## 5. Choosing polling or webhooks

Use **polling** for local development, small bots and hosts without a public HTTPS endpoint. `echo_bot` shows a complete polling bot.

Use **webhooks** for production deployments behind HTTPS and a reverse proxy:

1. Build a dispatcher inside a stateless `WebhookRouter` service layer.
2. Provide `WebhookApp(bot, secret)` together with `http.Client.Host`, `bloodgram.fsm.MemoryStorage` and `WebhookRouter`.
3. Serve with `http.serve(port)` and register the public URL with `bot.set_webhook_url("https://example.com/webhook", Option.Some(secret))`.

`examples/webhook_bot.blood` is the reference implementation. Always set a non-empty `secret_token` so the layer can validate `X-Telegram-Bot-Api-Secret-Token`.

## 6. Adding state and scenes

For multi-step conversations use FSM state and scenes:

- Return `bloodgram.fsm.scene_enter("form", "name")` in `HandlerOutput.fsm` to start a scene.
- Filter on the current scene or step with `MessageFilter.Scene` / `MessageFilter.SceneStep` (or a custom function using `bloodgram.fsm.parse_scene_state`).
- Persist fields with `FsmChange.SetData`; `bloodgram.fsm.FsmContext` exposes typed `set_str`/`get_str`, `set_i64`/`get_i64` and `set_bool`/`get_bool` helpers for direct storage access.
- Clear state with `FsmChange.ClearState` / `FsmChange.ClearData` when done.

See `examples/fsm_form.blood`, [GUIDE.md](GUIDE.md) section 4 and [COOKBOOK.md](COOKBOOK.md).

For persistence across restarts replace `MemoryStorage` with `bloodgram.fsm.SqliteStorage(path)` and provide `std.sys.SystemFs` / `std.sys.SystemEnv` as needed.

## 7. Next steps

- Browse [GUIDE.md](GUIDE.md) for the complete API surface.
- Copy task recipes from [COOKBOOK.md](COOKBOOK.md): commands, callbacks, keyboards, formatting, media, webhooks, parse modes.
- Write offline tests following [TESTING.md](TESTING.md) before hitting the live Bot API.
- Review [SECURITY.md](../SECURITY.md) before production use.

## Troubleshooting

- **`set TELEGRAM_BOT_TOKEN` message** — the environment variable is missing or empty.
- **`http.Client` capability error** — wrap the bot in `provide { http.Client.Host, ... }`.
- **`FsmStorage` capability error** — provide `bloodgram.fsm.MemoryStorage` or `SqliteStorage(path)`.
- **Webhook layer fails to compile/provide** — supply a `WebhookRouter` layer; see `examples/webhook_bot.blood`.
- **Lint warning about string literal clones** — Blood string literals own their value; pass them without `.clone()`.
- **Group commands with `@botusername` do not match** — `ctx.bot_username` is empty until `bot.get_me()` caches the bot profile; call `bot.get_me()` before polling or handling updates when using mention-sensitive command filters.
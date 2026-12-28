# bloodgram

Telegram Bot API framework for the [Blood](https://github.com/anomalyco/blood) programming language, pinned to **Bot API 10.5** and built on **Blood 0.0.25**.

`bloodgram` is a standalone Blood workspace for building Telegram bots. Its API is inspired by [aiogram](https://github.com/aiogram/aiogram) 3.x and adapted to Blood: compile-time typing, explicit effects, no runtime introspection and no `std.Unsafe`.

## Status

`v1.1.0` latest release — stable core, **196 tests** at release; current `main` adds Redis FSM, SQLite TTL/migrations, dispatcher error handlers, payment/game helpers, property corpus tests and PR #3 audit fixes with **246 tests** passing on Blood `0.0.25` with a pinned Bot API `10.5` schema and reproducible generator.

The library API is stable. It depends on Blood's pre-alpha HTTP/TLS packages, whose cryptography is unaudited; review [SECURITY.md](SECURITY.md) before deploying to production.

## Features

### Generated Bot API 10.5 surface
- Pinned schema snapshot (`schema/`) plus a deterministic Blood generator (`tools/botapi_gen`).
- 38 enums, 395 structs, 37 unions, 194 method parameter structs, a method catalog and 193 typed `Bot` wrappers.
- `InputFile` attachment support (`attach://`) and typed `MessageOrBoolUnion` / `ChatIdUnion` / media helpers.

### Bot client and transport
- `bloodgram.bot.Bot` with `call`, `call_with_files`, `call_empty`, `call_raw`, cached `get_me`/`username`, `download_file` and `download_to_file`.
- `BotConfig` and `DefaultBotProperties` (`parse_mode`, `disable_notification`, `protect_content`).
- `bloodgram.transport` on `pkg/http`: JSON and multipart requests, timeouts, retry classification, exponential backoff and typed errors.
- Built-in helpers for sending text, HTML, MarkdownV2, photos/documents/video/audio/voice/animation/stickers by URL, media groups, locations, contacts, polls/quizzes, dice, video notes, chat actions, long split text, webhooks, chat/member management, callback answers, payments and games (payments and games are unreleased on `main`).

### Dispatcher, filters and actions
- Typed handlers for messages, callback/inline queries, chosen inline results, polls, poll answers, checkout, shipping, join requests, reactions, business connections, chat member updates and generic updates.
- Error handlers (`Dispatcher.on_error`) catch action failures (`BotError`), with FSM changes applied and `Skip`/`Handled`/`Stop` semantics (unreleased on `main`).
- Middleware chain, `Handled`/`Skip`/`Stop` results, declarative actions, automatic callback answering and `Dispatcher.merge` for composing routers.
- Rich filters: commands, command start, text, chat type, update kind, callback data, inline prefixes, state, scenes, chat member transitions, chat/user ids and combinators.

### FSM and scenes
- `FsmStorage` service with `MemoryStorage`, SQLite-backed `SqliteStorage` with TTL/migrations (`pkg/bsqlite`; TTL/migrations unreleased on `main`) and optional Redis-backed `RedisFsmStorage` (`RedisLink` / `RedisTcp`; unreleased on `main`).
- Isolation strategies: `UserInChat`, `Chat`, `ChatTopic`, `GlobalUser`, `Global`.
- Typed `FsmContext` helpers and scene/wizard helpers with navigation history.

### Polling, webhooks and deployment
- Long polling (`poll_once`, `run_polling`) with configurable timeout, limit and allowed updates.
- Webhook handling with secret-token validation (`handle_webhook`) and `WebhookApp` / `WebhookRouter` for `pkg/http`.
- Webhook setup/removal helpers on `Bot`.

### Utilities and formatting
- UTF-16 offsets, slicing and splitting with entity preservation; `truncate_text`, `split_text`.
- HTML and MarkdownV2 escaping, entity builders, parsers and unparsers (`parse_html`, `parse_markdown_v2`, `unparse_html`, `unparse_markdown_v2`).
- Inline/reply keyboard builders, media group helpers, callback-data codec, deep links and start payload validation.
- WebApp `initData` HMAC validation and Telegram Login Widget verification.

### Testing and examples
- Offline update builders and action inspection helpers in `bloodgram.test`.
- Runnable examples: `echo` (smoke), `echo_bot` (polling), `fsm_form` (scenes + SQLite-ready FSM), `webhook_bot` (`WebhookApp`).

### Tooling and CI
- CI pinned to Blood `0.0.25`, `blood check`, `blood test`, `blood lint`, smoke example build and run, cache pruning.

## Requirements

- Blood `0.0.25` (pinned in `workspace.blood`; set `BLOOD_TOOLCHAIN_AUTO=1` in non-interactive shells so Blood can download the pinned toolchain)
- Clang 16+ to build native binaries

## Install

Create a package and enter it:

```sh
blood new app
cd app
```

Replace its `package.blood` with:

```blood
Package {
    name: "app"
    version: "0.1.0"
    entry: "app.main"
    grants: [
        Grant { via: ["bloodgram", "bsqlite"], caps: [.Clock, .Fs, .Stdio] },
        Grant { via: ["bloodgram", "http"], caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] },
        Grant { via: ["bloodgram", "http", "schedule"], caps: [.Clock] },
        Grant { via: ["bloodgram", "http", "tls"], caps: [.Fs] },
        Grant { via: ["bloodgram", "http", "tls.io"], caps: [.Fs, .Net] },
    ]
}
```

Then add the library (the `--caps` flags grant `bloodgram` its clock, filesystem and networking needs):

```sh
blood pkg add github:BlindMaster24/bloodgram@v1.1.0 --caps .Clock --caps .Fs --caps .Net
```

The `@v1.1.0` tag is the latest release; features labeled unreleased on `main` in the docs and [CHANGELOG.md](CHANGELOG.md) require `main`.

The repository also carries a `blood-resource.json` manifest for the Awesome Blood catalog.

## Quick start

Inside the repository:

```sh
blood check
blood test
blood lint
blood build bloodgram.examples.echo.main -o echo
./echo
```

The smoke example prints:

```text
hello from bloodgram (Telegram Bot API 10.5)
```

A minimal polling bot:

```blood
namespace app

priv fn on_ping(_ctx: bloodgram.dispatcher.EventContext, msg: bloodgram.types.Message) -> bloodgram.dispatcher.HandlerOutput {
    bloodgram.dispatcher.HandlerOutput.text(bloodgram.types.ChatIdUnion.Integer(msg.chat.id), "pong")
}

pub fn main() needs { std.sys.Env, std.sys.Stdio } fails { std.sys.IoError, bloodgram.errors.BotError } {
    let token = std.sys.Env.var_non_empty("TELEGRAM_BOT_TOKEN") ?? ""
    provide { http.Client.Host, bloodgram.fsm.MemoryStorage } {
        let bot = bloodgram.bot.Bot.new(token)
        let d = bloodgram.dispatcher.Dispatcher.new()
        d.on_message(bloodgram.dispatcher.MessageFilter.Command { name: "ping" }, on_ping)
        let _ = bloodgram.polling.run_polling(d, bot, bloodgram.polling.PollingConfig {}, 0)?
    }
}
```

## Examples

```sh
export TELEGRAM_BOT_TOKEN="123456:your-token"
blood build bloodgram.examples.echo_bot.main -o echo_bot
./echo_bot
```

| Example | Demonstrates |
|---|---|
| `echo` | Smoke build that prints the targeted Bot API version |
| `echo_bot` | Long polling with a text handler |
| `fsm_form` | Scene-based form using FSM state and data |
| `webhook_bot` | `WebhookApp` + stateless `WebhookRouter` service serving `POST /webhook` |

## Repository layout

| Path | Package | Description |
|---|---|---|
| `src/` | `bloodgram` | Hand-written library sources: `bot/`, `dispatcher/`, `fsm/`, `util/`, `test/`, `types/` |
| `src/generated/` | `bloodgram` | Generated Bot API enums, types, unions, method structs, catalog and Bot wrappers |
| `schema/` | — | Pinned Bot API 10.5 snapshot and derived enums/unions/methods metadata |
| `tools/` | `bloodgram.tools` | Deterministic Bot API 10.5 code generator (`botapi_gen`) |
| `tests/` | `bloodgram` | Unit, integration and offline HTTP/dispatcher/FSM tests |
| `examples/` | `bloodgram.examples` | Runnable examples |
| `docs/` | — | Guides, design notes, roadmap, plan, testing notes and development log |

## Documentation

| Document | Contents |
|---|---|
| [docs/GETTING_STARTED.md](docs/GETTING_STARTED.md) | Installation, environment, first bot, polling vs webhook, troubleshooting |
| [docs/GUIDE.md](docs/GUIDE.md) | Complete public API walkthrough |
| [docs/COOKBOOK.md](docs/COOKBOOK.md) | Task-oriented recipes for common bot features |
| [docs/TESTING.md](docs/TESTING.md) | Offline testing with stubs, fake updates, temp SQLite and CI gates |
| [docs/DESIGN.md](docs/DESIGN.md) | Architecture, data model and design decisions |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Release scope, semantic versioning policy and post-1.0 backlog |
| [docs/PLAN.md](docs/PLAN.md) | Current development status and checklist |
| [docs/DEVLOG.md](docs/DEVLOG.md) | Chronological development log |
| [CHANGELOG.md](CHANGELOG.md) | Release notes in Keep a Changelog format |
| [SECURITY.md](SECURITY.md) | Security policy and caveats |

## Development

The workspace pins Blood `0.0.25` in `workspace.blood`. GitHub CI fetches locked packages, checks the lock, runs `blood check`, `blood test`, `blood lint`, builds the smoke example, runs it and keeps the Blood store cache pruned daily to the newest three entries at 09:00 UTC.

Regenerate the Bot API code after changing the schema:

```sh
blood build bloodgram.tools.botapi_gen.main -o .tools-gen.exe
./.tools-gen.exe
rm .tools-gen.exe
```

Regeneration is deterministic: running the generator on the pinned schema reproduces `src/generated/` byte-for-byte.

## Inspiration and design

API design is inspired by [aiogram](https://github.com/aiogram/aiogram) (Telegram Bot API framework for Python). The implementation is idiomatic Blood with compile-time typing and no runtime introspection; intentional deviations are recorded in [docs/DESIGN.md](docs/DESIGN.md).

## License

MIT — see [LICENSE](LICENSE).
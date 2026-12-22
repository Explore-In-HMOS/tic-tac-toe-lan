# Tic-Tac-Toe LAN

Two-player Tic-Tac-Toe between two watches on the same Wi-Fi. Each watch runs a minimal HTTP server on TCP port 4567 (Network Kit `TCPSocketServer`); one player types the other watch's address (for example `http://192.168.1.45:4567`) and taps "Pair Now". The host assigns X or O, and after every move the full game state is POSTed to the peer as JSON (`/pair`, `/sync`) with Remote Communication Kit. No internet server is involved. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

|  |  |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page; plain TypeScript in `lib/` |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`); hvigor model 5.1.0 |
| Kits | Network Kit (`socket.constructTCPSocketServerInstance`), Remote Communication Kit (`rcp.createSession`), ArkTS (`buffer`) |
| Permissions | `ohos.permission.INTERNET` |
| Tested on | Huawei Watch 5 (two devices) |

## Layout

| Path | Role |
|---|---|
| entry/src/main/ets/pages/Index.ets | Pair screen, 3x3 board, server request handler, `pair()` and `sync()` clients, result sheet |
| entry/src/main/ets/lib/http_server.ts | TCP server on `0.0.0.0`, naive HTTP request parsing, one response per connection |
| entry/src/main/ets/lib/game_state.ts | `GameState`: board, current pen, win check, JSON (de)serialize |

## Before it runs

- In `pair()` (`Index.ets`) `const me = ''` is the body sent to `/pair`: the host stores it as the address it syncs back to. Set it to this watch's own URL (for example `http://<own-ip>:4567`), or moves never reach the pairing watch.
- Both watches need Wi-Fi on the same subnet, and the address typed on the pair screen must include `http://` and the port.

## Protocol

- `POST /pair` with the caller's URL as body: the host resets the game, picks its pen at random and returns `{"game": <state>, "me": "X"|"O"}`.
- `POST /sync` with the serialized `GameState`: the receiver replaces its state. Only the player whose pen matches `game.pen` can move.
- `startHttpServer` runs in `onPageShow`, so it listens again each time the page is shown.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Install on two watches on the same Wi-Fi. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.

# Bouncing Ball Game - HarmonyOS Wearable

3D bouncing ball game made with Cocos Creator 3.8.7 and exported to HarmonyOS. The ball bounces from board to board while the player drags on the screen to move it sideways; landing on a board center scores 2, an edge 1, a diamond 1. Boards come in five types (normal, spring, drop, giant, sprint), are pooled and recycled, and the camera follows the ball. A start page, a result page with an animated score, a revive countdown, particles, a trail and sound effects complete it. The game logic is based on Cocos' "弹弹乐" 3D tutorial (Chinese `README.md` in the Cocos project). Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | The exported project declares `deviceTypes: ["default"]` (phone) with `auto_rotation_landscape`; the README targets smart wearable (HarmonyOS watch), tested on Huawei Watch 5 |
| Engine | Cocos Creator 3.8.7 (`package.json` `creator.version`, `native/engine/common/cocos-version.json`), 3D project `ball-client` |
| Language | TypeScript game scripts; ArkTS host and C++ (`libcocos.so`) from the Cocos HarmonyOS template |
| SDK | `compatibleSdkVersion` 5.0.3(15), no `targetSdkVersion` (`harmonyos-next/build-profile.json5`); hvigor `modelVersion` 5.0.0 |
| Bundle name | `com.hmosdemos.wearable.cocos_game` |
| Permissions | `ohos.permission.INTERNET`, `VIBRATE`, `GET_NETWORK_INFO`, `ACCELEROMETER`, `GYROSCOPE` (Cocos template defaults; the game scripts use none of them) |
| Native | `harmonyos-next/CMakeLists.txt` builds `libcocos` for `arm64-v8a` from the Cocos engine sources (`COMMON_DIR`) |

## Layout

| Path | Role |
|---|---|
| `cocos-harmonyosnext-game/` | Cocos Creator project; open this folder in Cocos Creator |
| `cocos-harmonyosnext-game/assets/scene/main.scene` | The only scene |
| `cocos-harmonyosnext-game/assets/script/game/` | `game.ts` (controller, events), `ball.ts` (jump physics, touch input), `board.ts`, `board-manager.ts` (spawn and pooling), `camera-ctrl.ts`, `ui-manager.ts`, `page-start.ts`, `page-result.ts`, `revive.ts`, `audio-manager.ts` |
| `cocos-harmonyosnext-game/assets/script/data/constants.ts` | Board, jump, camera and scoring constants, `GAME_EVENT` names |
| `cocos-harmonyosnext-game/assets/res/` | Models, materials, animations, textures, audio |
| `cocos-harmonyosnext-game/native/engine/common/` | Native template (`Classes/Game.cpp`, CMake config) |
| `harmonyos-next/` | Exported DevEco project (Cocos build output plus template): `entry/src/main/ets` host with worker, `resources/rawfile/Resources/` built game JS and assets |

## Before it runs

- `harmonyos-next/entry/build-profile.json5` passes absolute Windows paths in `externalNativeOptions.arguments` (`-DRES_DIR=D:/...`, `-DCOMMON_DIR=D:/...`). Rebuild from Cocos Creator or point them at your own `cocos-harmonyosnext-game/build/harmonyos-next` and `native/engine/common` before a native build.
- The engine native sources come from your Cocos Creator 3.8.7 installation; they are not in the repo.
- For a watch build, `deviceTypes` must include `wearable` and the orientation should not force landscape.

## Build and run

1. Game changes: open `cocos-harmonyosnext-game/` in Cocos Creator 3.8.7, then Project > Build with the HarmonyOS platform; the build output replaces `harmonyos-next/entry/src/main/resources/rawfile/Resources/`.
2. Open `harmonyos-next/` in DevEco Studio 5.1 or later (README: 5.1.0.842, SDK 5.1.0(18)), set up automatic signing (`signingConfigs` is empty), then Build > Build Hap(s) or `hvigorw assembleHap --mode module -p product=default`.
3. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Do not rename `harmonyos-next/` or the Cocos platform id `harmonyos-next`; the Cocos build depends on it. Everywhere else write "HarmonyOS", never "HarmonyOS NEXT".
- Edit TypeScript under `assets/script/`, not the built `bundle.js` in `rawfile`.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.

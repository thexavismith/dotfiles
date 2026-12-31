---
name: onair
description: Drive the OnAir recording app on this Mac from the shell with the `onair` command: build and edit scenes and layers, switch the live scene, start and stop recording, run the countdown, render a scene to a PNG, and choose camera, microphone, input route and output folder. Use when the user asks to record, set up or change a scene or layer, go live on a scene, start the countdown, check what OnAir is doing, or names OnAir.
---

# OnAir

`onair` runs commands in the OnAir app (the app binary is the CLI). It can do everything the window can. Changes show in the window at once. If the app is closed, the command opens it in the background.

## Rules

- Always add `--json` and read the JSON. Exit 0 is ok; otherwise read `error.code` and `error.message`, and do what the message says.
- Put `--json` and `--no-launch` after the command, never before it.
- The live scene is what gets recorded. `scenes add`, `scenes duplicate`, and all `layers` commands leave the live scene alone unless you pass `--select` or `scenes select`. Edit other scenes with `--scene <n>`.
- `record start`, `record stop`, and `scenes select` change what is being captured. Only run them when the user asked.
- Destructive commands (`scenes delete`, `layers delete`, `project import`) only report what they would do. Show the user that report and ask before you run it again with `--yes`.
- After changing a layout, look at it: `onair preview snapshot --scene <n> --file /tmp/x.png`, then read the PNG.
- To try things without the real project, put `APP_STORE=/tmp/onair-test.store` in front of the command. It starts its own test copy of the app.

## Scenes and layers

Scenes are numbered from 1; layers are numbered from 1, bottom first. Name a scene or layer by number, by name (or part of it), or by id.
Layer position and size are fractions of the canvas (0 to 1): `--x 0.03 --y 0.08 --width 0.26 --height 0.65`.
Layer kinds: camera, window, image, text, clock, countdown, shape. `onair layers update --help` lists every setting; a setting that does not fit the layer's kind is refused with a message.
Colors are hex: `#F7C74D`, or `#F7C74D80` with opacity.
To capture a window: `onair sources list --search Safari`, then `onair layers update <layer> --source <id>`. This needs Screen Recording permission for OnAir.

## Main commands

| Command | Does |
| --- | --- |
| `onair status --json` | Recording or not, live scene, last recording folder, output folder |
| `onair scenes list|show|select|add|update|duplicate|move|delete` | Build and switch scenes |
| `onair layers list|show|add|update|duplicate|move|delete` | Build and edit a scene's layers |
| `onair sources list` | Windows and displays a window layer can capture |
| `onair record start|stop|reveal` | Program recording (4K 24p HEVC) |
| `onair countdown start|reset [--layer L]` | Countdown on the live scene |
| `onair devices list|set` | Camera, microphone, input route |
| `onair settings show|set` | Output folder, camera and audio files, which inputs get their own file |
| `onair preview snapshot` | Render any scene to a PNG |
| `onair project export|import` | Save or replace the whole show as JSON |
| `onair fonts list` | Font families for text layers |

Everything else: `onair help`, and `onair help <command>` for its options.

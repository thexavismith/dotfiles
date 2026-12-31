---
name: onair
description: Drive the OnAir recording app on this Mac from the shell with the `onair` command: switch the live scene, start and stop recording, run the countdown, and choose camera, microphone and input route. Use when the user asks to record, go live on a scene, start the countdown, check what OnAir is doing, or names OnAir.
---

# OnAir

`onair` runs commands in the OnAir app (the app binary is the CLI). Changes show in its window at once. If the app is closed, the command opens it in the background.

## Rules

- Always add `--json` and read the JSON. Exit 0 is ok; otherwise read `error.code` and `error.message`, and do what the message says.
- Scenes: use the number from `onair scenes list`, or part of the name.
- `record start` and `record stop` change what is being captured. Only run them when the user asked.
- `record start` fails with a message when the camera, microphone, or output folder is not ready. Show the user that message.
- `devices set` is refused while recording.
- To try things without the real project, put `APP_STORE=/tmp/onair-test.store` in front of the command. It starts its own test copy of the app.
- Put `--json` and `--no-launch` after the command, never before it.

## Main commands

| Command | Does |
| --- | --- |
| `onair status --json` | Recording or not, live scene, last recording folder, output folder |
| `onair scenes list --json` | Scenes in order, live one marked |
| `onair scenes select <scene> --json` | Make a scene live |
| `onair record start --json` / `onair record stop --json` | Start or stop the program recording |
| `onair countdown start --json` / `onair countdown reset --json` | Countdown on the live scene |
| `onair devices list --json` | Cameras, microphones, input routes |

Everything else: `onair help`, and `onair help <command>` for its options.

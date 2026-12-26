# IceCaster Support

<img src="3d-print/images/photo-gantry.jpg" alt="A phone in a 3D-printed stand above a table hockey table, tracking the puck" width="480">

Support hub for **IceCaster**, an app for iOS and Android that uses a phone mounted above a table
hockey table to track the puck and players in real time with on-device
computer vision, and to call out live commentary as you play.

## What it does

- **Puck & player tracking** — uses the camera to follow
  the puck and infer which rod each player is on, entirely on-device.
- **Automatic goal detection** — no manual scorekeeping needed during play.
- **Spoken commentary** — pre-written phrases out of the box, or optional
  AI-generated commentary: Claude or OpenAI with your own API key, or a server
  of your own (Ollama, Open WebUI).
- **Shots, scorers & stats** — each shot's speed, who scored and who passed, and
  statistics for every player.
- **Referee view** — another phone on the same network follows the match in its
  browser, and can add or take back goals.
- **Match & tournament history** — scores, goal timeline, and optional video
  or schematic position replay for every match, stored on your device.

## A stand for your phone

The phone has to stay still above the middle of the rink. **[Print a stand](3d-print/README.md)**: a
gantry that clamps onto the table's side rails and holds the phone 70 cm above the ice, with
broom handles as legs. The STL files, ready-made plates and assembly instructions are included, free for
non-commercial use ([CC BY-NC 4.0](3d-print/LICENSE)). No printer? You can also
[build one from wood](3d-print/README.md#no-3d-printer).

## Privacy Policy

📄 **[Read the Privacy Policy](https://jupe.github.io/IceCaster-support/)**

Short version: IceCaster has no account system and no server. Your teams,
match history, video and position data are kept on your device. If you set up AI
commentary and allow it, the app sends the AI provider you chose, or your own AI
server, a short match summary with the team and player names for each line of
commentary. If you turn on the referee view, a phone you let in gets the score
and the goals over your local network.

## Support & feedback

Found a bug, have a feature request, or a question about the app? Please
[open an issue](https://github.com/jupe/IceCaster-support/issues) on this
repository — it's the fastest way to reach us and lets other users see
what's already been reported.

For privacy-specific questions, you can also email
[icecaster.app@gmail.com](mailto:icecaster.app@gmail.com).

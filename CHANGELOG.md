# Changelog

Notable changes to Ports. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.1] - 2026-12-03

### Added

- Which session started each server: the coding agent (Claude Code, Codex, Aider, Cursor, Gemini CLI, opencode, Amp, Goose) or terminal, its terminal tab, and whether that session has since closed.
- A warning before you stop a server that a live agent session or a process manager such as pm2, nodemon or a shell loop will probably start again.
- After a stop, Ports watches for 15 seconds instead of half a second, and says what restarted the server if it comes back.
- Keep Stopped: a server that keeps coming back is stopped again whenever it returns, for an hour. In the terminal: `ports stop PORT --keep`, and `ports release` to undo it.

### Fixed

- Coding agents themselves are no longer listed as idle dev servers. Claude Code, Codex and opencode each listen on a port of their own, so every open session showed up as a server that Stop Idle couldn't stop.

## [0.1.0] - 2026-11-08

First public release. Its files were replaced on 2026-11-08 with this build, which adds automatic updates; copies downloaded before then don't update themselves, so download it again.

### Added

- Automatic updates. Ports checks GitHub once a day and asks before installing a new version. Turn it off, or check now, from the gear.
- Menu bar item with a port icon and the memory figure, about 12 MB in the background.
- Panel with a memory budget, one tile per server, a legend and light and dark modes.
- A short welcome the first time Ports runs. The panel opens by itself under the menu bar icon, with your own numbers.
- Real memory figures from `phys_footprint`, the number Activity Monitor shows.
- Dev servers only by default, with the project, who started it and whether it's open to the network.
- Stopping a whole server by process group, with a confirmation.
- Stop Idle for every server up three hours or more with nothing connected.
- Undo for five seconds after a stop.
- Memory budget that starts at a quarter of the Mac's memory.
- Open at Login, turned on the first time Ports runs from Applications.
- `ports` terminal command, inside the app.
- A disk image you install from by plugging Ports into a port.
- Universal build for Apple silicon and Intel.

[Unreleased]: https://github.com/Open-Dev-Society/ports/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/Open-Dev-Society/ports/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/Open-Dev-Society/ports/releases/tag/v0.1.0

# Replay Studio

Match history, fight detection and AI coaching for competitive games, from the logs the game already writes.

First game: *Warhammer 40,000: Dawn of War IV*. No mod, no injection: it reads the telemetry the game writes to `Player.log`, so it stays safe in ranked.

> Beta (0.x). This repository only hosts the releases. The source code is private for now.

## What it does

- Lists every multiplayer match: map, mode, players and factions, result, duration.
- Finds the fights worth reviewing, your tier timings and the moments you banked resources too long.
- Records each PvP match through the NVIDIA overlay, and keeps only what matters after the game.
- Lets an AI coach (Claude, Hermes, any MCP client) read a match, pull the notes for that matchup, and leave a review that plays over the video.

The Studio runs no AI itself and needs no API key. The coach is whichever agent you connect.

## Download

Get the archive for your system from [Releases](../../releases/latest): Windows, Linux or macOS. Unzip it anywhere.

## Two ways to run it

**All in one** (simplest). On the gaming PC:

```
replay-studio run
```

It watches the game, records, stores the matches and serves the Studio at <http://127.0.0.1:17420>.

**Split.** The gaming PC runs only the agent, and a home server keeps the matches:

```
replay-studio agent --server http://my-server:17420 --token <token>
```

The server runs in Docker:

```sh
export REPLAY_STUDIO_TOKEN=$(openssl rand -hex 32)
docker run -d --name replay-studio -p 17420:17420 -e REPLAY_STUDIO_TOKEN \
  -v replay-studio:/data ghcr.io/lordd9/replay-studio:latest
```

Recordings wait until the game is closed before they upload, and survive a reboot.

## Recommended NVIDIA App settings

In NVIDIA App, Settings:

- **MCP server access**: on. Replay Studio uses it to start and stop recording.
- **Recording**: codec AV1, 1080p, 30 fps, about 12 Mbit/s.

AV1 needs an RTX 40 card or newer (RTX 4060, 4080 Laptop...). Older cards record in H.264 or HEVC and the Studio re-encodes the video afterwards.

## Updates

The app updates itself from this repository. It checks at start-up and every 6 hours, never during a match or an upload, and only installs a release whose signature matches. Turn it off with `--no-auto-update`.

## Changes

See [CHANGELOG.md](CHANGELOG.md).

## Credits

Built on DoW4 Replay Studio v2.0 by saussette, whose parser, fight detection and coaching notes this project ports.

Source code: https://github.com/LordD9/replay-studio

## License

[PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0): free for any noncommercial use. Commercial use needs a written agreement with the authors.

Required Notice: Copyright 2026 Taurine (LordD9) and saussette

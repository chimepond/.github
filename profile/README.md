# ChimePond

ChimePond is a home for instrumental music made with JotTune Synth. One readable TL file contains a song’s sounds and performance. People and AI agents can edit the same file and render it locally.

The JotTune project site introduces two uses for the same synth. ChimePond plays music, and ToneSeal sends messages between devices using sound. [Explore JotTune](https://jottune.app/) · [Try the ToneSeal beta](https://toneseal.me/)

## Compose with an AI agent

On macOS or Linux, install the local JotTune MCP server from npm.

```sh
npm install -g @chimepond/jottune-mcp
```

The setup guide walks through building the synth and connecting it to your MCP client.
[MCP setup guide](https://github.com/chimepond/jottune-mcp#install-from-npm) · [Package on npm](https://www.npmjs.com/package/@chimepond/jottune-mcp)

## Hear JotTune Render on live radio

JotTune Render turns existing mono and stereo recordings or live feeds into
Keys stereo or binaural headphone mixes. Keys places frequency bands
across the listening arc. A radio station can add a processed stereo feed
alongside its original feed and use the local DJ API to change profiles,
blend effects, and play an authored synth cue while the programme continues.

On macOS or Linux with Rust, FFmpeg including `ffplay`, `curl`, and `jq`,
try Keys 30 on LLM Radio.

```sh
git clone https://github.com/nmicic/jottune-render.git
cd jottune-render
./scripts/llmradio-demo.sh --preset keys30
```

Press Space or Enter to switch the preset off and on while you listen.
[Live DJ demo](https://github.com/nmicic/jottune-render#live-dj-demo) · [Visual guide](https://github.com/nmicic/jottune-render/blob/main/VISUAL_GUIDE.md)

## Repositories

JotTune Synth and JotTune Render have moved to [Nenad Micic’s GitHub account](https://github.com/nmicic). ChimePond continues to host JotTune MCP and the tunes catalog.

| Repository | What you’ll find |
| --- | --- |
| [jottune-synth](https://github.com/nmicic/jottune-synth) | The integer synthesis engine, command-line renderer, browser player and macOS player source. Start here to build the instrument or play a TL file. |
| [jottune-render](https://github.com/nmicic/jottune-render) | Rust audio renderer for spatial stereo, binaural, Ambisonics, and 7.1.4 PCM. It also plays and streams authored TL songs. |
| [jottune-mcp](https://github.com/chimepond/jottune-mcp) | Local MCP tools that let an AI agent compose, render, inspect and revise a song. |
| [tunes](https://github.com/chimepond/tunes) | Complete TL songs and their catalog metadata. Download a record to play or study it. |

[Listen in the browser](https://chimepond.com/) · [Explore the ChimePond organization](https://github.com/chimepond)

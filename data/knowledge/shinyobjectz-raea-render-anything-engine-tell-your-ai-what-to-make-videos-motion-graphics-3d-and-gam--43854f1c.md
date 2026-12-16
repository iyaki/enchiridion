---
title: "shinyobjectz/raea: Render Anything Engine: tell your AI what to make. Videos, motion graphics, 3D and games as React and TypeScript, rendered on your own GPU. Rust + Bevy, macOS, Linux and Windows."
notion_id: 43854f1c-7d23-8112-89a3-e0fa41c352b4
notion_url: https://app.notion.com/p/shinyobjectz-raea-Render-Anything-Engine-tell-your-AI-what-to-make-Videos-motion-graphics-3D-an-43854f1c7d23811289a3e0fa41c352b4
last_edited: 2026-12-16T00:57:00.000Z
source_url: https://github.com/shinyobjectz/raea
tags: ["Tool", "Article", "GitHub", "English", "Programming", "React", "TypeScript", "Web Development", "3D", "AI", "Rust"]
---
![image](https://github.com/shinyobjectz/raea/raw/main/docs/logo/cat-black.svg)

**Render Anything Engine** _(for Anyone)_

Tell your AI what to make. Videos, motion graphics, 3D and games, written as React and TypeScript

(the code your AI already writes) and rendered on your own GPU.

[raea.io](https://raea.io/) ·
  [Made in raea](https://raea.io/made/) ·
  [Why raea](https://raea.io/why/) ·
  [Docs](https://raea.io/learn/) ·
  [Releases](https://github.com/shinyobjectz/raea/releases)

![image](https://camo.githubusercontent.com/c20b4128d4280ff97f0c12868f0de61e90bfe2cc112434fd811421bfbe258b0b/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f6c6963656e63652d46534c2d2d312e312d2d414c76322d626c61636b)

![image](https://camo.githubusercontent.com/ffc96799b1c8e33de16f64b1181faae93954b967c7da5ecad95fffafceaebd4c/68747470733a2f2f696d672e736869656c64732e696f2f6769746875622f762f72656c656173652f7368696e796f626a6563747a2f726165613f6c6162656c3d72656c6561736526636f6c6f723d626c61636b)

![image](https://camo.githubusercontent.com/87eeba33121c152b6138aec2619755fb11460b55fd1c92ce474dc6c5004290f7/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f6d61634f532d4170706c6525323053696c69636f6e2d626c61636b)

![image](https://camo.githubusercontent.com/d7f906de026370185ed344dc346dbabc50b383443ea6ed1712019cdd8fb01d22/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4c696e75782d7838365f5f36342d626c61636b)

![image](https://camo.githubusercontent.com/bec9464f5b5a74669b9f7c0df7bde62b17b06a21749a966bc90274752af642e5/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f57696e646f77732d7838365f5f36342d626c61636b)

---

> raea releases experimentally and often, so the newest release is always on
[Releases](https://github.com/shinyobjectz/raea/releases). The app is unstable for now, especially on Linux and
Windows: expect rough edges, and tell us what you hit in an [issue](https://github.com/shinyobjectz/raea/issues), or
from your agent with `raea bug`.

## The app

The raea app is where you make video, 3D and games with your AI. You ask in a chat; your own AI (Claude, ChatGPT, Kimi
or a local model) writes the raea code and renders it; what it makes lands in the project's feed, where you watch it,
scrub it, mark it up and send it back with notes. Download it from [raea.io](https://raea.io/) for the Mac, Windows or
Linux. It tells you when a new version is out; on the Mac it updates itself.

![image](https://github.com/shinyobjectz/raea/raw/main/docs/readme/goose-learns-raea.jpg)

New to the app? [**Watch the tutorial**](https://media.raea.io/#goose-learns-raea) (5:50).

What the app does now:

- **The chat comes first** (0.1.5): your projects in a rail, the conversation in the middle, and `/goal` to keep an
agent going until a condition you set holds.
- **A timeline you edit by hand** (0.1.4): trim, split and move clips, speed curves, freeze frames and keys, the way
CapCut works, under every film, sound and scene.
- **Scenes you walk around in** (0.1.3): your agent posts a 3D scene and you walk through it, pin comments in it and
move its parts by hand; every change is written into the scene's own code.
- **Index** (0.1.5): your folders, drives and Apple Photos made searchable by what's in them, on your Mac. On an M5 Pro,
10,000 pictures were searchable in under a minute.
- **Review** (0.1.6): each project has a Review tab, every comment you leave reaches the agent, and export is one
window.
- **Lighter** (0.1.6): the window gives back memory it's finished with and rests when nothing changes, 34% less CPU
at rest.

The app and the engine are free. Pro adds cloud storage, search across your computers and publishing; Team puts up to
five people on one plan ([pricing](https://raea.io/pricing/)). Each release's notes are on the
[releases page](https://github.com/shinyobjectz/raea/releases).

## Install

```plain text
curl -fsSL https://raea.io/install | sh
```

The installer puts the `raea` command under `~/.raea`, links it into `~/.local/bin`, and adds raea's agent skills to
`~/.claude/skills`, so Claude Code (or any agent that reads that folder) knows how to write, render and check raea
work. Run it again to update. The engine is free and needs no account. Tarballs and checksums are on the
[releases page](https://github.com/shinyobjectz/raea/releases).

Linux release builds also package an x86_64 AppImage of the engine command and
attach it and its SHA256 checksum beside the release archives.
Make it executable with `chmod +x raea-*.AppImage`, then run
`./raea-VERSION-linux-x86_64.AppImage --help` or pass the usual `raea` arguments.
See [the AppImage release recipe](https://github.com/shinyobjectz/raea/blob/main/tools/release/README.md#linux-appimage) for build
instructions, runtime requirements and running without FUSE.

On Windows 10 or 11, in PowerShell:

```plain text
irm https://raea.io/install.ps1 | iex
```

It does the same under `~\.raea` and adds raea to your PATH. raea needs a DirectX 12 or Vulkan GPU driver; what
else it needs (the Visual C++ runtime, FFmpeg and uv) is in its `bin\` folder.

## Hello

A composition is a React component that draws a frame for a given moment:

```plain text
import { AbsoluteFill, Composition, interpolate, registerRoot, useCurrentFrame } from "raea";
function Hello() {
  const f = useCurrentFrame();
  return <AbsoluteFill style={{ background: "#000", color: "#fff", fontSize: 120, opacity: interpolate(f, [0, 20], [0, 1]) }}>Hello</AbsoluteFill>;
}
registerRoot(() => <Composition id="hello" component={Hello} width={1920} height={1080} fps={30} durationInFrames={90} />);
```

```plain text
raea render hello.tsx -o hello.mp4
```

On an Apple Silicon Mac those 90 frames render in about a second. The same file can play live as a game
(`raea play`), render one frame for an agent to look at (`-o frame.png --frame 45`), or be checked against a quality
floor (`raea check hello.mp4`). `raea init` starts a project, and `raea --help` lists every verb.

## What it does

- **Video and motion graphics.** Layout, text, Tailwind, SVG and animation, composited on the GPU and encoded in
hardware where the machine has it. Footage is cut by what's said in it (`raea cut`), and `raea check` catches clipped
text, low contrast, unsafe areas, freezes and loudness problems before anyone watches.
- **Games.** Input, physics, sound and 3D, played live with `raea play`, and exported as a program of their own
(`raea export-game`).
- **3D.** Scenes in TypeScript drawn by [Bevy](https://bevyengine.org/) 0.20: cameras, lights, materials, glTF models,
Gaussian splats, and Bevy plugins compiled into the engine. three.js work runs as it's written: a React Three Fiber
scene inside `<R3F>`, or a three.js page's script inside `<Three program>`.
- **Sound.** One mixer for live play and offline render, instruments and effects, and local models for foley and
instrument notes (`raea make sao`, `raea make tokensynth`).
- **Built for agents.** Everything it draws stays queryable as data, so an agent can render a frame, look at it, and
fix what's wrong without a person in the loop.

## Made in raea

Films, music videos, a tutorial and a game made with raea are on [media.raea.io](https://media.raea.io/). Six of them
come with their source in [raea-films](https://github.com/shinyobjectz/raea-films): each project's code under
Apache-2.0, to read, render and take apart, and its models, textures and sound for anyone with a free raea account.

## Use it from your agent

- **Agent skills.** They live in [`skills/`](https://github.com/shinyobjectz/raea/blob/main/skills): `raea` teaches an agent to write, render and check raea
compositions, 3D and games included. The installer adds it to `~/.claude/skills`, and
`raea skills install --agent NAME` to other agents.
- **Claude plugin.** The raea skill and its hooks: media an agent opens goes to the raea app, and `raea check` holds
the brief's goals as a turn ends. Nothing is checked after a save, since a render checks its own output. In Claude
Code: `/plugin install raea --marketplace shinyobjectz/raea`. It's this repository's `skills/` folder.
- **Craft guides.** `raea guide` prints the floor every edit is held to and the guides for pitches, explainers, stories,
games, motion, music and layout. `raea context PROJECT` says what to read before working on a project.
- **Bug reports.** When an agent finds a bug in raea itself, `raea bug TITLE --text TEXT` sends it to raea's server
with raea's version and the OS, no account needed. It sends words only: paths, emails and keys are taken out before
it goes, and `--dry-run` prints what would go.

## Build from source

Requirements: [Rust](https://rustup.rs/) (rustup reads the pinned version from rust-toolchain.toml), [bun](https://bun.sh/)
and CMake. On macOS, Xcode's command-line tools; on Linux, the ALSA, fontconfig, udev, xkbcommon (with its X11
part, which the app targets' windows also load at run time) and Vulkan libraries and NASM (Ubuntu: `cmake ninja-build nasm libasound2-dev libfontconfig1-dev libudev-dev libvulkan-dev libxkbcommon-dev libxkbcommon-x11-dev`), as public CI
installs them.

```plain text
git clone https://github.com/shinyobjectz/raea && cd raea
cargo build --release -p raea --no-default-features
for d in sdk/raea sdk/react/js sdk/react/tw; do (cd $d && bun install); done
target/release/raea render sdk/react/bench/games/pong/edit.tsx -o pong.mp4
```

`--no-default-features` builds the public engine, as the releases are. raea sends nothing on its own: no telemetry, crash reports or update checks. What reaches the network is what you ask for (a remote URL in a
composition, a model downloaded on first use, a `raea gen` step on a provider you hold a key for), and `RAEA_OFFLINE=1`
refuses all of it. [docs/settings.md](https://github.com/shinyobjectz/raea/blob/main/docs/settings.md) lists the settings raea reads.

## What's in here

The workspace is layered, from pure building blocks up to the command.

| Folder | What |
| --- | --- |
| [`engine/core/`](https://github.com/shinyobjectz/raea/blob/main/core) | Pure building blocks: the kernel language (K, interpreted on the CPU and compiled to WGSL), easing and animation, shapes, fonts, the scene and wire formats |
| [`engine/gpu/`](https://github.com/shinyobjectz/raea/blob/main/gpu) | The one shared GPU device and its telemetry |
| [`engine/io/`](https://github.com/shinyobjectz/raea/blob/main/io) | Decode and encode (VideoToolbox, software codecs, AV1, a muxer), files, network, npm packages, traces |
| [`engine/systems/`](https://github.com/shinyobjectz/raea/blob/main/systems) | Engine systems: layout, canvas, compositing, filters, mixing, speech, ML on ONNX Runtime, footage reading, lighting, contact checks for 3D parts, splats |
| [`engine/runtime/`](https://github.com/shinyobjectz/raea/blob/main/runtime) | Running a composition: the JavaScript engine seam (V8), React and HTML on Bevy, baking, encode, live play |
| [`engine/`](https://github.com/shinyobjectz/raea/blob/main/engine) | The renderer (`engine/runtime/render`), the in-process TypeScript bundler, the Bevy plugin catalog, and the `raea` command itself (`apps/cli`) |
| [`apps/`](https://github.com/shinyobjectz/raea/blob/main/apps) | The crates behind the CLI's verbs: check, play, games, media |
| [`sdk/`](https://github.com/shinyobjectz/raea/blob/main/sdk) | `raea`, the TypeScript SDK (`sdk/raea`), its 3D, physics, audio, video and UI packages, the craft guides, and the agent skills |
| [`vendor/`](https://github.com/shinyobjectz/raea/blob/main/vendor) | Patched upstream crates, under their own licences ([`vendor/vendor.toml`](https://github.com/shinyobjectz/raea/blob/main/vendor/vendor.toml) says why each is patched) |
| [`tools/`](https://github.com/shinyobjectz/raea/blob/main/tools) | Build and release helpers |

Behaviour specs written in Gherkin (`.feature`) sit beside the code they describe.

## Licence

raea is under the [Functional Source License 1.1, ALv2 Future License](https://github.com/shinyobjectz/raea/blob/main/LICENSE) (FSL-1.1-ALv2), copyright Shane
Murphy. Use it, change it, build on it and pass it on for anything except a product that competes with raea. Each
version becomes Apache-2.0 two years after its release. Third-party parts keep their own licences; see
[NOTICE](https://github.com/shinyobjectz/raea/blob/main/NOTICE).

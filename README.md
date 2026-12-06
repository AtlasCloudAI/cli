# Atlas Cloud CLI — AI Media Generation for Your Terminal

Create images, videos, speech, and 3D assets, or call an LLM from your terminal,
scripts, and AI coding agent.

<p>
  <a href="https://github.com/AtlasCloudAI/cli/releases"><img src="https://img.shields.io/github/v/release/AtlasCloudAI/cli?style=flat&colorA=18181B&colorB=28CF8D" alt="release" /></a>
  <a href="https://www.npmjs.com/package/atlascloud-cli"><img src="https://img.shields.io/npm/dm/atlascloud-cli.svg?style=flat&colorA=18181B&colorB=28CF8D" alt="npm downloads" /></a>
  <a href="https://github.com/AtlasCloudAI/cli/blob/main/LICENSE"><img src="https://img.shields.io/github/license/AtlasCloudAI/cli?style=flat&colorA=18181B&colorB=28CF8D" alt="license" /></a>
  <a href="https://github.com/AtlasCloudAI/cli/stargazers"><img src="https://img.shields.io/github/stars/AtlasCloudAI/cli?style=flat&colorA=18181B&colorB=28CF8D" alt="stars" /></a>
  <a href="https://github.com/AtlasCloudAI/cli/pulls"><img src="https://img.shields.io/badge/PRs-welcome-28CF8D.svg?style=flat&colorA=18181B" alt="PRs welcome" /></a>
</p>

[Install](#install) · [Quick start](#quick-start) · [Agent guide](https://github.com/AtlasCloudAI/cli/blob/main/docs/AGENT_QUICKSTART_EN.md) · [中文指南](https://github.com/AtlasCloudAI/cli/blob/main/docs/AGENT_QUICKSTART.md) · [Releases](https://github.com/AtlasCloudAI/cli/releases)

![A real Atlas CLI run: estimate cost, resume a product image task, and save the file](https://raw.githubusercontent.com/AtlasCloudAI/cli/main/demo.gif)

Recorded with v0.1.36 at 2× playback speed, resuming the original accepted task. [View the generated image](https://github.com/AtlasCloudAI/cli/blob/main/demo/product.png).
The displayed estimate is from that run; check current pricing before generating.

## Install

Choose one method. macOS / Linux:

```sh
curl -fsSL https://raw.githubusercontent.com/AtlasCloudAI/cli/main/install.sh | sh
```

Windows PowerShell:

```powershell
irm https://raw.githubusercontent.com/AtlasCloudAI/cli/main/install.ps1 | iex
```

Or use Homebrew or npm:

```sh
brew install AtlasCloudAI/tap/atlascloud
# Or:
npm install -g atlascloud-cli
```

The Homebrew formula is named `atlascloud`; all methods install `atlas`.
Verify with `atlas version`. The shell installer uses `~/.local/bin`; add it to
PATH if needed. Windows installs to `%LOCALAPPDATA%\AtlasCloud\bin`; reopen your
terminal afterward. Installers download a prebuilt release and verify its checksum.
[Custom paths, versions, and manual installation](https://github.com/AtlasCloudAI/cli/blob/main/docs/api-caller-workflows.md#installation-options).

## Quick start

### Sign in once

```sh
atlas auth login
```

Choose device login to authorize your AtlasCloud account, or paste an
[API key](https://www.atlascloud.ai/console/api-keys). For an existing session,
`atlas auth ensure --non-interactive` checks and refreshes credentials without
starting a login flow. Chat and generation are billable; model discovery and
cost estimation do not submit a generation.

### Generate images and videos with Claude Code or Codex

Choose the command for your agent:

```sh
atlas skills install --agent claude
# Or:
atlas skills install --agent codex
```

Start a new agent session, attach a reference image, and ask:

> Use Atlas to create a product photo from this reference. Keep the packaging
> and logo intact. Show me the model and cost estimate before generating, then
> save the result in this project.

The skill reads its detailed instructions from your installed CLI and updates
with it. See the [English agent guide](https://github.com/AtlasCloudAI/cli/blob/main/docs/AGENT_QUICKSTART_EN.md)
or [中文指南](https://github.com/AtlasCloudAI/cli/blob/main/docs/AGENT_QUICKSTART.md) for setup requests and more tasks.

### Generate an AI image from your terminal

```sh
atlas models get google/nano-banana-2/text-to-image --json
atlas generate cost image google/nano-banana-2/text-to-image \
  -p "A matte black water bottle on a beige pedestal, studio lighting" --json

# Billable: wait for completion and save the files.
mkdir -p outputs
atlas generate image google/nano-banana-2/text-to-image \
  -p "A matte black water bottle on a beige pedestal, studio lighting" -o ./outputs/
```

Generation waits and downloads by default; the result reports status and saved
file paths. Use `--no-download` for remote results only.
[Complete image, video, speech, and 3D examples](https://github.com/AtlasCloudAI/cli/blob/main/docs/MEDIA_EXAMPLES.md)
include real model IDs and required inputs.

## Discover models

```sh
atlas models list --type video --json
atlas models list --type audio --json
atlas models list --type 3d --json
atlas models search seedance --type video --json
```

Use `atlas models get MODEL_ID --json` to inspect required fields and defaults.
Model availability and pricing depend on your account catalog. Audio and 3D
commands require the selected model and schema to be exposed there.
For model-specific flags, use `atlas generate video MODEL_ID --help`.

## Scripts and existing tasks

Use `--json` for scripts; output is also JSON when stdout is not a terminal.
`--no-wait` returns a submission receipt. After a timeout or interruption, use
its prediction ID with `atlas generate get` or `atlas generate wait` to continue
the same task. Local receipts are available through `atlas generate ops list`.
If submission is unknown, inspect the receipt before creating another billable job.

For CI, inject an API key from your secret store and authenticate explicitly:

```sh
printf %s "$ATLASCLOUD_API_KEY" | atlas auth login --token-stdin
```

The CLI does not automatically load `.env` or use `ATLASCLOUD_API_KEY` without
that login command. See the [script and JSON guide](https://github.com/AtlasCloudAI/cli/blob/main/docs/api-caller-workflows.md)
and [runnable examples](https://github.com/AtlasCloudAI/cli/tree/main/examples).

## Commands

| Command | Purpose |
|---|---|
| `atlas auth` | Sign in, check/refresh the existing session, or sign out |
| `atlas models` | Discover models, filter capabilities, page results, and inspect schemas |
| `atlas chat` | Chat or analyze supported inputs; submit JSON conversations using the model's declared protocol |
| `atlas upload` | Store a reusable media reference without invoking a model |
| `atlas generate` | Generate image/video/audio/3D outputs, estimate cost, and retrieve tasks |
| `atlas generate ops` | Inspect local receipts and resume accepted tasks |
| `atlas generate history` | Find server-side tasks independently of local receipts |
| `atlas skills` | Install or read the Atlas agent skill |
| `atlas account` | Select accounts or read balance, usage, and costs (public reports require API key authentication) |
| `atlas doctor` | Diagnose local installation and configuration |
| `atlas update` | Update an official native installation |
| `atlas version` | Show the installed version |

Run `atlas --help` or `atlas <command> --help` for flags. Chat currently returns
its full response when ready; it does not stream tokens.

## Updating and troubleshooting

Official native installs check for background updates during interactive use,
at most once every 24 hours. JSON commands and CI do not start background updates.

```sh
atlas update          # Native installer: update now
atlas update --check  # Check only
atlas doctor --json  # Local diagnostics

# For package-manager installs:
brew upgrade atlascloud
npm install -g atlascloud-cli@latest
```

Set `ATLAS_AUTO_UPDATE=0` in your shell profile to disable background updates.
For authentication errors, use `atlas auth ensure --non-interactive`; log in again
if credentials cannot be refreshed. For an unknown model, search the live catalog.
If generation succeeded but download failed, retrieve the same task again.
[More troubleshooting and recovery](https://github.com/AtlasCloudAI/cli/blob/main/docs/api-caller-workflows.md#recover-after-a-timeout).

## Privacy and uninstall

Authentication uses your platform's credential storage or a protected local
fallback. Official releases send usage events with command, model ID, version,
platform, duration, and outcome/error metadata, linked to a random installation ID.
They exclude prompts, auth/API tokens, media content, and file paths.
Set `ATLAS_TELEMETRY=0` before installation and keep it set to disable usage events
and the installer ping. This does not disable the API requests needed for your task.
In PowerShell, use `$env:ATLAS_TELEMETRY="0"`.

Optionally run `atlas auth logout` to clear credentials, then uninstall:

```sh
rm -f "$HOME/.local/bin/atlas"   # Default shell install
# Or, for your package manager:
brew uninstall atlascloud
npm uninstall -g atlascloud-cli
```

On Windows, remove `%LOCALAPPDATA%\AtlasCloud\bin\atlas.exe`, or your chosen
custom install path, and remove the unused directory from your user PATH.

## Supported models

<!-- ATLAS-MODELS:START lang=en campaign=cli groups=video,image,3d,llm -->
<!-- ⚠️ Auto-generated from the live model catalog by AtlasCloudAI/.github/scripts/update-models-readme.mjs — do not edit by hand. -->
- 🎬 **Video** (264) — Seedance 2.5 Flash · Seedance 2.5 · Bach 1.0 Pro · MiniMax H3 Max · MiniMax H3 Fast · Gemini Omni 1.1 Flash
- 🎨 **Image** (157) — MiniMax H3-Image Highspeed · MiniMax H3-Image · GPT Image 2.6 Sunburst · GPT Image 2.6 Flare
- 🧊 **3D** (20) — Seed3D 2.0 · Tripo H3.1 · Hunyuan 3D Rapid · Hunyuan 3D Pro
- 💬 **LLM** (91) — MiMo V2.6 Pro · MiMo V2.6 Flash · MiMo V2.6 Pro Ultraspeed · Ergo 1.0

- 📚 **Explore more** — [all 608 live models »](https://www.atlascloud.ai/models?utm_source=github&utm_campaign=cli)
<!-- ATLAS-MODELS:END -->

## Task guides

- [Generate product images with Claude Code or Codex](https://github.com/AtlasCloudAI/cli/blob/main/docs/PRODUCT_IMAGES_WITH_AGENTS.md) — install the skill, estimate cost, and save a product photo.
- [Turn an image into a video from your terminal](https://github.com/AtlasCloudAI/cli/blob/main/docs/IMAGE_TO_VIDEO.md) — inspect inputs, estimate cost, and resume the same task after an interruption.

## Guides and support

- [English agent guide](https://github.com/AtlasCloudAI/cli/blob/main/docs/AGENT_QUICKSTART_EN.md) / [中文指南](https://github.com/AtlasCloudAI/cli/blob/main/docs/AGENT_QUICKSTART.md)
- [Complete media examples](https://github.com/AtlasCloudAI/cli/blob/main/docs/MEDIA_EXAMPLES.md) / [Script and CI guide](https://github.com/AtlasCloudAI/cli/blob/main/docs/api-caller-workflows.md)
- [CLI documentation](https://www.atlascloud.ai/docs/cli) / [Changelog](https://github.com/AtlasCloudAI/cli/blob/main/CHANGELOG.md)
- [GitHub Issues](https://github.com/AtlasCloudAI/cli/issues) — include version, OS/arch, install method, and the failing command with secrets removed.
- [Discord](https://discord.gg/MWmMr4q9es)

This repository hosts installers, releases, and package-manager wrappers; the
Go source is maintained separately. Other integrations:
[MCP Server](https://github.com/AtlasCloudAI/mcp-server),
[Atlas Cloud Skills](https://github.com/AtlasCloudAI/atlas-cloud-skills),
[ComfyUI](https://github.com/AtlasCloudAI/atlascloud_comfyui), and
[n8n](https://github.com/AtlasCloudAI/n8n-nodes-atlascloud).

## License

MIT

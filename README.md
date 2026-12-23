![Harrington](assets/readme-banner.png)

# Harrington

**Build apps with AI, from idea to release, on your Mac.**

Harrington is a local-first AI coding app for Apple Silicon Macs, made by Harrington Technology. It takes you from a rough idea through a plan, small steps, checks, the build and the release, and asks you multiple-choice questions along the way.

This is Harrington Technology's public repository. It holds the install steps, the downloads for each release and the licence. The code lives in a private repository.

## Runs on the AI you choose

- A free AI that runs on your Mac, through llama.cpp
- Your own key from Anthropic, OpenAI, DeepSeek, Kimi or xAI
- The Claude Code you already use, on your own plan

Harrington never charges you for AI use.

## Install

```sh
brew install neon-atlas/tap/harrington
```

Then start it:

```sh
harrington
```

Your browser opens so you can sign in to a free Harrington account. The setup questions that follow pick an AI for you, and can install a free local one.

Requirements:

- An Apple Silicon Mac (M1 or later)
- [Homebrew](https://brew.sh)
- Node.js 26, which Homebrew installs with Harrington if you do not have it

## Update

```sh
brew upgrade harrington
```

## Uninstall

```sh
brew uninstall harrington
```

Your settings, chats and cache stay on your Mac, in `~/.config/harrington-technology`, `~/.local/share/harrington-technology` and `~/.cache/harrington-technology`. Delete those folders to remove them.

## What it looks like

![Harrington theme preview](assets/theme-preview.png)

## Downloads

Each version is on this repository's [Releases](https://github.com/Neon-Atlas/harrington/releases) page, with its SHA-256 checksum. Homebrew installs from there. The formula itself lives in [Neon-Atlas/homebrew-tap](https://github.com/Neon-Atlas/homebrew-tap), which also keeps the downloads for versions up to 1.0.3.

## What is in this repository

| Path        | What it is                           |
| ----------- | ------------------------------------ |
| `README.md` | This page                            |
| `assets/`   | The Harrington images this page uses |
| `LICENSE`   | The licence for Harrington           |

## Harrington Technology

Harrington is made by Neon Atlas Ltd (company number 17390701) in the United Kingdom.

- Website: [harrington.technology](https://harrington.technology)
- Install guide: [harrington.technology/download](https://harrington.technology/download)
- Pricing: [harrington.technology/pricing](https://harrington.technology/pricing)
- Privacy notice: [harrington.technology/privacy](https://harrington.technology/privacy)
- Terms of service: [harrington.technology/terms](https://harrington.technology/terms)
- Help and contact: [hello@neonatlas.uk](mailto:hello@neonatlas.uk)

## Licence

Harrington is proprietary software. See [LICENSE](LICENSE) and the [terms of service](https://harrington.technology/terms). The open source parts of Harrington keep their own licences, which are listed in the third-party notices that come with each release.

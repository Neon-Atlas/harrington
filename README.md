![Harrington Technology: build apps with AI, from idea to release](assets/social-preview-1280x640.png)

# Harrington

**Build apps with AI, from idea to release.**

Tell Harrington what you want to make. It asks a few multiple-choice questions in plain English, builds the app and checks that it works.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/mac-dark.png">
  <img src="assets/mac-light.png" width="100%" alt="Harrington for Mac, in a project called Garden Planner. Harrington has built the watering schedules and all its tests pass. Under the words Your turn it asks when a reminder should arrive, and recommends the evening before. A panel says that two files changed and that the work is saved.">
</picture>

This is Harrington Technology's public repository. It holds the downloads for each release, the install steps and the licence. The code lives in a private repository.

## Get Harrington

You need a free Harrington account. [Create one here](https://harrington.technology/signup), or in Harrington when it opens. Sign in with the same account on each app, and your projects and chats are there.

### Mac app

Windows and buttons. If you are not sure which one to get, pick this one.

1. [Download Harrington for Mac](https://harrington.technology/mac/download).
2. Open the file and drag Harrington to Applications.
3. Open it and sign in.

It needs an Apple Silicon Mac (M1 or later) with macOS 26 or later. It looks for a new version once a day, and installs it when you say so.

### Terminal

The same Harrington, for people who like to type.

```sh
brew install neon-atlas/tap/harrington
harrington
```

It needs an Apple Silicon Mac and [Homebrew](https://brew.sh), which installs Node.js 26 with Harrington if you do not have it. Type `/update` in Harrington to get the newest version.

### Chrome extension

[Add it from the Chrome Web Store](https://chromewebstore.google.com/detail/harrington/ieidhpgpcgdeimbggccpeingioieognh), and Harrington can open your app in Chrome and try it while you watch. Type `/chrome` in Harrington to set it up.

### iPhone app

[Get it on the App Store](https://apps.apple.com/app/id6851184778). Read your sessions, answer Harrington's questions, send the next request and start a new chat, wherever you are. It is free, and it needs iOS 26 or later.

<p align="center">
  <img src="assets/terminal.png" height="480" alt="Harrington in the terminal. You asked for a weekly meal planner. Harrington asks who it is for, and has its recommended answer picked.">
  &nbsp;&nbsp;
  <img src="assets/iphone.png" height="480" alt="Harrington for iPhone, with a question from a chat on the Mac and three answers to tap.">
</p>

## Runs on the AI you choose

- A free AI that runs on your Mac, through llama.cpp. It needs 16 GB of memory or more.
- Your own key from Anthropic, OpenAI, DeepSeek, Kimi or xAI
- The Claude Code you already use, on your own plan

Harrington never charges you for AI use.

## What works today

- Projects with chats in them, the same on your Mac, in your terminal, on your iPhone and on the website
- A page for every project that shows what it is: its README with the pictures in it, or one Harrington puts together until there is one
- Multiple-choice questions with a recommendation, and every answer saved. One you answer on your iPhone is answered on your Mac too.
- When Harrington says the work is finished, it runs your project's own checks and shows you the result
- Your Mac can stay awake while Harrington is open, so you can walk away from it. Leave the lid open.
- More than 100 services to connect, such as GitHub, Notion, Linear, Figma, Slack and Stripe, and tools of your own through MCP
- Harrington Pages: ask for a report, a plan or a price list, and share it with people you name, with your organisation or by link. What you made in Claude can come over as a page too.
- Shared projects: invite somebody by email address, and they see what a project is for, its README and pictures, its key decisions and who is in it, never what you spend or your other files. You choose who can edit it. Everybody works on their own copy, and can let the others read their chats
- Any file in a message, such as a spreadsheet, a PDF or a ZIP

Your code stays on your Mac. If you choose a paid AI, the code it works on goes to that company. Your chats and pages, and each project's README and pictures, are kept in your account, and the [privacy notice](https://harrington.technology/privacy) says how.

## Uninstall

Drag Harrington from Applications to the Bin, or run this for the terminal app:

```sh
brew uninstall harrington
```

Your settings, chats and cache stay on your Mac, in `~/.config/harrington-technology`, `~/.local/share/harrington-technology` and `~/.cache/harrington-technology`. Delete those folders to remove them. What your account keeps, you can delete on [your account page](https://harrington.technology/account).

## Downloads

Every version of each app is on this repository's [Releases](https://github.com/Neon-Atlas/harrington/releases) page. [What changed in each one](https://harrington.technology/releases) is also on the website. Homebrew installs from here. The formula itself lives in [Neon-Atlas/homebrew-tap](https://github.com/Neon-Atlas/homebrew-tap), which also keeps the terminal app's downloads up to 1.0.3.

## What is in this repository

| Path        | What it is                         |
| ----------- | ---------------------------------- |
| `README.md` | This page                          |
| `assets/`   | Harrington's pictures and its icon |
| `LICENSE`   | The licence for Harrington         |

## Harrington Technology

Harrington is made by Neon Atlas Ltd (company number 17390701) in the United Kingdom.

- Website: [harrington.technology](https://harrington.technology)
- Guide: [harrington.technology/docs](https://harrington.technology/docs)
- Pricing: [harrington.technology/pricing](https://harrington.technology/pricing)
- Privacy notice: [harrington.technology/privacy](https://harrington.technology/privacy)
- Terms of service: [harrington.technology/terms](https://harrington.technology/terms)
- Help and contact: [hello@neonatlas.uk](mailto:hello@neonatlas.uk)

## Licence

Harrington is proprietary software. See [LICENSE](LICENSE) and the [terms of service](https://harrington.technology/terms). The open source parts of Harrington keep their own licences, which are listed in the third-party notices that come with each release.

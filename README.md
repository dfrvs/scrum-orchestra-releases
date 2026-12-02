# Scrum Orchestra for macOS

Scrum Orchestra is a desktop board for managing software projects with Claude and Codex agents. You can also use manual boards without an AI account.

## Install

1. Download the universal DMG from [GitHub Releases](https://github.com/dfrvs/scrum-orchestra-releases/releases/latest). Installers appear after the first signed release is published.
2. Open the DMG, drag **Scrum Orchestra** into **Applications**, and launch it from there.
3. Open a local Git repository or create a manual board. The release targets macOS 13 or later on both Apple silicon and Intel. For Git projects, check `git --version` in Terminal and install the macOS Command Line Tools if prompted.

## Set up an agent

Choose one provider. Install [Claude Code](https://code.claude.com/docs/en/setup) and configure your own [Claude API key](https://platform.claude.com/docs/en/get-api-key) or a supported cloud provider. The board discovers available Claude models, which can include Opus.

For Codex, install the [Codex CLI](https://developers.openai.com/codex/cli/) and use the board's dedicated Codex profile:

```sh
CODEX_HOME="$HOME/Library/Application Support/scrum-orchestra/codex" codex login
```

The app currently uses Russian UI labels. **Help → README** (`Справка → README`) opens the full English guide. Use **Retry** (`Повторить`) in the model picker after configuring or changing your provider.

## Updates

The app checks this repository for newer stable releases. It downloads updates in the background. When **Update ready** appears, quit normally and reopen the app. Use **Help → Check for Updates…** to check immediately. Local boards and settings stay in `~/Library/Application Support/scrum-orchestra/`.

Scrum Orchestra's original application code is licensed under MIT. Bundled components retain their own licenses and notices.

<p align="center"><img src="assets/app-icon.png" width="112" height="112" alt=""></p>

<h1 align="center">Scrum Orchestra</h1>

<p align="center"><strong>A macOS task board for coding agents and the people reviewing their work.</strong></p>

<p align="center">
  <a href="https://github.com/dfrvs/scrum-orchestra-releases/releases"><img alt="Download on GitHub Releases" src="https://img.shields.io/badge/Download-GitHub%20Releases-0969da?style=for-the-badge&amp;logo=github"></a>
</p>

<p align="center">
  <img alt="macOS 13 or later" src="https://img.shields.io/badge/macOS-13%2B-24292f?logo=apple">
  <img alt="Universal build for Apple silicon and Intel" src="https://img.shields.io/badge/Universal-Apple%20silicon%20%2B%20Intel-8250df">
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/License-MIT-2da44e"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#features">Features</a> ·
  <a href="#interface-language">Language</a> ·
  <a href="#connect-an-agent">Connect an agent</a> ·
  <a href="#updates">Updates</a> ·
  <a href="#support">Support</a>
</p>

![Scrum Orchestra demo board with task cards, progress columns, and a project chat bar](assets/board-en.webp)

*English interface preview with sample data.*

## Quick start

1. Open [GitHub Releases](https://github.com/dfrvs/scrum-orchestra-releases/releases) and download the universal `.dmg` from the latest published release.
2. Open the DMG, drag **Scrum Orchestra** into **Applications**, then launch it from there.
3. Create a manual board or open a local Git repository. Manual boards work without an AI account. For Git projects, run `git --version` in Terminal and install the macOS Command Line Tools if prompted.

| Platform | Requirements |
| --- | --- |
| macOS | macOS 13 or later, Apple silicon or Intel |
| Git projects | Git and at least one configured agent provider to run agent stages |
| Manual boards | The installed app |

## Features

- **Track work from planning to review.** See running stages, pending questions, and tasks ready for your check on one board.
- **Use Claude Code or Codex.** The app discovers models from your local providers, including Opus when available. Choose the provider for a project or override the model when a task needs it.
- **Keep Git changes isolated.** Agent work runs in task-specific worktrees. Review the changes before accepting them.
- **Organize work manually.** Create a board with your own columns and move cards without connecting a provider.

## Interface language

The English and Russian interface and the new app icon are in development for the next release. In builds that include them, the app follows your system language (Russian on Russian-language systems, English otherwise). To change it, open **Scrum Orchestra → Settings → App → Interface Language**, save your choice, and restart. Existing task titles and project data stay as written.

## Connect an agent

| Provider | Setup |
| --- | --- |
| **Codex** | Install the [Codex CLI](https://developers.openai.com/codex/cli/), then sign in to the dedicated profile using the command below. |
| **Claude Code** | Use your existing local [Claude Code](https://code.claude.com/docs/en/setup) installation and sign-in. Check the CLI with `claude auth status`. Set **Claude Code path** in app settings if you use a custom executable location. |

```sh
CODEX_HOME="$HOME/Library/Application Support/scrum-orchestra/codex" codex login
```

Scrum Orchestra starts the local Claude Code executable for model discovery and agent sessions. Claude Code handles its own sign-in and provider settings. If the CLI is already signed in, open the model picker in Scrum Orchestra and select **Retry** after any configuration changes.

For Claude Code installations configured with an API key or a cloud provider, keep using that configuration. A Finder launch uses the app's environment, so credentials set only in a terminal session are available when you start the app executable from that session. For details on subscription sign-ins and third-party Agent SDK integrations, see [Anthropic’s authentication policy](https://code.claude.com/docs/en/legal-and-compliance#authentication-and-credential-use).

The **Automatic** project profile uses Claude role defaults when Claude is available and Codex defaults when only Codex is available. Open the model picker and choose **Retry** (`Повторить`) after changing your provider. **Help → README** (`Справка → README`) opens the full English setup guide.

Boards and settings live on your Mac. Agent requests use your configured provider, so follow its data-handling guidance when working with sensitive projects.

## Updates

The app checks this repository for new stable versions. Select **Help → Check for Updates…** for an immediate check. When **Update ready** appears, quit normally and reopen the app. Your boards and settings remain in `~/Library/Application Support/scrum-orchestra/`.

## Support

- [Report a bug or request a feature](https://github.com/dfrvs/scrum-orchestra-releases/issues/new/choose)
- [Find help with installation and providers](SUPPORT.md)
- [Report an accessibility barrier](ACCESSIBILITY.md)
- [Report a vulnerability privately](SECURITY.md)
- [Contribute to this repository](CONTRIBUTING.md)

## License

Scrum Orchestra's original code is licensed under the [MIT License](LICENSE). Bundled components retain their own notices and licenses.

# Intigriti AI Report Writer

A skill for Claude and ChatGPT that helps bug bounty hunters write clear, concise vulnerability reports that triagers can reproduce on the first try, and review drafts before they're submitted.

AI Report Writer is built on Intigriti's Standards:
- [Triage Standards](https://go.intigriti.com/triage-standards)
- [Community Code of Conduct](https://go.intigriti.com/community-code-of-conduct)

![Intigriti AI Report Writer](/.github/assets/Intigriti-AI-Report-Writer.png)

## What it does

- Turns your notes, HTTP requests and PoC into a structured report: title, description, steps to reproduce, impact, severity and attachments
- Keeps your payloads and requests exactly as you tested them
- Keeps impact to what your evidence proves, and suggests an honest severity
- Flags missing information instead of making it up
- Reviews an existing draft and lists what to fix before you submit
- Follows Intigriti's Community Code of Conduct (e.g. no third-party evidence hosting)

You stay responsible for validating your finding and re-running every step before you submit.

## Install

### Claude Code

```
/plugin marketplace add intigriti/ai-report-writer
/plugin install ai-report-writer@intigriti
```

### Claude app (claude.ai, desktop, mobile)

Download [`skills/ai-report-writer`](skills/ai-report-writer) as a ZIP and upload it in Claude's skills settings.

### ChatGPT and Codex

```
codex plugin marketplace add intigriti/ai-report-writer
```

Then open the Plugins Directory in the ChatGPT desktop app, pick the **Intigriti** marketplace and install **Intigriti Report Writer**.

### Other agents

The skill follows the open [Agent Skills](https://agentskills.io) format, so the `skills/ai-report-writer` folder works in any agent that supports `SKILL.md`.

## Usage

Just describe your finding. The skill activates automatically:

> Write up this IDOR. Here's the request and response: ...

> Review my XSS report before I submit it: ...

> Is this a medium or a high?


## Contributors

Special thanks to the following awesome people for taking part of this project! 💙

* [Stefan Goossens (G0053)](https://www.linkedin.com/in/goossensstefan/)

You can become a contributor by directly taking part of this project. Please see the [Contributing guideline](docs/CONTRIBUTING.md) on how to contribute and further improve Intigriti AI Report Writer!

> [!WARNING]
> Security bugs should be reported via our [Vulnerability Disclosure Program (VDP)](https://app.intigriti.com/vdp). See [SECURITY.md](docs/SECURITY.md) for more details.

# License

This project is licensed and available under the [MIT License](LICENSE.md)
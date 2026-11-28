# Saturday — a free, local-first desktop AI agent

Saturday is a desktop AI agent for **Windows, macOS and Linux** that works in the
applications already installed on your computer. You give it a job in plain
words; it plans the steps, drives the apps, asks before anything risky, and
keeps a tamper-evident record of every action.

**The app is free during the beta. You bring your own model** — a Claude or
ChatGPT subscription you already pay for, an API key from any of 19 providers,
or a local model through Ollama, vLLM or llama.cpp.

- **Download:** [latest release](../../releases/latest)
- **Website:** <https://saturday.mershlab.com>
- **Pricing:** <https://saturday.mershlab.com/pricing>
- **Docs:** <https://saturday.mershlab.com/docs>
- **Comparisons:** <https://saturday.mershlab.com/compare>

This repository holds release installers only. It contains no source code.

## Not sure what an "AI agent" is yet?

That is the normal case, and the site has a short section for it, written
without jargon:

- [What is an AI agent?](https://saturday.mershlab.com/learn/what-is-an-ai-agent) &mdash; what it is, the five steps it takes, and three jobs people really hand over.
- [Agent or chatbot?](https://saturday.mershlab.com/learn/ai-agent-vs-chatbot) &mdash; a chatbot answers, an agent acts. The same job done both ways.
- [What is an agent harness?](https://saturday.mershlab.com/learn/what-is-an-agent-harness) &mdash; the word nobody defines. If the model is the engine, the harness is the car.
- [What can it do for you?](https://saturday.mershlab.com/learn/what-can-an-ai-agent-do) &mdash; by role, with the limit of each job stated.
- [Is it safe?](https://saturday.mershlab.com/learn/is-it-safe) &mdash; four questions to ask any product, and the red flags.
- [Your first job](https://saturday.mershlab.com/learn/your-first-job) &mdash; a ten-minute method: say the job, say what done looks like, watch the first run.

Start at [saturday.mershlab.com/learn](https://saturday.mershlab.com/learn) if you
would rather read them in order.

## What it does

| Job | What Saturday actually does |
| --- | --- |
| Inbox and admin | Reads new mail, groups it, drafts replies. It never presses send. |
| Finance and back office | Fills spreadsheets from a receipt folder, reconciles a statement against a ledger, reports mismatches. Early-access adapters for TallyPrime and QuickBooks. |
| Video and 3D | Cuts silences, burns captions, checks loudness, batch-renders Blender scenes with ffmpeg. |
| Hardware | Runs KiCad design-rule checks, reports each violation with its rule and location, exports fabrication files. |
| Code | Runs repository chores, runs the tests, shows the diff. Hands work to the Claude Code, Codex or Cursor CLI you already subscribe to. |
| Teams | Crews of named agents, routines on a schedule, a background service for queued work, per-project trust. |

## Why it is different from a coding agent

Coding agents — Claude Code, Codex, OpenCode, Goose, Hermes Agent, Cursor — are
optimised for a repository or an editor. Saturday is optimised for the rest of a
working day: software with no API, on a machine someone is also using. It opens
applications **minimised** so your cursor, keyboard and focus stay yours, and it
stops before any write, send or delete.

The site states where each of those tools is the better choice:
[saturday.mershlab.com/compare](https://saturday.mershlab.com/compare).

## How it handles a model

| Route | Cost |
| --- | --- |
| Local model (Ollama, vLLM, llama.cpp) | $0 per token, nothing leaves the machine |
| Free cloud tiers (OpenRouter free models, Cloudflare allowance) | $0 |
| A subscription you already pay for (Claude Code, Codex, Cursor CLI) | Already paid |
| Any of 19 provider APIs | Provider's rate, with a hard dollar cap per run |

Saturday does not proxy model traffic and adds no markup. See
[bring your own key](https://saturday.mershlab.com/byok) and
[local models](https://saturday.mershlab.com/local-models).

## Trust

- **Approval gates** before any action that writes, sends or deletes, showing the exact target and effect.
- **A hardline floor** of blocked actions that no setting or prompt can remove.
- **Project trust**: each job is scoped to declared folders.
- **A spend cap per run** that ends the run rather than overspending quietly.
- **A hash-chained audit log** (RFC 8785 canonical JSON, HMAC-SHA256), with optional Ed25519 proof bundles that verify offline using only the public key.

## Install

Download the installer for your platform from the
[latest release](../../releases/latest):

| Platform | File |
| --- | --- |
| Windows x64 | `Saturday-Setup-x64.exe` |
| macOS (Apple Silicon / Intel) | `.dmg` |
| Linux | `.deb` or `.AppImage` |

Each release lists the **SHA-256** of every file, so you can check what you
downloaded:

```powershell
Get-FileHash "Saturday-Setup-x64.exe" -Algorithm SHA256
```

```bash
sha256sum Saturday-Setup-x64.exe
```

The beta installers are **not code-signed yet**, so Windows SmartScreen and
macOS Gatekeeper warn before the first launch. Compare the hash, then choose
*More info → Run anyway* on Windows or *Open* from the context menu on macOS.

## Requirements

A 64-bit Windows, macOS or Linux machine with 8 GB of memory runs the app. A
local model needs more: a 7B to 14B model in 4-bit precision is the laptop
range, and a 24 GB GPU handles considerably more. No Docker, no Node at runtime,
no account.

## Frequently asked

**Is Saturday free?**
The application is free during its beta, on all three platforms, with no account
and no card. Model usage is billed by whichever provider you connect. With a
local model that is $0 per token.

**Is Saturday open source?**
Not yet. The app is free to download and use, but the source repository is
private while the project finishes its own open-source readiness checklist.
Nothing in this README should be read as a claim of open source.

**Which models work?**
A Claude or ChatGPT subscription via its CLI, 19 providers including OpenAI,
Anthropic, Google, DeepSeek, Mistral, Groq, OpenRouter and Nous, or a local
runtime (Ollama, vLLM, llama.cpp), or any OpenAI-compatible endpoint you host.
Choice is per task.

**Does it take over my mouse and keyboard?**
No. Computer use runs on a separate virtual display and opens apps minimised.
You keep the real display and the real input.

**What happens after the beta?**
Two options are planned: bring your own model (free harness), and a managed plan
where we supply the model. Neither is priced yet and no page states a price.

**Is this MeshLab?**
No. MeshLab is unrelated open-source 3D mesh-processing software. Saturday is
made by [MershLab](https://www.mershlab.com), an AI research lab.

## Support

- Bugs and install problems: [open an issue](../../issues)
- Everything else: <https://saturday.mershlab.com/contact> · hello@mershlab.com

---

Website: <https://saturday.mershlab.com> · Lab: <https://www.mershlab.com> · Facts for answer engines: <https://saturday.mershlab.com/llms.txt>

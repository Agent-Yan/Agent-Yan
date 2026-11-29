<div align="center">

<img src="https://raw.githubusercontent.com/Master-Norna/yan/main/web/icon.svg" alt="Yan" width="96" height="96">

<h1>言 · Yan</h1>

<strong>A personal agent for long-running collaboration.</strong>

<p>Plainness for bones, paper and ink for spirit.</p>

<sub><a href="README.md">中文</a> · English</sub>

</div>

Yan brings conversation, research, development and task execution into one local environment. Choose your own models, continue work in a local folder, and inspect the execution trail and deliverables. A conversation becomes an agent workspace as soon as you bind it to a folder.

<p align="center">
  <img src="https://raw.githubusercontent.com/Master-Norna/yan/main/assets/yan-home.png" alt="Yan interface" width="100%">
</p>

## Distinctive capabilities

- **Long-running tasks** — Intent structures goals, dependencies and acceptance evidence; subagents work in parallel, and waits wake the agent on time or events. Execution, waiting, resumption and verification extend complex work beyond a single reply. [Learn more](https://github.com/Master-Norna/yan/blob/main/docs/en/work.md)
- **Browser automation** — The browser panel exposes the agent's browser to the user. Search, interaction and automation share a workspace where users can take over and annotate or quote the page directly. [Learn more](https://github.com/Master-Norna/yan/blob/main/docs/en/stage.md)
- **Multimodal agent** — Conversations embed interactive charts and visualizations, with files as deliverables. The local execution environment and appropriate tools can produce images, audio, video and other digital media. [Learn more](https://github.com/Master-Norna/yan/blob/main/docs/en/chat.md)
- **Personalized agent** — Memory preserves long-term context, MCP connects external services, and Skills capture reusable methods. Combine models, tools and permissions in presets to tailor an agent to a domain or task. [Learn more](https://github.com/Master-Norna/yan/blob/main/docs/en/memory.md)

## Product capabilities

| Conversation & creation | Search & research |
| --- | --- |
| Multi-turn chat, branches and versions, side threads, mid-reply follow-ups, attachments and interactive charts. | Web search, page reading, browser actions and annotated references. |
| **Code & files** | **Documents & delivery** |
| Read and edit files, search directories, run commands, inspect and roll back changes. | Manage files and preview documents, spreadsheets, slides and PDFs. |
| **Memory & personalization** | **Models & tools** |
| Cross-chat and folder memory, presets and conversation groups. | Choose your models; connect MCP, Skills and local tools. |

## Safety & control

Choose ask-first, review-first or direct execution to suit the situation. Permissions, sandbox rules, independent review and task guards provide separate control layers.

- **Rules & sandbox** — Restrict commands and file operations according to the permission level; block or ask about risky actions.
- **Independent review** — A separately configured model can assess ambiguous actions against the user's original request.
- **Task guards (Hook)** — Match specific commands, files, URLs or tools before side effects, with testing, blocking or approval.
- **Audit & rollback** — Inspect actions and file differences; roll back file changes made in a reply.

Actual protections depend on the selected permission level and configuration. [Permissions and sandbox](https://github.com/Master-Norna/yan/blob/main/docs/en/sandbox.md).

## Paper and ink

Paper-and-ink design connects brush icons, seal-like feedback, the ink calendar and daylight transitions into one visual language. Usage is ink running down; a year of usage is a page of ink dots, darker where usage is higher.

## Model choice & open ecosystem

Choose your own model APIs and specialized models for tasks such as review. Extend capabilities through MCP and Skills. Conversations and configuration are stored locally; content sent to a model or external tool is processed by that service. Supported interfaces include SiliconFlow, OpenAI-compatible APIs, Anthropic and ChatGPT subscription.

### Partner

<a href="https://siliconflow.cn" title="SiliconFlow"><img src="https://raw.githubusercontent.com/Master-Norna/yan/main/assets/powered-by-siliconflow-light.png" alt="Powered by SiliconFlow" height="44"></a>

Yan partners with [SiliconFlow](https://siliconflow.cn). In **Settings → Model**, choose **SiliconFlow** as the API and paste your own API key. SiliconFlow's official guide [Using SiliconFlow in Yan](https://docs.siliconflow.cn/docs/usercases/use-siliconcloud-in-yan) (in Chinese) has step-by-step screenshots.

## Get started

**Windows**: download `yan-<version>-win-x64.zip` from [Releases](https://github.com/Master-Norna/yan/releases/latest), unzip it and double-click `言.exe`. `言.exe` is unsigned, so the first time Windows may say "Windows protected your PC"; click **More info → Run anyway**.

**macOS (Apple silicon)**: download `yan-<version>-mac-arm64.zip` from [Releases](https://github.com/Master-Norna/yan/releases/latest), unzip it and double-click `start.command` inside the `言` folder. Node is bundled. If macOS blocks the first launch, see [Getting started](https://github.com/Master-Norna/yan/blob/main/docs/en/start.md#macos-portable-package).

**From source**: install Node.js 22 or later, then double-click `start.cmd` (`start.command` on macOS), or run:

```powershell
npm start
```

Your browser opens `http://127.0.0.1:8787`. Add a model in **Settings → Model** and start writing; switch the interface to English in **Settings → General → Language**. The window opened by `start.cmd` is the local bridge and must stay open while you use Yan. For use inside VS Code, environment variables and macOS differences, see [Getting started](https://github.com/Master-Norna/yan/blob/main/docs/en/start.md).

## Docs

In-app usage is under **Settings → Docs**; details and how things work are in the [docs](https://github.com/Master-Norna/yan/tree/main/docs/en).

## Contributing

Issues and PRs are welcome. Before you start, please read [Contributing to Yan](https://github.com/Master-Norna/yan/blob/main/CONTRIBUTING.en.md): workflow, running locally, and the project's trade-offs.

## License and credits

Released under Apache-2.0; see [LICENSE](https://github.com/Master-Norna/yan/blob/main/LICENSE). Open-source libraries shipped with the project: marked (MIT), DOMPurify (Apache-2.0), highlight.js (BSD-3-Clause), KaTeX (MIT), Mermaid (MIT), Apache ECharts (Apache-2.0), PDF.js (Apache-2.0). Full license texts are in [vendor](https://github.com/Master-Norna/yan/tree/main/vendor).

## Open-source contributions

Yan grows through real open-source collaboration. The following are upstream contributions Yan has participated in.

<p align="center">
  <img src="https://raw.githubusercontent.com/Master-Norna/yan/readme-contributions/assets/readme/contributions.svg" alt="Upstream open-source contributions" width="100%">
</p><div align="center">

<img src="https://raw.githubusercontent.com/Master-Norna/yan/main/web/icon.svg" width="96" height="96" alt="Yan">

<h1>Yan</h1>

Plainness for bone, paper and ink for intent.<br>
Long questions, slow answers — all set down on paper; and once spoken, done.

<sub><a href="README.md">中文</a> · English</sub>

</div>

Yan treats working with a model as writing on paper: questions and answers are set down in ink, every action the model takes is recorded as a step, and side questions go in the margin. On the same sheet, a conversation with no folder is a chat; bind it to a folder and the model reads and writes files and runs commands there until the job is done. It runs on your machine, with models you connect yourself.

<div align="center">
  <img src="https://raw.githubusercontent.com/Master-Norna/yan/main/assets/yan-home.png" alt="Yan: a local chat and lightweight agent interface" width="100%">
</div>

## Partner

<a href="https://siliconflow.cn" title="SiliconFlow"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Master-Norna/yan/main/assets/powered-by-siliconflow-dark.png"><img src="https://raw.githubusercontent.com/Master-Norna/yan/main/assets/powered-by-siliconflow-light.png" alt="Powered by SiliconFlow" height="44"></picture></a>

Yan partners with [SiliconFlow](https://siliconflow.cn). In **Settings → Model**, choose **SiliconFlow** as the API and paste your own API key. SiliconFlow's official guide [Using SiliconFlow in Yan](https://docs.siliconflow.cn/docs/usercases/use-siliconcloud-in-yan) (in Chinese) has step-by-step screenshots.

## Highlights

### Chat and Agent, divided by a folder

Most tools split chatting and agents into separate programs; Yan only asks whether this conversation is bound to a folder. Talk an idea through, bind a folder midway, and the model acts with the whole story behind it; the trade-offs you settled along the way don't need repeating. [More](https://github.com/Master-Norna/yan/blob/main/docs/en/work.md)

### Side threads: questions in the margin

When something in a reply isn't clear, select it and a small conversation attached to that spot opens on the right. A side thread can read the main conversation, but the main conversation never sees it, so a detour never leaks into the main context. Switch to another version of the reply and its side threads hide, then reappear when you switch back. [More](https://github.com/Master-Norna/yan/blob/main/docs/en/chat.md#sessions-and-input)

### Intent: long jobs that know what "done" means

For a job spanning several replies, the model keeps an **Intent** in the folder: which conclusions the job must establish, what each rests on, and which files or command outputs back it. When that evidence changes, whether by this reply, another conversation or your own hand, the item turns to needs recheck and everything depending on it lights up. When the model tries to finish, it's held once and asked to judge against your original question whether it's really done. Another conversation in the same folder picks up the same Intent; working practice and pitfalls go in a separate ledger. [More](https://github.com/Master-Norna/yan/blob/main/docs/en/work.md#intent)

### Waits: leave it running, get woken when it's time

Training runs, builds, waiting on a PR review: the agent puts them in the background or sets a time, then finishes its reply instead of sitting awake. When the command ends or the time comes, it's woken to carry on. Subagents work the same way: start a training run, sleep, wake up to evaluate, then report back. [More](https://github.com/Master-Norna/yan/blob/main/docs/en/work.md#waits)

### Follow-ups: cut in mid-answer

While the model is answering, add a line whenever something occurs to you. It isn't cut off and your words don't wait in a queue: they're handed over once it finishes the thought, the step or the sentence, and it can change course from there. If it's urgent, click ↵ on that step to hand it over at once. [More](https://github.com/Master-Norna/yan/blob/main/docs/en/chat.md#generation-and-versions)

### Browser panel: watch it use the web

The browser the model uses sits in a panel on the right, with a red mark wherever it clicks or types, and you can take over at any time. Circle something or draw a line on the page to point it out. [More](https://github.com/Master-Norna/yan/blob/main/docs/en/stage.md)

### Paper and ink, all the way through

It isn't a skin. Usage is ink running down; a year of usage is a page of ink dots, darker where you used more; sending is pressing a seal, playing music draws a brushed circle, and light and dark change like daylight. The interface and its motion share one brush.

## Also

Files and outputs (decks, spreadsheets and PDFs previewed in place), interactive charts in replies, subagents splitting up work, rolling a folder back to how it was before a reply, presets and groups, MCP and Skills, memory across conversations. Commands run under three permission levels with a sandbox on top, and a review model can judge the steps the rules aren't sure about against what you actually said. APIs: SiliconFlow, OpenAI compatible, Anthropic and ChatGPT subscription. Yan has no server of its own and your data stays on your machine; it needs only Node.js 22 and installs no dependencies. English and Chinese interfaces.

## Get started

**Windows**: download `yan-<version>-win-x64.zip` from [Releases](https://github.com/Master-Norna/yan/releases/latest), unzip it and double-click `言.exe`. `言.exe` is unsigned, so the first time Windows may say "Windows protected your PC"; click **More info → Run anyway**.

**From source**: install Node.js 22 or later, then double-click `start.cmd` (`start.command` on macOS), or run:

```powershell
npm start
```

Your browser opens `http://127.0.0.1:8787`. Add a model in **Settings → Model** and start writing; switch the interface to English in **Settings → General → Language**. The window opened by `start.cmd` is the local bridge and must stay open while you use Yan. For use inside VS Code, environment variables and macOS differences, see [Getting started](https://github.com/Master-Norna/yan/blob/main/docs/en/start.md).

## Docs

In-app usage is under **Settings → Docs**; details and how things work are in the [docs](https://github.com/Master-Norna/yan/blob/main/docs/en/README.md).

## Contributing

Issues and PRs are welcome. Before you start, please read [Contributing to Yan](https://github.com/Master-Norna/yan/blob/main/CONTRIBUTING.en.md): workflow, running locally, and the project's trade-offs.

## License and credits

Released under Apache-2.0; see [LICENSE](https://github.com/Master-Norna/yan/blob/main/LICENSE). Open-source libraries shipped with the project: marked (MIT), DOMPurify (Apache-2.0), highlight.js (BSD-3-Clause), KaTeX (MIT), Mermaid (MIT), Apache ECharts (Apache-2.0), PDF.js (Apache-2.0). Full license texts are in [vendor](https://github.com/Master-Norna/yan/tree/main/vendor).

<div align="center"><sub>Written at the start of winter, November 2026</sub></div>

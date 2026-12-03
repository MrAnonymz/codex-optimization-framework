# Codex Optimization Framework — v2.0

Two reusable English prompts for setting up Codex with model routing, specialist agents and scoped approvals. The reference setup uses GPT‑6.2 Sol for everyday work and calls GPT‑6.2 Astra for critical decisions. The framework is an independent community resource. One Windows and VS Code installation supplied the reference tests.

[Codex master prompt](01-Codex-Optimization-Master-Prompt.md) · [ChatGPT review prompt](02-ChatGPT-Optimization-Guide-Prompt.md) · [Case study and methodology](docs/case-study.md)

## What we measured

Two PCs used Codex on the same account over the same period, ending around **21:37 CET on December 3, 2026**. The baseline used GPT‑6 Astra High as its primary model. The optimized setup used Sol, Astra, Luna and Terra.

![Bar charts of Codex usage time and estimated credits per hour. The baseline recorded 26 h 37 min and 434.48 credits per hour. The optimized setup recorded 20 h 36 min and 268.29 credits per hour.](docs/figures/usage-and-credits.png)

| Metric | Baseline | Optimized |
|---|---:|---:|
| Codex usage time | 26 h 37 min | 20 h 36 min |
| Estimated credits per hour | 434.48 | 268.29 |
| Output tokens per hour | 74,930 | 141,188 |
| Reasoning tokens per hour | 24,072 | 51,847 |
| Share of input tokens served from cache | 97.20% | 98.66% |

That is **38.25% lower estimated credits per hour** and **22.6% less recorded Codex usage time**. The owner rated the quality as *same or better*. This was an observational comparison of two workloads. The credit figures are modeled at Standard speed, and the quality rating is subjective. Completed-task counts, actual billing and weekly allowance savings were outside the measurement. [Detailed results and limits](docs/case-study.md)

## Start here

1. Save your existing everyday settings and keep active coding work at a safe stopping point. No history move, backup deletion or project reset is required.
2. In a separate **ChatGPT** conversation, choose **GPT-6.2 · Extra High** if available (or High / a capable available alternative). Paste `02-ChatGPT-Optimization-Guide-Prompt.md` and supply `01-Codex-Optimization-Master-Prompt.md` as an attachment or pasted text so the reviewer can see the exact specification.
3. In a fresh dedicated **Codex** configuration session, prefer **GPT-6.2 Astra · Extra High · Standard · Ask for approval** if supported. Paste `01-Codex-Optimization-Master-Prompt.md`. Do not use Full Access to make installation easier. If the required approval mode is unavailable, audit only and agree on a supported deployment method.
4. Review the read-only audit and agree on the primary coordinator, models, roles, scope and security boundaries. Ask Codex for exact changes. Bring its sanitized proposal to ChatGPT for review. Approve only the exact changes you understand. No prompt here is blanket authorization for writes.
5. Deploy approved changes with a private verified backup and rollback. Start a fresh everyday session after the required reload; follow the minimal runtime checks. Only test additional capabilities when necessary or during their first real use.
6. Resume real work within the verified scope. Use the official usage display and comparable completed tasks to evaluate efficiency. Keep recovery backups; any later cleanup is separate.

## Recommended settings (reference, not mandatory)

| Session | Model | Reasoning | Speed | Approval |
|---|---|---|---|---|
| ChatGPT independent guide | GPT-6.2 | Extra High | UI default | Not a Codex shell approval setting |
| Codex one-time configuration | GPT-6.2 Astra | Extra High (`xhigh` if supported) | Standard | Personal / Ask for approval |
| Codex everyday hybrid coordinator | GPT-6.2 Sol | High | Standard | Scoped workspace + Auto-review if approved |
| Codex hybrid critical expert | GPT-6.2 Astra | High | Inherits root preference | Inherits parent permissions |
| Codex optional expert-led mode | GPT-6.2 Astra | High | Standard | Approved scoped policy |

Choose these settings in the client before sending the prompts. Availability varies by plan, account, installed version and managed policy. Extra High is optional, not a requirement to upgrade. The recommendation for the ChatGPT reviewer does not mean that its model is the same as the Codex Astra model. Configuration-session selections can persist; verify everyday defaults afterward.

## What the two prompts do

The master prompt is a setup specification, not a universal TOML file or replacement for every `AGENTS.md`. It includes eight role mappings (one primary plus seven specialist roles), all 14 expert-routing criteria, mandatory planning/implementation gates, focused skills, optional documentation MCP, scoped authorization, safe deployment, recovery, runtime evidence and measurement. The guide independently reviews reports and commands and helps the user proceed one step at a time.

The hybrid reference uses Sol as the working coordinator and Astra as a required expert for critical decisions. Users who prefer Astra as primary can choose expert-led mode. If named agents are unavailable, choose an explicitly limited alternative; do not pretend unsupported routing works. Role instructions complement but do not replace enforced sandbox permissions. One passed pilot is not proof of all future behavior.

No routine optimization step automatically migrates conversation history, edits an internal index, changes ACLs, deletes backups, weakens OS security, installs external dependencies or enables broad network access. Any genuinely necessary maintenance requires separate evidence and approval. A same-disk backup is not disaster recovery. Protect private reports before posting them publicly.

## Reference documentation

Checked December 2, 2026 for this revision. Always check the installed version, actual model catalog and current documentation when applying the prompts.

- [Models in ChatGPT and thinking levels](https://help.openai.com/en/articles/20001354-gpt-6-and-other-models-in-chatgpt)
- [Models in Work and Codex](https://learn.chatgpt.com/docs/models)
- [Custom agents and model routing](https://learn.chatgpt.com/docs/agent-configuration/subagents)
- [Configuration basics and precedence](https://learn.chatgpt.com/docs/config-file/config-basic)
- [Configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference)
- [AGENTS.md discovery and instruction limits](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [Permission profiles and platform enforcement](https://learn.chatgpt.com/docs/permissions)
- [Permission modes](https://learn.chatgpt.com/docs/permission-modes)
- [Auto-review](https://learn.chatgpt.com/docs/sandboxing/auto-review)
- [Skills and invocation policy](https://learn.chatgpt.com/docs/build-skills)
- [Speed settings](https://learn.chatgpt.com/docs/agent-configuration/speed)
- [OpenAI documentation MCP](https://developers.openai.com/learn/docs-mcp)
- [Context7 for Codex](https://context7.com/docs/clients/codex) / [OAuth](https://context7.com/docs/howto/oauth)
- [ChatGPT and Codex usage limits](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-usage-limits)

See [the v2.0 review](REVIEW.md) for the revision rationale, expected behavior checks and known limits. [SHA-256 checksums](SHA256SUMS.txt) cover the documents, license text and figures.

## License

The original prompts, documentation and charts are available under CC0 1.0 Universal. You may copy, modify, share and use them commercially without asking permission. [CC0 legal text](LICENSE)

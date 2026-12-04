# GH-300 cheatsheet — "if the question says X, choose Y"

> Skim one domain right before you drill it in the [trainer](GH-300-trainer.html).
> Memorize the **trigger words** in the left column: most GH-300 questions are solved by spotting them.
> Exam: 100 min · pass 700/1000 · about 60–75 questions · includes "does this solution meet the goal?" series you can't return to.

| Domain | Weight |
|---|---|
| 1 · Use GitHub Copilot responsibly | 15–20% |
| 2 · Use GitHub Copilot features | 25–30% |
| 3 · Understand GitHub Copilot data and architecture | 10–15% |
| 4 · Apply prompt engineering and context crafting | 10–15% |
| 5 · Improve developer productivity with GitHub Copilot | 10–15% |
| 6 · Configure privacy, content exclusions, and safeguards | 10–15% |

## Ten reflexes

1. **The human is always responsible.** Any option that says Copilot "guarantees", "ensures" or "replaces review" is wrong.
2. **Copilot never runs your code** to check a suggestion. "Copilot executed / measured / verified" is wrong.
3. **Business and Enterprise data is never used for training.** Free/Pro users control it in personal settings.
4. **Org or enterprise policy beats the user.** A member with an org seat can't override a policy.
5. **Content exclusion** = Business/Enterprise only, set by repo admin / org owner / enterprise owner, up to 30 min to apply (reload the IDE to speed up).
6. **Coding agent:** assigned an issue, runs in GitHub Actions, pushes to a `copilot/` branch, opens a draft PR, needs a human to approve.
7. **Copilot code review** leaves a **Comment** review only. It never approves or blocks a merge.
8. **Audit log** = admin events (seats, policies). **Metrics** = usage. Neither stores prompts or suggestions.
9. **Better prompt** = specific + context + examples + constraints + small steps. "Shorter" or "vaguer" is never the answer.
10. Two answers both sound good? Pick the one that **keeps a human in the loop** and uses the **narrowest, built-in** feature.

---

## Domain 1 · Responsible AI (15–20%)

| Scenario trigger | Choose |
|---|---|
| "Tests pass", "Copilot also wrote the tests", "is the code correct?" | Not proof. **Review the tests** and add independent / edge-case tests |
| A method, flag, package or version that "looks real" but fails | **Hallucination.** Verify against official docs; check packages exist before installing |
| "Understand capabilities and limitations", "explain how it was evaluated" | **Transparency** |
| "Who is responsible for the outcome" | **Accountability** (the developer and the organization, never the tool) |
| Unequal outcomes, stereotypes, name or location used as a feature | **Fairness** |
| Accessibility, disabilities, many languages | **Inclusiveness** |
| "Behaves as intended", fails silently, safety-critical | **Reliability and safety** |
| Personal data, customer records, secrets in prompts | **Privacy and security**: synthetic or masked data, never real PII or secrets |
| "Developers stopped reviewing", "trusts it blindly" | **Automation bias / over-reliance**: same review gates for AI code |
| Hidden instructions in an issue, web page or file the agent reads | **Prompt injection**: firewall, limited permissions, human approval of commands and PRs |
| Less common language, niche framework, new library version | Lower-quality or outdated suggestions (training data, cutoff): give the version and current docs as context |

**Risks:** insecure code · hallucinated APIs · public-code matches (license/IP) · bias · secrets in output · agents running unintended commands.
**Mitigations:** review like human code · code scanning, secret scanning, dependency review · validate in proportion to impact · `/explain` before accepting · coding agent guardrails (`copilot/` branches only, firewall, workflow runs need approval, the requester can't approve the agent's PR).

---

## Domain 2 · Copilot features (25–30%)

### Which mode or surface?

| Scenario trigger | Choose |
|---|---|
| "Autonomously", "picks the files itself", "runs commands and iterates on errors", in the IDE | **Agent mode** |
| "Only the files I choose", working set, accept/discard per file | **Edit mode** |
| Just a question, no changes | **Ask mode** |
| "In the background", "assign the issue", "opens a pull request" | **Copilot coding agent** (agent mode is local and synchronous) |
| Change the agent's PR | Comment on the PR mentioning **`@copilot`** |
| Review every PR automatically | Ruleset **"Request Copilot review"** (CODEOWNERS and instructions don't trigger reviews) |
| Copilot didn't review the new push | Re-request review, or enable **review new pushes** in the ruleset |
| Curated context shared with a team (repos, files, issues, notes) | **Copilot Spaces** |
| Build and deploy a micro app from natural language | **GitHub Spark** |
| Next change away from the cursor, update call sites | **Next edit suggestions** |
| Fix for a code scanning alert | **Copilot Autofix** |
| Third-party integrations (Copilot Extensions were sunset) | **MCP** |

### Customization files

| Need | File |
|---|---|
| Rules for every chat in the repo, automatically | `.github/copilot-instructions.md` |
| Rules only for some files (`*.ts`, `tests/`) | `.github/instructions/*.instructions.md` with an **`applyTo`** glob |
| Keep a path instruction away from code review or the agent | **`excludeAgent`** frontmatter |
| Reusable prompt you run on demand | Prompt file `.github/prompts/*.prompt.md`, run with **`/name`** |
| A persona with its own tools, model and instructions | **Custom agent** (formerly custom chat mode) |
| Keep the main context clean on a big task | **Subagents** |
| Instructions for agents, nested per folder | **`AGENTS.md`** (nearest one wins) |
| Conflict between personal, repo and org instructions | **Personal > repository > organization** |
| Review rules ignored in a long instructions file | Code review reads only the **first 4,000 characters** |

### Coding agent setup

| Need | Choose |
|---|---|
| Tools or dependencies before it starts | `.github/workflows/copilot-setup-steps.yml`, single job **`copilot-setup-steps`**, on the default branch |
| Agent can't reach a host | Add it to the **agent firewall allowlist** (setup steps aren't firewalled) |
| Secret for an MCP server used by the agent | **`copilot` environment**, name prefixed **`COPILOT_MCP_`** |
| MCP for the coding agent | Repository **Copilot coding agent settings** (tools only) |
| MCP for VS Code, shared with the team | **`.vscode/mcp.json`** committed to the repo |

### Copilot CLI

| Need | Choose |
|---|---|
| Install the terminal agent | `npm install -g @github/copilot`, then `copilot` (needs Node.js). `gh copilot suggest/explain` is the retired extension |
| One prompt, non-interactive | `copilot -p "…"` |
| Allow everything except one dangerous command | `--allow-all-tools --deny-tool 'shell(rm)'` (deny always wins) |
| Add a file / run a shell command / control the session | `@file` · `!command` · `/slash` |
| Continue earlier work | `--continue` (most recent) · `--resume` (pick one) |
| Hand the task to GitHub to finish as a PR | `/delegate` |
| Model / MCP / usage / extra folder | `/model` · `/mcp` · `/usage` · `/add-dir` |
| Where config and MCP live | `~/.copilot` (`mcp-config.json`) |
| First launch asks something | **Trust the folder** (never your home directory), then sign in |
| Org member can't use the CLI | The org/enterprise **Copilot CLI policy** is off |

### In the IDE (VS Code)

- `Tab` accept · `Esc` dismiss · `Ctrl/Cmd+→` accept next word · `Alt+]` / `Alt+[` next/previous suggestion · `Ctrl/Cmd+I` inline chat.
- Participants: `@workspace` · `@vscode` · `@terminal` · `@github`.
- Variables: `#codebase` (search the workspace) · `#selection` (highlighted text only) · `#file` · `#changes` · `#terminalSelection` · `#fetch` (web page).
- Slash commands: `/explain` `/fix` `/tests` `/doc` `/new` `/setupTests` `/clear`.

### Plans and administration

| Scenario trigger | Choose |
|---|---|
| Who changed a policy, when a seat was assigned | **Audit log**, filter `action:copilot` (no prompts, no acceptance rates) |
| Acceptance rate, active users, adoption | **Copilot metrics** (dashboard / API) |
| Find unused seats | `GET /orgs/{org}/copilot/billing/seats` → `last_activity_at` |
| Add seats for a whole team | `POST …/copilot/billing/selected_teams` (users: `selected_users`; remove: `DELETE`) |
| Removed seat: when does access end? | **End of the billing cycle** (pending cancellation) |
| Enterprise wants each org to decide | Enterprise policy **"Let organizations decide"** |
| Copilot Enterprise prerequisite | **GitHub Enterprise Cloud** (Business works with GitHub Free/Team orgs) |
| Free for verified students, teachers, popular OSS maintainers | **Copilot Pro at no cost** |
| IP indemnity applies when… | Business/Enterprise with **"Suggestions matching public code" = Block** |

Relative order of plans: **Free < Pro < Pro+** for individuals, **Business < Enterprise** for organizations. Allowances and billing units change often: check the [plans page](https://docs.github.com/copilot/about-github-copilot/plans-for-github-copilot) before the exam.

---

## Domain 3 · Data and architecture (10–15%)

**Request pipeline:** IDE gathers context → builds the prompt (token budget) → HTTPS to the GitHub proxy → filters (toxicity, relevance, prompt hacking) → LLM → post-processing (security patterns, public-code match) → developer reviews.

| Scenario trigger | Choose |
|---|---|
| What completions use as context | Code **before and after the cursor** (fill-in-the-middle), neighboring open tabs, file path, language, imports |
| Distant code ignored in a big file | **Limited context window**: open or reference the file, keep related code close |
| Same prompt, different answer | LLMs are **probabilistic** |
| Copilot gets arithmetic wrong | Ask it to **write code that computes it**, then run and test |
| How long prompts are kept | IDE completions: **not retained** · Chat, CLI, GitHub.com: **28 days** · engagement data: **2 years** |
| Is my data used for training? | **Business/Enterprise: never** · Free/Pro: personal setting |

---

## Domain 4 · Prompt engineering (10–15%)

| Scenario trigger | Choose |
|---|---|
| Instruction with no examples | **Zero-shot** |
| Input/output examples in the prompt, "exact format" | **Few-shot** |
| "Explain your reasoning / plan first" | **Chain-of-thought** |
| "Act as a security reviewer" | **Role prompting** (sets perspective, doesn't pick the model) |
| Answers drift after many turns or a topic switch | **New thread** (`/clear`) or remove irrelevant turns; restate constraints |
| Copilot uses the wrong library or style | Add the import, open a file with the pattern, give 1–2 examples, or put it in **custom instructions** |
| Big task | **Break it into steps**; pseudo-code comments as sub-prompts; iterate |
| "Make it secure" | Name the **explicit requirement** (parameterized queries, input validation) |
| Bug report prompt | Code + **observed vs expected** behavior + error message |

GitHub's best practices: start general, then get specific · give examples · break complex tasks down · avoid ambiguity · indicate relevant code · experiment and iterate.

---

## Domain 5 · Developer productivity (10–15%)

| Scenario trigger | Choose |
|---|---|
| Generate tests / set up a test framework | `/tests` · `/setupTests` |
| Better tests | Ask for **edge cases first**, name the boundaries, meaningful assertions, mocks for external calls |
| Lots of test data | Schema + constraints; for big volumes ask for a **generator script**; never real PII |
| Refactor legacy code safely | Explain it → **characterization tests** → change in small steps → verify |
| "It's faster now" | **You must measure**: Copilot doesn't run or benchmark code |
| Good coding agent task | Clear, well-scoped, low-to-medium complexity, with acceptance criteria |
| Main productivity benefits | Less context switching, boilerplate, learning unfamiliar code, docs, tests, PR summaries, commit messages |

---

## Domain 6 · Privacy, content exclusions and safeguards (10–15%)

| Scenario trigger | Choose |
|---|---|
| "Copilot must never read files in X" | **Content exclusion** (`.gitignore` and the public code filter don't do this) |
| "Don't suggest code that matches public code" | Policy **"Suggestions matching public code" → Block** |
| "Show me where it came from / the license" | **Code referencing** (Allowed + references; VS Code: Copilot output log) |
| Exclusion added but Copilot still suggests | Wait up to **30 min** or **reload** the IDE; check the seat comes from the org that set it |
| Problem only in some files or languages | Exclusion pattern or per-language `github.copilot.enable` |
| Copilot doesn't work anywhere | **Sign-in / seat / service status** first |
| Corporate network errors | Configure the **proxy**, allowlist hosts, trust the corporate certificate (never disable verification) |
| Where to read logs | **Output panel** (GitHub Copilot / Copilot Chat) |
| Exclusion gap unacceptable for an agent surface | **Turn that surface off by policy** + access controls + secret management |

### Content exclusion facts

- **Business and Enterprise only.** Repo level: repo admins. Org level: owners (any Git repo by URL, `"*"` = all repos). Enterprise: owners.
- Applies to users whose **seat comes from that org or enterprise**.
- Removes files from completions and chat context. It doesn't hide, encrypt or touch Git, and it **isn't a security boundary** (IDE type info can still leak in; symlinks and remote filesystems aren't covered).
- Agent surfaces have had **limited support** over time: check the [content exclusion page](https://docs.github.com/copilot/managing-copilot/configuring-and-auditing-content-exclusion) for which surfaces honor it today.

| Pattern | Matches |
|---|---|
| `/secrets/**` | Everything under the root `secrets/` folder only |
| `secrets.json` | That file name in any folder |
| `/secrets.json` | Only at the repo root |
| `*.cfg` | Every `.cfg` file anywhere |
| `secret*` | Names starting with "secret" anywhere |
| `/config/**` | Not `src/config` (anchored at the root) |

### Public code controls

- The duplication filter checks about **150 characters** around the suggestion against public GitHub code.
- **Block:** matching suggestions are never shown (and indemnity applies). **Allow:** shown with code references (repository, license).
- Vulnerability prevention filters some insecure patterns; it **doesn't replace code scanning**.

---

## Exam-day tactics

1. **Underline the constraint words first**: *in the background*, *only these files*, *automatically*, *organization-wide*, *never read*, *who changed*. Each one eliminates options.
2. When two answers both work, pick the **built-in, narrowest** feature that **keeps a human in the loop**.
3. **Solution-evaluation series:** judge each solution on its own against the stated goal. You can't go back, so decide before moving on.
4. Any answer where Copilot *guarantees*, *verifies* or *runs* something is almost always wrong.
5. Partial credit exists for multi-part questions: **answer every part**.

<sub>Unofficial study material, not affiliated with or endorsed by GitHub or Microsoft. When this sheet and GitHub Docs disagree, trust GitHub Docs.</sub>

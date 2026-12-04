# GH-300 · GitHub Copilot — from zero to certified

> **Who this is for:** developers who want to prove they can use GitHub Copilot well and safely, and team leads or admins who manage Copilot for an organization.
> **Time budget:** **~35 hours** over 3 weeks (≈ 1.5 h on weekdays + 4 h on weekends), or **~25 h** if you already use Copilot every day.
> **Main tools in this folder:**
> - 🎯 [**▶️ Open `GH-300-trainer.html` in your browser**](https://yahya-younes.github.io/ai-cloud-certification-hub/microsoft-azure/GH-300/GH-300-trainer.html) — **330 exam-style questions** (132 of them in a harder set 2) with explanations, "does this solution meet the goal?" series, domain drills, weak-skill tracking and a timed **60-question exam simulation** scored out of 1000.
> - 🗓️ [**▶️ Open `GH-300-planner.html`: your personal study plan**](https://yahya-younes.github.io/ai-cloud-certification-hub/microsoft-azure/GH-300/GH-300-planner.html) — enter your **start date, exam date and free hours per day**, and it builds a day-by-day schedule (~35 h) with the official learning paths, GitHub Docs, hands-on tasks, trainer drills and go/no-go gates, tracks your pace, and exports to your calendar (.ics).
> - 📄 [`cheatsheet.md`](cheatsheet.md) — one page per domain: "if the question says X, choose Y".

| Exam fact | Value |
|---|---|
| Certification | **GitHub Copilot** (exam GH-300), delivered on Microsoft Learn |
| Duration | 100 minutes (candidates report about 60–75 questions) |
| Passing score | 700 / 1000 |
| Question types | Single and multiple choice, yes/no statements, ordering, **"does this solution meet the goal?" series** you can't return to |
| Languages | English, Spanish, Portuguese (Brazil), Korean, Japanese |
| Hands-on needed | A GitHub account with Copilot (Copilot Free is enough to start) and VS Code |
| Validity | 2 years for GitHub certifications (GitHub is moving to Microsoft's renewal process: check the certification page) |
| Official page | [GH-300 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-300) — skills measured as of 7 August 2026 |

## Before you start: are you a beginner?

| Your background | Do this first |
|---|---|
| Never used Git or GitHub | 3 h of GitHub basics: repositories, branches, pull requests, issues, GitHub Actions at a glance |
| Never written code | 5–10 h of any language (Python or JavaScript): the exam's scenarios are about writing, testing and reviewing code |
| Never studied AI concepts | [AI-900 guide](../AI-900/) (~16 h), at least the generative AI and responsible AI parts |
| Comfortable with all three | Start below ⬇️ |

---

## The six domains

| # | Domain | Weight | Hours in the plan | What it really tests |
|---|---|---|---|---|
| 1 | Use GitHub Copilot responsibly | 15–20% | ~2 h | Responsible AI principles, risks (insecure code, hallucinations, public-code matches, prompt injection), mitigations, human review |
| 2 | Use GitHub Copilot features | 25–30% | ~9 h | IDE completions and Chat, Ask/Edit/Agent modes, custom instructions, prompt files, custom agents, MCP, coding agent, code review, Copilot CLI, plans, policies, seats API, audit log |
| 3 | Understand GitHub Copilot data and architecture | 10–15% | ~2 h | How a request flows, context and context window, filters, data retention, training, LLM limits |
| 4 | Apply prompt engineering and context crafting | 10–15% | ~2 h | Zero-shot vs few-shot, chain-of-thought, roles, giving context, iterating, chat history |
| 5 | Improve developer productivity with GitHub Copilot | 10–15% | ~2 h | Tests and test data, refactoring legacy code, documentation, learning unfamiliar code, what you must still measure |
| 6 | Configure privacy, content exclusions, and safeguards | 10–15% | ~4 h | Content exclusion (who, patterns, propagation, surfaces), public code filter, code referencing, IP indemnity, troubleshooting |
| — | Practice: trainer drills, 2 practice gates, 2 exam simulations, reviews | — | ~14 h | |

> 💡 **Where the points are:** Domain 2 alone is **~30% of the exam**, and the admin questions (policies, seats, content exclusion) are where most candidates lose points. If you are short on time, never cut the coding agent, customization files or content exclusion.

---

## Your personal plan in 2 minutes

1. Open the [**study planner**](https://yahya-younes.github.io/ai-cloud-certification-hub/microsoft-azure/GH-300/GH-300-planner.html).
2. Enter your **start date**, your **exam date** (or leave it empty to get the earliest sensible date), how many hours you can study on a weekday and on a weekend day, and which days of the week you study.
3. Click **Build my plan**. You get the same path that was used to pass this exam, spread over your dates: **Phase 1** Copilot hands-on → **Phase 2** data, prompting and admin → **Phase 3** exam mode, with three go/no-go gates (official practice assessment ≥ 65% then ≥ 80%, trainer simulation ≥ 800).
4. Tick tasks as you go: the planner shows today's session, how far ahead or behind you are, and warns you early if your dates are too tight. **Add to calendar (.ics)** puts every session in Google Calendar, Outlook or Apple Calendar.

Everything is saved only in your browser. Prefer a fixed, printable schedule? The 3-week version below covers the same content.

## The 3-week plan (~35 h)

Every study block follows the same loop, which is what makes the hours count:
**read or watch → try it in your editor → answer 5 trainer questions on that topic → log every miss.**

### Week 1 — Copilot hands-on (Domains 1–2) · ~13 h

| Block | Hours | Activity |
|---|---|---|
| 1 | 1 h | Turn on Copilot (Free is fine), install VS Code and the Copilot extensions. **Baseline:** one exam simulation in the trainer with no notes. Write the score down. |
| 2 | 1.5 h | **Responsible AI:** module [Responsible AI with GitHub Copilot](https://learn.microsoft.com/en-us/training/modules/responsible-ai-with-github-copilot/). Then trainer → **Domain 1** card. |
| 3 | 3 h | Learning path [GitHub Copilot Fundamentals Part 1](https://learn.microsoft.com/en-us/training/paths/copilot/). In a small project, try completions, inline chat, then **Ask, Edit and Agent mode** on the same change. Learn the participants (`@workspace`), variables (`#codebase`, `#file`, `#fetch`) and slash commands. |
| 4 | 2.5 h | **Customize Copilot:** add `.github/copilot-instructions.md`, a path-specific `*.instructions.md` with `applyTo`, and a prompt file you run with `/name`. Read about custom agents, `AGENTS.md` and MCP in VS Code. |
| 5 | 2.5 h | **Coding agent and code review:** assign an issue, `copilot/` branch, draft PR, `@copilot` comments, `copilot-setup-steps.yml`, firewall, `COPILOT_MCP_` secrets; code review is a Comment review only; Spaces and Spark. |
| 6 | 2 h | **Copilot CLI:** install with npm, trust a folder, try `@file`, `!command`, `/model`, `/delegate`, then `copilot -p` with `--allow-tool` / `--deny-tool`. Trainer → **Domain 2** card. |

### Week 2 — Under the hood and admin (Domains 3–6) · ~10 h

| Block | Hours | Activity |
|---|---|---|
| 1 | 1 h | **Gate 1:** official practice assessment (free, on the certification page). |
| 2 | 2 h | **Data and architecture:** the request pipeline, context window, filters, retention (completions not kept, chat 28 days, engagement data 2 years), no training on Business/Enterprise data. Trainer → **Domain 3**. |
| 3 | 1.5 h | **Prompt engineering:** [Prompt engineering for Copilot Chat](https://docs.github.com/copilot/using-github-copilot/copilot-chat/prompt-engineering-for-copilot-chat). Rewrite three vague prompts of your own. Trainer → **Domain 4**. |
| 4 | 2 h | Learning path [GitHub Copilot Fundamentals Part 2](https://learn.microsoft.com/en-us/training/paths/gh-copilot-2/): tests, refactoring, docs. Trainer → **Domain 5**. |
| 5 | 1.5 h | **Plans and admin:** [plans](https://docs.github.com/copilot/about-github-copilot/plans-for-github-copilot), org and enterprise policies, seats REST API, audit log vs metrics. |
| 6 | 2 h | **Content exclusion and safeguards:** [content exclusion](https://docs.github.com/copilot/managing-copilot/configuring-and-auditing-content-exclusion), patterns, public code filter, code referencing, troubleshooting. Trainer → **Domain 6**. |

### Week 3 — Exam mode · ~12 h

| Block | Hours | Activity | Go / no-go |
|---|---|---|---|
| 1 | 2 h | Trainer → **Hard questions (set 2)** | — |
| 2 | 2.5 h | Trainer **exam simulation #1** in exam conditions (phone away, 100 min), then review every miss | — |
| 3 | 1 h | **Gate 2:** official practice assessment again | ≥ 80% |
| 4 | 1.5 h | Trainer → **Retry missed** and **Weak skills** until every domain card is green | all domains ≥ 80% |
| 5 | 2.5 h | Trainer **exam simulation #2**, then review | **≥ 800 / 1000** |
| 6 | 1 h | Logistics: system test for online exams, try the [exam sandbox](https://GHCertDemo.starttest.com) | — |
| 7 | 1 h | Day before: [cheatsheet](cheatsheet.md) only. No new material. Sleep early. | — |

### Rules that make the plan work

- **Use Copilot every day** in a real project while you study: the exam rewards knowing which surface, file or setting does what.
- **Log every wrong answer the same day.** One line: *"trigger word → right feature or setting"*.
- **From the last week on, no new material**: only the trainer, your notes and the cheatsheet.
- **You are ready when** the exam simulation is ≥ 800 *and* every domain card is green — not when you "feel" ready.

---

## How to use the trainer

1. Click [**▶️ Open trainer**](https://yahya-younes.github.io/ai-cloud-certification-hub/microsoft-azure/GH-300/GH-300-trainer.html), or download [`GH-300-trainer.html`](GH-300-trainer.html) (click it, then **Download raw file**) and double-click it. It runs entirely in your browser: no account, no install, no tracking. Progress is saved in your browser only.
2. Click a **domain card** to practice with instant feedback, **Hard questions (set 2)** for the toughest scenarios, or **Exam simulation** for a timed, weighted 60-question exam.
3. Every answer shows **why** the right option is right and the others are wrong, with a **GitHub Docs** link to read.

---

## All the official resources

| Resource | Link | Why use it |
|---|---|---|
| Certification page (schedule, free practice assessment) | [GitHub Copilot certification](https://learn.microsoft.com/en-us/credentials/certifications/github-copilot/) | The official practice assessment is the "gate" in Weeks 2 and 3 |
| Study guide (skills measured + change log) | [GH-300 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-300) | Every line of it is covered by trainer questions |
| Learning path, part 1 | [GitHub Copilot Fundamentals Part 1](https://learn.microsoft.com/en-us/training/paths/copilot/) | Features, Chat, responsible use |
| Learning path, part 2 | [GitHub Copilot Fundamentals Part 2](https://learn.microsoft.com/en-us/training/paths/gh-copilot-2/) | Productivity, tests, use cases |
| Modules | [Responsible AI with GitHub Copilot](https://learn.microsoft.com/en-us/training/modules/responsible-ai-with-github-copilot/) · [Developer use cases](https://learn.microsoft.com/en-us/training/modules/developer-use-cases-for-ai-with-github-copilot/) · [Unit tests with Copilot](https://learn.microsoft.com/en-us/training/modules/develop-unit-tests-using-github-copilot-tools/) | Domains 1 and 5 |
| GitHub Copilot docs | [Plans](https://docs.github.com/copilot/about-github-copilot/plans-for-github-copilot) · [Prompt engineering](https://docs.github.com/copilot/using-github-copilot/copilot-chat/prompt-engineering-for-copilot-chat) · [Content exclusion](https://docs.github.com/copilot/managing-copilot/configuring-and-auditing-content-exclusion) | Where every trainer explanation links to |
| GitHub Trust Center | [github.com/trust-center](https://github.com/trust-center) | Data handling, retention and privacy questions |
| Exam sandbox | [GHCertDemo.starttest.com](https://GHCertDemo.starttest.com) | Practice the exam interface |
| Exam duration and experience | [Exam duration](https://learn.microsoft.com/en-us/credentials/support/exam-duration-exam-experience) | Timing, accommodations, online proctoring rules |

---

<sub>Unofficial study material written from the public GH-300 study guide, Microsoft Learn and GitHub Docs. Not affiliated with or endorsed by GitHub or Microsoft; the practice questions are original and are not real exam content. GitHub Copilot changes quickly: when an explanation and GitHub Docs disagree, trust GitHub Docs — and please open an issue so it can be fixed.</sub>

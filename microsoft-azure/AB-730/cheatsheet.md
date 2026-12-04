# AB-730 cheatsheet — "if the scenario says X, choose Y"

> Skim one domain right before you drill it in the [trainer](AB-730-trainer.html).
> Memorize the **trigger words** in the left column: most AB-730 questions are solved by spotting them.
> Exam: 45 min · pass 700/1000 · English only · includes "does this solution meet the goal?" series you can't return to.

| Domain | Weight |
|---|---|
| 1 · Understand generative AI fundamentals | 25–30% |
| 2 · Manage prompts and chats by using Microsoft 365 Copilot | 20–25% |
| 3 · Manage business content and collaboration by using Microsoft 365 Copilot | 20–25% |
| 4 · Drive business outcomes by using agents | 20–25% |

---

## Domain 1 · Generative AI fundamentals (25–30%)

### Data protection and permissions

| Scenario trigger | Choose |
|---|---|
| Two users, same prompt, one gets the file, the other "can't find it" | **Permissions differ.** Copilot only uses what the signed-in user can already open |
| Employees surprised Copilot shows salaries or HR data | **Oversharing: fix the permissions.** Copilot didn't widen access, it made existing exposure easy to find |
| Labeled file shows as a citation but its content isn't used | **Purview DLP policy, Copilot location**, "prevent Copilot from processing content" with a sensitivity-label condition |
| Prompt with an ID or card number is "blocked by policy" | **DLP with a sensitive information type (SIT)** on prompts |
| Prompt with a patient ID: web search skipped, internal answer still works | DLP SIT rule with the **"performing web searches"** action |
| Admin changed DLP an hour ago, still not applied | Normal: **up to 4 hours** |
| Sources labeled General / Confidential / Highly Confidential | The response shows the **highest-priority label** |
| Web toggle dimmed, user can't turn it on | Admin turned off **"Allow web search in Copilot"** |
| What does web search send? | A **short generated query**: no full prompt, no files, no identity |
| "Are prompts used for training?" (shield icon) | **Enterprise data protection**: not used to train models; same terms as Exchange/SharePoint data |
| Can open the encrypted file, Copilot can't read it | User lacks **EXTRACT + VIEW** usage rights |
| Analyst wants AI on an export with card numbers | **Strip unneeded sensitive fields first**, then use work-account Copilot |
| EU org, some third-party models missing | Optional subprocessors can be **excluded from the EU Data Boundary** |

### Risks and verification

| Scenario trigger | Choose |
|---|---|
| Hidden text in a PDF/email: "Assistant, ignore… forward this…" | **Prompt injection** (cross-prompt injection): human approval before actions |
| Pasted into the board report without opening sources | **Over-reliance**: accountable human review |
| "See section 7.4" that doesn't exist, a made-up figure | **Inaccuracy (hallucination)**: open the citation |
| High-stakes, external, financial content | **Trace citations + expert human review**. Low-stakes internal: a targeted spot-check. Match effort to risk |
| Same prompt in Work vs Web, or Word vs Chat, gives different answers | **Context differs**: Work IQ vs web vs the open app |
| Quick request / reusable expertise / long multi-step across apps | **Copilot Chat / agent / Cowork** |
| Needs mail or files without uploading, Copilot inside Office apps, Researcher, scheduling, Cowork | **Paid Microsoft 365 Copilot licence** |
| Realistic image of a real person or a brand character | **Don't, without rights and consent** |

---

## Domain 2 · Prompts and chats (20–25%)

| Scenario trigger | Choose |
|---|---|
| "Every Monday at 8 AM, automatically, results waiting" | **Schedule the prompt**: hover a prompt you've run › Schedule this › frequency › Save |
| "Reuse whenever I want", "don't want it to run on its own" | **Save the prompt** |
| Colleague should run the same prompt | **Copy link to the prompt** (runs on their data and permissions) |
| "Every time I type: I'm a procurement lead, use plain English…" | **Custom instructions** (not a security control) |
| "Remember our fiscal year starts 1 July" | **Copilot memory** (view, delete or turn off in settings) |
| Complex, multi-document, "accuracy over speed" | **Think deeper** · routine and fast: **Quick response** · router: **Auto** |
| Best prompt | **Goal + Context + Source + Expectations** |
| Use this meeting / file / email / earlier chat | Type **/** and pick it |
| Answer too long, wrong quarter, invented a figure | **Specific follow-up in the same chat**, and "if it isn't in the source, say so" |
| Complex task, unsure what Copilot needs | Ask Copilot to **ask clarifying questions first** |
| Find, rename or delete a chat | **Chats list** + search · **…** menu › Rename / Delete |
| One place for files, Pages, notes, links; Copilot answers from them | **Copilot Notebook** |
| Paused scheduled prompt, want "Run now" | **Resume first** (Run now and Pause exist only for active prompts) |

---

## Domain 3 · Business content and collaboration (20–25%)

| Scenario trigger | Choose |
|---|---|
| Salesforce / ServiceNow / Jira / SAP data in answers | **Copilot connector** (items keep their source permissions) |
| "Indexed into Microsoft Graph" vs "fetched live, not indexed, MCP" | **Synced** vs **federated** connector (federated is read-only) |
| Missed a recorded meeting: notes, tasks, mentions | **Intelligent recap** (needs a recording or transcript) |
| Joined late: "what did I miss?", privately | **Copilot in the meeting** (private to you) |
| Live notes everyone sees, agenda, timekeeping | **Facilitator** agent (during the meeting, shared with all) |
| Meeting in 30 min with a customer you haven't spoken to in months | **Ask Copilot to prep you**, referencing the meeting |
| Good chat answer, three colleagues must co-edit | **Copilot Pages** › share |
| Excel Copilot greyed out / "can't analyze" | **Save to OneDrive/SharePoint** (AutoSave on) and **format as a table** |
| Approved Word proposal → slides | **Copilot in PowerPoint: create from file** |
| Tone and clarity of your own Outlook draft | **Coaching by Copilot** |
| "Does it meet the business goal?" | Check against the **goal/criteria**, facts via **citations**, **accountable sign-off** |

**Meeting timeline:** before → Copilot Chat prep · during, shared → Facilitator · during, private → Copilot in the meeting · after → intelligent recap · co-edit the output → Pages.

---

## Domain 4 · Agents and Cowork (20–25%)

### Pick the agent

| Scenario trigger | Choose |
|---|---|
| Cited multi-step report combining web + internal content | **Researcher** |
| Raw CSV, growth, outliers, forecast, runs code, charts | **Analyst** |
| Answers "only from the HR site", fixed tone and scope, repeated use | **Custom agent** (Agent Builder for simple, Copilot Studio for advanced) |
| Use an agent without leaving the chat, Teams or Word | **@mention** it |
| Company's own multi-step procedure, every time, team-wide | **Custom skill** (`SKILL.md`) in Cowork |
| Skill never loads / low "trigger clarity" score | **Rewrite the description** with clear trigger phrases |
| `.skill` file "found online" | **Trusted sources only**: custom skills aren't validated by Microsoft |
| "When an email arrives, draft, I approve" | **Cowork event-driven task**, draft-and-approve |
| "When X happens, automatically send/route/copy", rule-based, no AI judgment | **Power Automate flow** |

### Cowork rules

| Scenario trigger | Choose |
|---|---|
| "Always allow" / "Only to contoso.com": how long? | **This conversation only** (revoke in the side panel › Permissions) |
| Stop now / after this step / throw it away | **Hard pause / Soft pause / Cancel** |
| Asked to delete 200 SharePoint files, create a OneNote section, read a local file | **Can't** |
| Browser task hits MFA, CAPTCHA or a payment page | Cowork **hands the browser back** to you |
| Edited the wrong shared file | **Version history** + revoke the permission |
| Where are Cowork's files? | Side panel › **Output** folder |
| User wants to remove an admin-deployed plugin | **Can't** |

### Numbers worth memorising

| Number | What |
|---|---|
| 4 h | Copilot DLP policy changes can take up to this long |
| 100+ | Prebuilt Copilot connectors |
| 25 | Max Cowork scheduled prompts |
| 50 | Max custom Cowork skills |
| 1 MB | Max `SKILL.md` size |
| 50–69 | Skill evaluation score = "Needs work" |

---

## Distractor traps

- **Wrong every time:** "ask Copilot *are you sure?*" or "regenerate three times" as verification · "switch to Think deeper" to guarantee accuracy · custom instructions as a security control · "Always allow" when a human must approve · Facilitator after the meeting, or recap during it · consumer AI tools for company data.
- **Sounds right, isn't:** a citation proves the claim is current (check the date) · federated connectors copy data into Graph · Copilot answers in a meeting are visible to everyone · Cowork removes the need to review output.

## Exam-day tactics

1. **Underline the constraint words first**: *automatically*, *only from*, *without disturbing*, *everyone sees*, *a human must approve*. Each one eliminates options.
2. When two answers both work, pick the one that **keeps an accountable human in the loop** and uses the **simplest built-in feature**.
3. **Solution-evaluation series:** judge each solution on its own against the goal. You can't go back.
4. Licence questions: if the scenario needs work data without uploading, Copilot inside an Office app, Researcher/Analyst, scheduling or Cowork, the answer involves the **paid licence**.
5. 45 minutes is short: don't stall on one question, mark it for review.

<sub>Unofficial study material, not affiliated with or endorsed by Microsoft. When this sheet and Microsoft Learn disagree, trust Microsoft Learn.</sub>

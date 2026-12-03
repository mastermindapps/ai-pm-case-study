# Case study: Building a multi-tenant construction SaaS as an AI Product Manager

> **Role:** Product Owner / AI Product Manager · **Timeline:** Sep 2026 – present · **Status:** pilot launches Jan 2027 on a real residential build
> **How it was built:** I set the direction, made every product decision and reviewed every change. Claude Code, an AI coding agent, wrote the code under rules and guardrails I defined. I don't hand-code.
>
> The source code is private and belongs to my company. This page describes the product work. Client names, prices and contract terms are left out on purpose. I'm happy to walk through the live app and code in an interview.

---

## 1. The problem

Small and mid-sized construction companies in India run each project on Excel, phone calls and WhatsApp threads. Two people suffer for it:

- **The CEO** can't answer the question that matters every morning: *"Which projects need my attention today, and why?"*
- **The homeowner** is spending their life savings and can't see what is happening on site, what they have paid, or whether the house will be ready on time. They find out by calling the company.

## 2. The opportunity and the bet

I inherited a working single-company demo app from another developer. It had never had real users. There were two options:

| Option | Cost | Risk |
|---|---|---|
| Rewrite from scratch | Months | Throws away working value |
| **Baseline it, then build on it** ✅ | Weeks | Inherited design choices |

I commissioned a **baseline report** before deciding. It found that the first planned feature set already existed and passed 40/40 workflow checks. So I **re-planned the roadmap around what existed** instead of rebuilding it:

- **Stage 0:** take ownership
- **Stage 1:** SaaS foundations (multi-tenancy, audit trail, secure files, settings)
- **Stage 2:** a narrow, customer-focused MVP

## 3. Discovery and scope: saying no

I worked with a **design-partner construction company** (tenant #1). Its pilot is a real three-storey house.

The first wish list read like an ERP: stakeholders, architect logins, approvals, a drawings workflow, cost tracking, WhatsApp automation, Tamil voice transcription. After sessions with the partner's CEO, I **cut the MVP to three features**, all answering one homeowner question: *"What is the real status of my project?"*

1. **Project financials:** estimate, approved changes, what has been paid and what is due
2. **Daily site recordings:** a note or voice note plus photos, visible to the customer
3. **Schedule tracking:** progress against plan, with reasons for any delay

Examples of scope decisions and their reasoning:

- **Revenue-side finance only.** No construction-cost tracking (expenses, vendor payments, margins). The homeowner needs to see their money. The company already has accounting tools, and tracking costs would make this an ERP.
- **The customer only views.** No approvals or uploads in the MVP. One-way transparency proves the value. Two-way workflows double the surface area.
- **Voice notes are stored and played back, not transcribed.** Site engineers prefer speaking (often mixing Tamil and English). Storing and replaying audio gives most of the value without an AI service, its cost or its errors.
- **Tamil translation deferred** after the CEO saw a Tamil demo and said it wasn't needed for the pilot. All UI text still goes through translation files, so it can be added later without rework.
- **Scope freeze with a swap rule.** After a fixed date, any new request goes on an "after the pilot" list unless something of similar size is dropped in exchange.

### Reacting to evidence

The roadmap changed when discovery showed something new:

- **Payments moved into the app.** At first the CEO's Excel workbook was the source of truth for payments. After reviewing the flow with the CEO, re-uploading a workbook for every payment was dropped. Payments are now recorded in the app with proof attached, and they are corrected by reversal, never by editing.
- **A bigger pain point emerged.** In discovery the CEO said they spend evenings preparing quotations by hand. Set-up moved to the front: the app now prepares the quotation and project schedule from the company's own rules. The success criteria give this the most weight.

## 4. Product principles that guard trust

These are written down and the build is held to them. Several are enforced by automated tests:

| Principle | How it's enforced |
|---|---|
| **Tenant isolation:** one company never sees another's data | A test fails the build if code queries data without scoping it to the company. Every new screen that takes a record ID gets a cross-company access test. |
| **Financial truth is never rewritten** | Baselines, payments and receipts are never edited or deleted. Corrections are new records (reversals, new versions). Current estimate = baseline + approved changes. |
| **Audit trail** | Every approval, payment, estimate change, schedule-date change and visibility change is logged (who, what, when) in an append-only table. |
| **Documents shown by role** | Customers see everything on their own project. Site engineers see technical documents only, never money. Every file passes a permission check before it is served. |
| **Configure, don't fork** | Each company feels the app was made for it (logo, terms, payment schedules, phase templates) through settings, never through company-specific code. |
| **No brand in code** | The product name is one setting, so a trademark issue costs a one-line change. A test enforces this. (It already paid off: the first working name hit a likely trademark conflict and was replaced without touching the code.) |
| **Platform staff have no routine access** to tenant data | A design principle, with a break-glass policy as an open question. |

## 5. How I run an AI coding agent as a PM

This is the part I'd most like to discuss. I treat the AI agent as a capable engineer who forgets everything between sessions. My job is to give it **context, constraints and a review loop**.

**1. A context file loaded in every session.** It covers what the product is, the non-negotiable rules above, the order of thinking I expect (*problem → actors → workflow → business rules → data → permissions → usability → implementation*), and what the agent may decide alone (standard UI patterns) versus what it must ask me (workflows, permissions, business rules).

**2. Decisions written down and never rewritten.** Over 90 numbered decisions in **two months**, each with a date, rationale and status. A changed decision gets a new entry that *supersedes* the old one, so the history of why stays visible. A separate open-questions log keeps unknowns from being quietly invented.

**3. Guardrails over trust.**
- 125 automated tests run on every change in CI, including the tenant-isolation and brand guards above.
- One backlog item at a time, on its own branch, reviewed with me before the next starts.
- The agent may merge its own pull request **only when I say "commit" and every check is green**. Deploying, provisioning and changes to real data always need my explicit go-ahead.

**4. Sensitive data stays out of the code.** Client names, fees and contracts live outside the repository. Seeds and tests use invented names. Each company's own rates stay as its settings, never in code.

**Results so far:** ~50 merged pull requests and 125+ commits in about ten weeks. The app went from a single-company demo to a multi-tenant SaaS running on a production server in India, with off-site backups.

## 6. An incident, and what I changed

During the first production deploy, the deploy script passed a secret key as a command-line argument. Part of it showed up in the AI agent's session while it was checking running processes.

- **Same day:** the key was rotated and the old one retired.
- **Root cause fixed, not just the symptom:** the deploy script now sends the key over a private channel (standard input) and never puts it on a command line.
- **Recorded as a decision,** so the rule outlives the session.

**Lesson:** an AI agent sees whatever your tools print. Design workflows so secrets never reach its view at all.

## 7. What I'd do differently

- **Run discovery with the partner's CEO earlier.** The biggest pain point (quotation preparation) surfaced late and reshaped the plan.
- **Agree a scope-freeze date from day one,** not after the backlog had grown.
- **Write the "what the agent must ask me" list before the first line of code.** Several early decisions were later superseded once the real workflow was clear; a written list of questions up front would have caught some of them sooner.

---

### Skills this demonstrates

Product discovery with a design partner · Ruthless MVP scoping · Decision logs and roadmap governance · Multi-tenant SaaS and trust/privacy by design · Directing AI coding agents with context, guardrails and review · Incident handling · Stakeholder management (CEO, homeowner, site engineer)

*Contact: Sreeram GE · [LinkedIn](https://www.linkedin.com/in/sreeram-eachambadi)*

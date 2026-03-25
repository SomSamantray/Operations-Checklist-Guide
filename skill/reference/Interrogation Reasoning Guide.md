# Interrogation Reasoning Guide

This file does NOT contain pre-written questions to reuse.
It contains a reasoning framework to help you generate the right questions
for whatever specific feature you are currently interrogating.

Read this before starting Phase 2. Apply its logic per feature — not its categories.

---

## The Core Reasoning Loop

For every feature F in the document, run this loop before asking any questions:

### Loop Step 1 — Extract the Document's Claims

Read the section(s) of the document describing feature F. Extract every concrete claim:
- Every step described ("go to Settings > Mio Guide")
- Every configuration mentioned ("set the CPM value")
- Every toggle or switch mentioned ("enable the button in the panel")
- Every code or snippet mentioned ("paste the widget code into your site")
- Every dependency stated or implied ("quota must be allocated first")
- Every role or actor mentioned ("the admin must configure this")
- Every system or panel named ("inside METS", "in the CRM sidebar")

These extracted claims become your question seeds.

### Loop Step 2 — Flip Each Claim Into a Failure

For each claim, ask: "What if this claim is false or this step was not done?"

Examples of flipping:
  Claim: "The widget code must be inserted on the website page"
  Flip: "What if the code was never inserted?" → "What if it was inserted on the wrong page?"
       → "What if it was inserted but with a typo?" → "What if the live site wasn't updated?"

  Claim: "Quota must be allocated in METS before the feature activates"
  Flip: "What if quota was never allocated?" → "What if it was allocated to the wrong feature?"
       → "What if it ran out mid-month?"

  Claim: "The Guide button must be enabled in the Mio Panel"
  Flip: "What if the button is toggled off?" → "What if the panel was saved without enabling it?"

Each flip = one candidate checklist question.

### Loop Step 3 — Rank by Likelihood

From your list of candidate questions, rank by:
1. Most commonly missed step (things clients or ops teams skip most often)
2. Silent failures (things that don't show an error but quietly don't work)
3. Configuration steps that look done but aren't (e.g. saved in draft, not published)
4. Dependencies that must happen in a specific order
5. Environment mismatches (staging vs live, test account vs real account)
6. Edge cases (quota exhausted, token expired, domain not whitelisted)

Keep the top 6–10. These become your questions.

### Loop Step 4 — Write Specific, Named Questions

Every question must:
- Name the specific screen, panel, toggle, or step from the document
- Be answerable by an ops team member doing a real check right now
- Have options that map to real states (Yes/No, Done/Not Done, Active/Inactive, etc.)
- Not bundle two checks into one question

---

## Reasoning Lenses — Apply Selectively Based on What the Document Says

These are lenses to look through when analysing a feature, not categories to apply uniformly.
Use only the lenses that are relevant to what the document describes for this specific feature.

**Setup Sequence Lens** — use if the document describes multi-step setup
  Ask yourself: Is there a required order? What happens if step 3 is done before step 1?
  What does "complete" look like vs "partially done"?

**Configuration Completeness Lens** — use if the document describes fields, values, or settings
  Ask yourself: Are there mandatory fields? What is the default state — configured or unconfigured?
  Can the feature appear set up but have a blank or wrong value in a critical field?

**Activation State Lens** — use if the document mentions toggles, enable/disable, or publish states
  Ask yourself: Is there a difference between "configured" and "active"?
  Can something be configured but not yet activated? Can it be accidentally deactivated?

**Code / Embed Lens** — use if the document mentions code snippets, embed scripts, or iframes
  Ask yourself: Where exactly must the code go? What does "correctly inserted" mean?
  What could make the code present on the page but still not work?
  (wrong location, cached page, modified code, staging vs live)

**Quota / Allocation Lens** — use if the document mentions quotas, limits, session counts, or CPM
  Ask yourself: Who sets the quota? Is there a separate allocation step?
  What happens at zero — silent stop or visible error? Is quota per feature or shared?

**Access / Visibility Lens** — use if the document mentions roles, permissions, or user types
  Ask yourself: Who can see this feature? Who can configure it?
  Can a user with the wrong role accidentally be the one testing?

**Data Prerequisite Lens** — use if the document mentions lead records, profiles, or CRM data
  Ask yourself: Does the feature require specific data to exist first?
  What happens if the lead has incomplete data? Does the feature behave differently per record?

**Integration / Connection Lens** — use if the document mentions external systems or services
  Ask yourself: What must be connected or authenticated?
  Can the integration appear connected but actually be broken (expired token, wrong credentials)?

**Environment / Deployment Lens** — use if the document involves client-side or website-side steps
  Ask yourself: Is the client testing on the live site or a local/staging environment?
  Has the latest code been deployed? Are there browser caching issues?

---

## What NOT to Do

- Do not ask the same 8 questions for every feature regardless of what the document says
- Do not ask generic questions like "Is the feature enabled?" without naming the specific toggle
- Do not skip a feature because it seems simple — simple features have the most overlooked gaps
- Do not create questions about things the document does not mention at all
- Do not ask hypothetical questions — every question must correspond to a real check

---

## Signs of a Good Question Set for a Feature

✓ Every question names something specific from the document (a screen, a field, a step)
✓ The set covers the feature's most likely failure first, least likely last
✓ Each question maps to one physical check an ops person can do right now
✓ The set would catch the real reason a client ticket was raised 80% of the time
✓ No two questions are asking the same thing in different words

---

## Signs of a Bad Question Set

✗ Questions could apply to any feature in any product (too generic)
✗ Questions repeat the same check with different wording
✗ Questions ask about things not mentioned in the document
✗ Questions are about what the user "thinks" rather than what they can verify
✗ The most obvious failure mode (missing step 1) is buried at question 9

---

## Lens 10 — Notification / Communication Delivery

Use if the document describes any outgoing messages — emails, SMS, WhatsApp, in-app alerts, or push notifications.

Ask yourself:
- Is there a sender identity that must be configured before messages can go out? (email domain, phone number, WABA account)
- Has the sender been verified or approved by the platform or the third-party carrier?
- Are there message templates that require prior approval before they can be sent?
- Could the message be going to spam, getting blocked by a carrier, or silently dropped?
- Is there a sending rate limit or daily cap that could throttle or halt delivery mid-campaign?
- Does the feature require an explicit opt-in or consent flag on the recipient record before it sends?
- Is there a difference between "message sent by the system" and "message delivered to the user"? Can ops distinguish between the two?

Why it matters: "The message was sent but the user didn't receive it" is one of the most frequent client tickets. Delivery failures are completely silent from the sender's side — the feature appears to have worked but the recipient never got anything.

---

## Lens 11 — State Machine / Lifecycle Transitions

Use if the document describes objects (leads, tickets, conversations, applications) that move through stages, statuses, or lifecycle states.

Ask yourself:
- Is the feature only available or triggered at a specific stage in the object's lifecycle?
- Can the object get stuck at a stage where the feature never fires?
- Is there an automation, rule, or trigger that must execute for the object to reach the state where the feature becomes available?
- Does the feature behave differently for objects created before the feature was configured vs after?
- If the feature is skipped at one stage, does it retroactively apply — or is the window permanently missed?

Why it matters: "It works for new leads but not for existing ones" or "it worked once but stopped mid-flow" are lifecycle lens problems. The feature is correctly configured but the record is in the wrong state for it to fire.

---

## Lens 12 — Caching / Propagation Delay

Use if the document describes settings, configurations, or content that gets published, deployed, or distributed to a live environment.

Ask yourself:
- Does a configuration change take time to propagate after being saved — seconds, minutes, or longer?
- Is there a CDN, cache layer, or background sync job between the config panel and the live system?
- Could the client be seeing a stale cached version even after a correct change was made?
- Does the system require a manual action after saving — like "republish", "sync", "push to live", or "clear cache" — before the change takes effect?
- Is the propagation status visible anywhere, or does the system give no feedback that the change is still in transit?

Why it matters: This is distinct from the Environment lens (which is about staging vs live). This is about the live system not yet reflecting a change that was correctly made. Ops teams waste hours concluding something is broken when it is actually just propagating.

---

## Lens 13 — Multi-Tenancy / Account Hierarchy

Use if the document describes a platform that serves multiple clients, sub-accounts, departments, branches, or child organisations under a parent.

Ask yourself:
- Is the feature configured at the parent account level or must it be configured separately per child account or department?
- Does enabling a setting at the parent automatically cascade to all children, or must each child be configured independently?
- Is the client or ops team testing from the correct account level — or from a parent account when they should be in a child, or vice versa?
- Does the feature behave differently depending on the account tier (enterprise, professional, starter, trial)?
- Can a sub-account override or conflict with a parent-level setting?

Why it matters: A feature configured correctly at the institution level may not apply to a specific department's account. The ops team checks the parent and sees everything is fine — but the issue is at the child level.

---

## Lens 14 — Data Format / Validation

Use if the document describes any data inputs — phone numbers, email addresses, dates, file uploads, structured fields, or ID values.

Ask yourself:
- Does the feature require data to be in a specific format to process correctly? (E.g. phone number with country code, date as DD/MM/YYYY, file as PDF not DOCX)
- Is malformed or incorrectly formatted data silently rejected — does the feature just skip invalid records without alerting anyone?
- Is there a character limit, file size cap, or restricted character set on any input field?
- Could data imported from a third-party source (CSV, CRM sync, API) arrive in a format that looks correct but fails validation silently?
- Does the feature behave differently for records with missing optional fields vs missing required fields?

Why it matters: This is distinct from the Data Prerequisites lens, which asks whether data exists. This lens asks whether data that exists is in the right shape. A lead with a phone number stored as "9876543210" instead of "+919876543210" can silently break an entire voice or WhatsApp campaign.

---

## Lens 15 — Concurrency / Conflict

Use if the document describes features where multiple users, sessions, agents, or automated processes could interact with the same record or resource simultaneously.

Ask yourself:
- What happens if two agents attempt to handle the same lead or conversation at the same time?
- Can a record be locked by one process in a way that blocks another from triggering the feature?
- Is there a conflict state if both an automation and a human agent trigger the same feature on the same record simultaneously?
- Does the feature enforce a "one active instance at a time" rule? What happens if that rule is violated?
- Does the feature behave correctly under load — when many records are processed at the same time?

Why it matters: "It worked in testing but breaks when multiple agents are online" is a concurrency problem. These issues are invisible in single-user testing and only surface in real operational conditions.

---

## Lens 16 — Audit Trail / Log Visibility

Use if the document describes any actions that should be tracked, recorded, or visible in a history, activity feed, or log.

Ask yourself:
- Is there a log, activity trail, or event history that ops can check to confirm the feature actually fired?
- Does the system record failed attempts separately from successful ones — or only log successes?
- Is the log accessible to the ops team directly, or does it require product/engineering access?
- Can ops confirm from the log whether the feature was triggered at all vs triggered but failed downstream?
- Is there a timestamp and actor recorded for each event — so ops can confirm when it happened and who or what triggered it?

Why it matters: Before concluding "the feature didn't work", ops must be able to confirm whether it fired or not. Without a log to check, ops cannot distinguish between "feature did not trigger" and "feature triggered but failed later in the flow." This lens is diagnostic, not configurational.

---

## Lens 17 — Fallback / Graceful Degradation

Use if the document describes features that have default states, fallback behaviours, or alternate flows when something is misconfigured or unavailable.

Ask yourself:
- What is the default behaviour of this feature when it is not configured — does it fail visibly with an error, or silently fall back to a generic state?
- Is there a fallback message, fallback agent, fallback flow, or placeholder that activates when the main feature cannot run?
- Could the client mistake fallback behaviour for correct feature operation — and never realise the actual feature is not running?
- If a dependency of this feature fails (e.g. AI model unavailable, quota exhausted), does the feature degrade gracefully or break entirely?
- Is there a way for ops to confirm whether the feature is running correctly vs running on its fallback mode?

Why it matters: A chatbot that falls back to "How can I help you?" when its AI configuration is missing looks functional to a client — but is running in a broken fallback state. Ops needs to know to check not just whether the feature is "on" but whether it is running correctly or on a degraded path.
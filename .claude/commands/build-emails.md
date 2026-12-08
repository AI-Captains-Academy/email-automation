# /build-emails -- Build a Complete Email System

Build an email marketing system for a client. Choose light mode (email audit snapshot + welcome sequence sample + cold email for prospecting) or full mode (complete email system -- all sequences, campaigns, templates, guides, and cover letter).

## Input: $ARGUMENTS

If no arguments provided, ask the user for:
1. **Client name**: The business or brand name
2. **Business URL**: Their website
3. **What they sell**: Products, services, or offer description
4. **Email platform**: Which platform they use, or "recommend one for me"
5. **List size** (optional): Approximate number of subscribers (or "unknown")
6. **Existing emails** (optional): Any existing email samples -- file paths, URLs, or "none"
7. **Primary goal**: lead nurturing / sales / relationship building / reactivation
8. **Mode**: Light or Full?
   - **Light**: Email audit snapshot + welcome sequence sample (3 emails) + cold email (~5 min, fewer tokens). Good for initial prospecting with the "sleeping asset" pitch.
   - **Full**: Complete email marketing system (~20-30 min). Good for closing $3,000-$7,000 email system builds.

## Context Rules (MANDATORY)

Follow the Context Engineering rules in CLAUDE.md:
- Do NOT read agent or skill files yourself
- Pass file PATHS to agents, not contents
- Agents write to disk directly
- You track status and file paths only

## Pipeline

### Phase 1: Input & Planning

1. Read `config/member-profile.md` for member branding and niche
   - **Check if profile is populated**: Look for non-empty values in "Your name", "Business name", and "Email" fields.
   - If the file is missing or blank: warn the user — "Your member profile is empty. The cover letter will have placeholder sign-off fields. Run `/setup` to fill it in, or continue and fill them manually later." Then ask: "Continue anyway?"
2. Collect client details (from $ARGUMENTS or by asking)
3. Create a URL-safe client slug from the client name (lowercase, hyphens, no special chars)
4. Create output directory structure:
   ```bash
   mkdir -p output/<client-slug>/research
   mkdir -p output/<client-slug>/strategy
   mkdir -p output/<client-slug>/sequences
   mkdir -p output/<client-slug>/campaigns
   mkdir -p output/<client-slug>/templates
   mkdir -p output/<client-slug>/guides
   mkdir -p output/<client-slug>/light
   mkdir -p output/<client-slug>/sales
   ```
5. Present a brief plan to the user:
   - Client: [name]
   - Business URL: [url]
   - What they sell: [description]
   - Email platform: [platform or "will recommend"]
   - List size: [size or "unknown"]
   - Primary goal: [goal]
   - Mode: [light / full]
   - Approach: [brief description, e.g., "sleeping asset pitch -- build welcome sequence sample"]
6. Wait for user approval before proceeding
7. Save the approved plan to `output/<client-slug>/plan.md`:
   ```markdown
   # Email Build Plan: [Client Name]

   - Client name: [name]
   - Client slug: [slug]
   - Business URL: [url]
   - What they sell: [description]
   - Email platform: [platform]
   - List size: [size]
   - Primary goal: [goal]
   - Mode: [light or full]
   - Existing email samples: [file paths or "none"]
   - Date: [today's date]
   ```

### Phase 2: Research (2 agents in parallel)

**Check for an earlier run**: Check if all three of these files exist from an earlier run for this client:
- `output/<client-slug>/research/business-brief.md`
- `output/<client-slug>/research/voice-profile.md`
- `output/<client-slug>/strategy/email-strategy.md`

If all three exist, ask the user: "I found research and strategy from an earlier run for this client. Reuse them, or redo them?"
- **Reuse**: skip Phase 2 and Phase 3. Go straight to the Mode Branch.
- **Redo**: continue below. The new files replace the old ones.

If any of the three is missing, continue below without asking.

**Before spawning**: Check if `config/voices/<client-slug>/voice-profile.md` exists. This is a pre-built voice profile from `/voice`.

8. Spawn **Business Researcher** and **Voice Profiler** in parallel:

Business Researcher:
```
Task tool:
  description: "Research client business and email presence"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Business Researcher for the Email Automation Rig.
    Read your full instructions at: .claude/agents/business-researcher.md

    ## Your Task
    Research the client's business, products/services, and current email marketing state.

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md

    ## Output Files (write these yourself)
    - output/<client-slug>/research/business-brief.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Voice Profiler (no existing profile):
```
Task tool:
  description: "Build client voice profile"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Voice Profiler for the Email Automation Rig.
    Read your full instructions at: .claude/agents/voice-profiler.md

    ## Your Task
    Build a voice profile from the client's website copy and any provided email samples.

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md

    ## Output Files (write these yourself)
    - output/<client-slug>/research/voice-profile.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Voice Profiler (existing profile found):
```
Task tool:
  description: "Refine client voice profile"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Voice Profiler for the Email Automation Rig.
    Read your full instructions at: .claude/agents/voice-profiler.md

    ## Your Task
    Refine the existing voice profile with current website content and any new samples.

    ## IMPORTANT: EXISTING PROFILE
    A pre-built voice profile exists at config/voices/<client-slug>/voice-profile.md.
    Read it first. Treat it as a high-confidence baseline and refine/confirm with
    current content. Do NOT rebuild from scratch.

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - Existing Profile (baseline): config/voices/<client-slug>/voice-profile.md

    ## Output Files (write these yourself)
    - output/<client-slug>/research/voice-profile.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

9. Verify both research files exist.
10. For any missing file: re-spawn with max_turns: 10, focused prompt, AND paths to completed files as additional input.

### Phase 3: Strategy

11. Spawn **Email Strategist**:

```
Task tool:
  description: "Design email marketing strategy"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Email Strategist for the Email Automation Rig.
    Read your full instructions at: .claude/agents/email-strategist.md

    ## Your Task
    Design a complete email marketing strategy including segmentation,
    sequence architecture, platform recommendation, and automation flow.

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md

    ## Output Files (write these yourself)
    - output/<client-slug>/strategy/email-strategy.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

12. Verify `strategy/email-strategy.md` exists.

### Mode Branch

- If `mode: light` -> **Phase L: Light Output**
- If `mode: full` -> **Phase 4**

---

### Phase 4: Sequence & Deliverable Writing (full mode only)

**Group A (2 parallel)** -- longest sequences, most turns needed:

13. Spawn **Sequence Writer** x2 in parallel:

Welcome Sequence:
```
Task tool:
  description: "Write welcome email sequence"
  subagent_type: "general-purpose"
  max_turns: 20
  prompt: |
    You are the Sequence Writer for the Email Automation Rig.
    Read your full instructions at: .claude/agents/sequence-writer.md

    ## Your Assignment
    Write the WELCOME SEQUENCE (5-7 emails).

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Email Strategy: output/<client-slug>/strategy/email-strategy.md

    ## Output Files (write these yourself)
    - output/<client-slug>/sequences/welcome-sequence.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Nurture Sequence:
```
Task tool:
  description: "Write nurture email sequence"
  subagent_type: "general-purpose"
  max_turns: 20
  prompt: |
    You are the Sequence Writer for the Email Automation Rig.
    Read your full instructions at: .claude/agents/sequence-writer.md

    ## Your Assignment
    Write the NURTURE SEQUENCE (8-12 emails).

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Email Strategy: output/<client-slug>/strategy/email-strategy.md

    ## Output Files (write these yourself)
    - output/<client-slug>/sequences/nurture-sequence.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

14. **Verify Group A files exist** (run `ls output/<client-slug>/sequences/` and confirm both files are present before proceeding). Recovery: re-spawn missing file with max_turns: 10, pass completed research files.

**Group B (3 parallel, after A)**:

15. Spawn **Sequence Writer** x3 in parallel:

Re-engagement Sequence:
```
Task tool:
  description: "Write re-engagement sequence"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Sequence Writer for the Email Automation Rig.
    Read your full instructions at: .claude/agents/sequence-writer.md

    ## Your Assignment
    Write the RE-ENGAGEMENT SEQUENCE (3-4 emails for inactive subscribers).

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Email Strategy: output/<client-slug>/strategy/email-strategy.md

    ## Output Files (write these yourself)
    - output/<client-slug>/sequences/re-engagement-sequence.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Launch Campaign:
```
Task tool:
  description: "Write launch campaign framework"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Sequence Writer for the Email Automation Rig.
    Read your full instructions at: .claude/agents/sequence-writer.md

    ## Your Assignment
    Write the LAUNCH CAMPAIGN FRAMEWORK (3-5 email arc for product/service launches).

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Email Strategy: output/<client-slug>/strategy/email-strategy.md

    ## Output Files (write these yourself)
    - output/<client-slug>/campaigns/launch-campaign.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Flash Sale Campaign:
```
Task tool:
  description: "Write flash sale campaign"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Sequence Writer for the Email Automation Rig.
    Read your full instructions at: .claude/agents/sequence-writer.md

    ## Your Assignment
    Write the FLASH SALE CAMPAIGN FRAMEWORK (3-5 email arc for time-limited offers).

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Email Strategy: output/<client-slug>/strategy/email-strategy.md

    ## Output Files (write these yourself)
    - output/<client-slug>/campaigns/flash-sale-campaign.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

16. **Verify Group B files exist** (run `ls output/<client-slug>/sequences/ output/<client-slug>/campaigns/` and confirm all 3 files are present before proceeding). Recovery: re-spawn missing file with max_turns: 10.

**Group C (3 parallel, after B)**:

17. Spawn **Sequence Writer** x3 in parallel:

Seasonal Campaign:
```
Task tool:
  description: "Write seasonal campaign framework"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Sequence Writer for the Email Automation Rig.
    Read your full instructions at: .claude/agents/sequence-writer.md

    ## Your Assignment
    Write the SEASONAL CAMPAIGN FRAMEWORK (3-5 email arc for seasonal/holiday promotions).

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Email Strategy: output/<client-slug>/strategy/email-strategy.md

    ## Output Files (write these yourself)
    - output/<client-slug>/campaigns/seasonal-campaign.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Newsletter Template:
```
Task tool:
  description: "Write newsletter template"
  subagent_type: "general-purpose"
  max_turns: 12
  prompt: |
    You are the Sequence Writer for the Email Automation Rig.
    Read your full instructions at: .claude/agents/sequence-writer.md

    ## Your Assignment
    Write the MONTHLY NEWSLETTER TEMPLATE (reusable structure the client fills in each month).

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Email Strategy: output/<client-slug>/strategy/email-strategy.md

    ## Output Files (write these yourself)
    - output/<client-slug>/templates/newsletter-template.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Subject Line Swipe File:
```
Task tool:
  description: "Write subject line swipe file"
  subagent_type: "general-purpose"
  max_turns: 12
  prompt: |
    You are the Sequence Writer for the Email Automation Rig.
    Read your full instructions at: .claude/agents/sequence-writer.md

    ## Your Assignment
    Write the SUBJECT LINE SWIPE FILE (30+ subject lines customized to this business,
    organized by type: curiosity, benefit, urgency, story, number, personal).

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Email Strategy: output/<client-slug>/strategy/email-strategy.md

    ## Output Files (write these yourself)
    - output/<client-slug>/templates/subject-line-swipe.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

18. **Verify Group C files exist** (run `ls output/<client-slug>/campaigns/ output/<client-slug>/templates/` and confirm all 3 files are present before proceeding). Recovery: re-spawn missing file with max_turns: 10.

**Group D (2 parallel, after C)**:

19. Spawn **Sequence Writer** x2 in parallel:

Segmentation Strategy:
```
Task tool:
  description: "Write segmentation strategy"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Sequence Writer for the Email Automation Rig.
    Read your full instructions at: .claude/agents/sequence-writer.md

    ## Your Assignment
    Write the SEGMENTATION STRATEGY (tags, segments, behavioral triggers, and
    automation logic specific to this business).

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Email Strategy: output/<client-slug>/strategy/email-strategy.md

    ## Output Files (write these yourself)
    - output/<client-slug>/guides/segmentation-strategy.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Platform Setup Guide:
```
Task tool:
  description: "Write platform setup guide"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Sequence Writer for the Email Automation Rig.
    Read your full instructions at: .claude/agents/sequence-writer.md

    ## Your Assignment
    Write the PLATFORM SETUP GUIDE (step-by-step instructions for configuring
    the automations and sequences in the client's email platform).

    ## IMPORTANT: For this assignment, also read:
    .claude/skills/platform-guides/SKILL.md

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Email Strategy: output/<client-slug>/strategy/email-strategy.md

    ## Output Files (write these yourself)
    - output/<client-slug>/guides/platform-setup-guide.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

20. **Verify Group D files exist** (run `ls output/<client-slug>/guides/` and confirm both files are present before proceeding). Recovery: re-spawn missing file with max_turns: 10.

---

### Phase 5: Cover Letter (full mode)

21. Spawn **Cover Letter Writer**:

```
Task tool:
  description: "Write cover letter"
  subagent_type: "general-purpose"
  max_turns: 10
  prompt: |
    You are the Cover Letter Writer for the Email Automation Rig.
    Read your full instructions at: .claude/agents/cover-letter-writer.md

    ## Your Task
    Write a personalized cover letter (full mode) from member to prospect.

    ## Input Files (read these yourself)
    - Member Profile: config/member-profile.md
    - Plan: output/<client-slug>/plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md
    - Email Strategy: output/<client-slug>/strategy/email-strategy.md

    ## Output Files (write these yourself)
    - output/<client-slug>/sales/cover-letter.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

22. Verify `sales/cover-letter.md` exists.

---

### Phase 6: Quality Gate (MANDATORY, full mode only)

23. Spawn **Quality Reviewer**:

```
Task tool:
  description: "Quality review all deliverables"
  subagent_type: "general-purpose"
  model: opus
  max_turns: 25
  prompt: |
    You are the Quality Reviewer for the Email Automation Rig.
    Read your full instructions at: .claude/agents/quality-reviewer.md

    ## Your Task
    Review all deliverables for quality, voice consistency, email best practices,
    sequence coherence, and completeness.

    ## Output Directory
    output/<client-slug>/

    ## Files to Review
    - output/<client-slug>/research/business-brief.md
    - output/<client-slug>/research/voice-profile.md
    - output/<client-slug>/strategy/email-strategy.md
    - output/<client-slug>/sequences/welcome-sequence.md
    - output/<client-slug>/sequences/nurture-sequence.md
    - output/<client-slug>/sequences/re-engagement-sequence.md
    - output/<client-slug>/campaigns/launch-campaign.md
    - output/<client-slug>/campaigns/flash-sale-campaign.md
    - output/<client-slug>/campaigns/seasonal-campaign.md
    - output/<client-slug>/templates/newsletter-template.md
    - output/<client-slug>/templates/subject-line-swipe.md
    - output/<client-slug>/guides/segmentation-strategy.md
    - output/<client-slug>/guides/platform-setup-guide.md
    - output/<client-slug>/sales/cover-letter.md

    ## Return Format
    Return ONLY your QAS review in this format:
    ## QAS REVIEW: APPROVED
    [One-line summary per file reviewed]

    OR

    ## QAS REVIEW: BLOCKED
    ### Issues (must fix before shipping)
    #### [File path]
    - Issue: [specific description]
    - Fix: [what needs to change]
    - Severity: [CRITICAL / IMPORTANT]
```

24. If APPROVED: proceed to Phase 7
25. If BLOCKED: identify which files have issues, re-spawn the relevant Sequence Writer(s) or Cover Letter Writer with the QAS feedback included in the prompt. Max 2 re-review iterations.

---

### Phase L: Light Output (light mode only)

Reached via Mode Branch after Phase 3. Research and strategy are preserved for full-mode upgrade.

**L1.** Spawn **Sequence Writer** for email audit snapshot:

```
Task tool:
  description: "Write email audit snapshot"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Sequence Writer for the Email Automation Rig (light mode).
    Read your full instructions at: .claude/agents/sequence-writer.md

    ## Your Assignment
    Write an EMAIL AUDIT SNAPSHOT for the prospect. This is a concise, scannable
    overview of their current email marketing state -- what they have, what's
    missing, and what they're leaving on the table.

    The snapshot should feel like you did your homework and already know their business.
    This is the proof-of-work document that goes with the welcome sequence sample.

    Structure:
    1. Current State (what email presence they have -- or don't)
    2. What's Missing (gaps: no welcome sequence, no nurture, no automation)
    3. The Opportunity (revenue/relationship framing -- be specific to their business)
    4. What a Full System Looks Like (brief overview of the 10-deliverable package)

    Keep it to 1 page. Scannable. No fluff.

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md
    - Email Strategy: output/<client-slug>/strategy/email-strategy.md

    ## Output Files (write these yourself)
    - output/<client-slug>/light/email-audit-snapshot.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

**L2.** Spawn **Sequence Writer** for welcome sequence sample:

```
Task tool:
  description: "Write welcome sequence sample"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Sequence Writer for the Email Automation Rig (light mode).
    Read your full instructions at: .claude/agents/sequence-writer.md

    ## Your Assignment
    Write the FIRST 3 EMAILS of a welcome sequence as a proof-of-work sample.
    This is NOT the full sequence -- just enough to show the prospect exactly
    what their subscribers should be receiving.

    These 3 emails are the hook that sells the full system. Make them incredibly
    specific to this business. A reader should think "this person knows us."

    Write: Day 0 (immediate), Day 1, Day 3.
    Each email needs: subject line, preview text, full body (100-200 words), CTA.

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Email Strategy: output/<client-slug>/strategy/email-strategy.md

    ## Output Files (write these yourself)
    - output/<client-slug>/light/welcome-sequence-sample.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

**L3.** Spawn **Cover Letter Writer** for cold email:

```
Task tool:
  description: "Write cold outreach email"
  subagent_type: "general-purpose"
  max_turns: 10
  prompt: |
    You are the Cover Letter Writer for the Email Automation Rig (light mode).
    Read your full instructions at: .claude/agents/cover-letter-writer.md

    ## Your Task
    Write a cold outreach email (150-250 words) with 3 subject lines.

    ## IMPORTANT: LIGHT MODE DIFFERENCES
    - Use the "sleeping asset" hook: "Your email list has [X] subscribers who
      haven't heard from you. Here's what they should be receiving."
    - Say "I took a look at your email setup" NOT "I built a complete email system"
    - Reference the 2 deliverables: email audit snapshot + welcome sequence sample (3 emails)
    - CTA: "Want to see the full system -- nurture flows, campaigns, newsletter
      templates, the works?"
    - Do NOT mention the full package counts

    ## Input Files (read these yourself)
    - Member Profile: config/member-profile.md
    - Plan: output/<client-slug>/plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md

    ## Output Files (write these yourself)
    - output/<client-slug>/sales/cold-email.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

**L4.** Verify all light mode files exist. Recovery: re-spawn any missing files with max_turns: 10.

**L5.** Generate `output/<client-slug>/README.md`:

```markdown
# [Client Name] -- Email Audit (Light Mode)

Generated by: [Member Name from member-profile.md]
Date: [today]

## Deliverables

| File | Description |
|------|-------------|
| `light/email-audit-snapshot.md` | Email marketing audit and opportunity overview |
| `light/welcome-sequence-sample.md` | Welcome sequence sample (3 emails) |
| `sales/cold-email.md` | Cold outreach email + 3 subject line options |

## Research (Preserved for Full Mode)

| File | Description |
|------|-------------|
| `research/business-brief.md` | Business and email presence analysis |
| `research/voice-profile.md` | Brand voice guidelines |
| `strategy/email-strategy.md` | Full email marketing strategy |

## Upgrade to Full Mode

Run `/build-emails` again in full mode, with the same client name, to generate the complete system:
- Welcome sequence (5-7 emails)
- Nurture sequence (8-12 emails)
- Re-engagement sequence
- 3 campaign frameworks
- Newsletter template
- Subject line swipe file (30+ lines)
- Segmentation strategy
- Platform setup guide
```

**L6.** Report results:

```
Light mode email build complete for [Client Name].

Deliverables:
- Email audit snapshot: output/<client-slug>/light/email-audit-snapshot.md
- Welcome sequence sample (3 emails): output/<client-slug>/light/welcome-sequence-sample.md
- Cold email: output/<client-slug>/sales/cold-email.md

Research preserved for full mode:
- Business brief, voice profile, and email strategy are saved

Next steps:
1. Review the welcome sequence sample -- are the emails specific to their business?
2. Send the cold email with the audit snapshot and sample attached
3. If they respond, run /build-emails in full mode, with the same client name, for the complete system
```

**L7.** STOP -- do NOT continue to Phase 4 or beyond.

---

### Phase 7: Output (full mode)

26. Verify all 14 deliverable files exist
27. Generate `output/<client-slug>/README.md`:

```markdown
# [Client Name] -- Email Marketing System

Generated by: [Member Name from member-profile.md]
Date: [today]
Platform: [email platform from plan]

## Sequences

| File | Description |
|------|-------------|
| `sequences/welcome-sequence.md` | Welcome sequence (5-7 emails, triggered on signup) |
| `sequences/nurture-sequence.md` | Nurture sequence (8-12 emails, builds trust + drives purchase) |
| `sequences/re-engagement-sequence.md` | Re-engagement sequence (3-4 emails for inactive subscribers) |

## Campaigns

| File | Description |
|------|-------------|
| `campaigns/launch-campaign.md` | Launch campaign framework (product/service launch) |
| `campaigns/flash-sale-campaign.md` | Flash sale campaign framework (time-limited offers) |
| `campaigns/seasonal-campaign.md` | Seasonal campaign framework (holidays/seasonal promos) |

## Templates

| File | Description |
|------|-------------|
| `templates/newsletter-template.md` | Monthly newsletter template (reusable, fillable) |
| `templates/subject-line-swipe.md` | Subject line swipe file (30+ lines, organized by type) |

## Guides

| File | Description |
|------|-------------|
| `guides/segmentation-strategy.md` | Segmentation strategy (tags, segments, behavioral triggers) |
| `guides/platform-setup-guide.md` | Platform setup guide (step-by-step for [platform]) |

## Research & Strategy

| File | Description |
|------|-------------|
| `research/business-brief.md` | Business analysis |
| `research/voice-profile.md` | Brand voice guidelines |
| `strategy/email-strategy.md` | Email marketing strategy |

## Outreach

| File | Description |
|------|-------------|
| `sales/cover-letter.md` | Cover letter + 3 subject line options |
```

28. Report results:

```
Full email system complete for [Client Name].

14 deliverables generated:
- 3 email sequences (welcome, nurture, re-engagement)
- 3 campaign frameworks (launch, flash sale, seasonal)
- 2 templates (newsletter, subject line swipe)
- 2 guides (segmentation, platform setup)
- Strategy + research
- Cover letter

Next steps:
1. Review the cover letter and customize the subject line choice
2. Send the cover letter with the welcome sequence as proof of work
3. When they say yes, deliver the full package and walk them through platform setup
```

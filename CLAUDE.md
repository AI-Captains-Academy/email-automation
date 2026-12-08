# Email Automation -- Complete Email Marketing System Rig

## What This Is

A multi-agent rig that builds a complete email marketing system for any business -- welcome sequences, nurture flows, promotional campaign frameworks, newsletter templates, re-engagement sequences, subject line swipe files, segmentation strategy, and platform setup guide. Runs in two modes:

- **Light mode**: Email audit snapshot + welcome sequence sample (first 3 emails) + cold email. Fewer tokens, produces proof-of-work for initial prospecting. Use the "sleeping asset" pitch: "Your list has [X] subscribers who haven't heard from you. Here's what they should be receiving."
- **Full mode**: Complete email marketing system -- welcome sequence, nurture flow, re-engagement sequence, 3 campaign frameworks, newsletter template, subject line swipe file, segmentation strategy, platform setup guide, and cover letter. Run when closing $3,000-$7,000 email system builds.

A member provides a business URL, their email platform (or "recommend one"), list size, and primary goal. The rig researches the business, builds a voice profile, designs the email strategy, then writes every sequence and guide.

Members use the output to close email setup engagements with the "sleeping asset" cold outreach motion: find businesses with email signup forms but no visible automation, build their system without asking, send them the welcome sequence sample.

## Quick Start

- `/setup` -- Configure your branding, niche, and service pricing (run once)
- `/voice` -- (Optional) Pre-build a voice profile for a client from their writing samples
- `/build-emails` -- Build an email system for a client (you'll choose light or full mode)

## The Agent Team

| Agent | Role | When to Use |
|-------|------|-------------|
| **Business Researcher** | Researches business, products/services, existing email presence, and current email marketing state | Phase 2 of /build-emails |
| **Voice Profiler** | Builds detailed voice profile from website copy, blog posts, and any provided email samples | Phase 2 of /build-emails (parallel with Business Researcher) |
| **Email Strategist** | Designs complete email architecture -- segmentation, sequence structures, platform recommendation, automation flow | Phase 3 of /build-emails |
| **Sequence Writer** | Writes a single sequence, campaign, template, or guide per spawn (spawned up to 10x for full mode) | Phase 4 of /build-emails |
| **Cover Letter Writer** | Writes personalized outreach email from member to prospect | Phase 5/L of /build-emails |
| **Quality Reviewer** | **GATE**: Validates all output for quality, voice consistency, sequence coherence, email best practices, completeness | Phase 6 of /build-emails (mandatory, full mode) |

## Context Engineering (CRITICAL)

### Rules for the Orchestrator (YOU)

1. **NEVER read skill files yourself.** Skills are for agents. They are at `.claude/skills/*/SKILL.md`.
2. **NEVER read agent definition files yourself.** Pass the agent file path in the Task prompt so the agent reads its own instructions. They are at `.claude/agents/*.md`.
3. **Pass file PATHS, not file CONTENTS** to agents. Tell the agent: "Read the file at `<path>`."
4. **Agents write directly to disk.** You do NOT receive generated content back.
5. **Track status, not content.** After an agent finishes, you need: (a) status, (b) file paths, (c) issues. NOT file contents.
6. **Quality Reviewer reads from disk.** Pass it the output directory path.
7. **For sequence generation, spawn ONE Sequence Writer per deliverable.** Each spawn writes one file.
8. **Use max_turns on Task calls.** Business Researcher: 15, Voice Profiler: 15, Email Strategist: 15, Sequence Writers (welcome/nurture): 20, Sequence Writers (all others): 15, Cover Letter Writer: 10, Quality Reviewer: 25.
9. **Recovery spawns include completed research.** When re-spawning a failed agent, pass paths to any already-completed files (e.g., business-brief.md) so the recovery spawn doesn't waste turns re-fetching.

### How to Spawn Agents (Context-Safe Pattern)

CORRECT -- agent reads its own files, writes to disk:
```
Task tool:
  subagent_type: "general-purpose"
  prompt: |
    You are the [Agent Name] for the Email Automation Rig.
    Read your full instructions at: .claude/agents/<agent>.md

    ## Your Task
    [Brief task description]

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - [Other inputs]: <path>

    ## Output Files (write these yourself)
    - <path-to-output>

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

WRONG -- orchestrator reads everything and pastes it in:
```
Read .claude/agents/<agent>.md          <- wastes orchestrator context
Read .claude/skills/<skill>/SKILL.md    <- wastes orchestrator context
Task tool with all that content pasted  <- doubled context usage
```

## Workflow: /build-emails

### Phase 1: Input & Planning (MANDATORY)
1. Read `config/member-profile.md` for member branding and niche. If it is missing or blank, warn the user and ask "Continue anyway?"
2. Collect: client name, business URL, what they sell, email platform, list size, any existing emails, primary goal
3. **Ask: "Light mode or full mode?"**
   - **Light**: Email audit snapshot + welcome sequence sample (3 emails) + cold email. Faster, fewer tokens. Good for initial prospecting.
   - **Full**: Complete email marketing system. Good for closing $3,000-$7,000 email system builds.
4. Create output directory: `output/<client-slug>/` with subdirs
5. Present plan, wait for user approval
6. Save plan to `output/<client-slug>/plan.md` (include `mode: light` or `mode: full`)

### Phase 2: Research (2 agents in parallel)
**Check for an earlier run first**: If `research/business-brief.md`, `research/voice-profile.md`, and `strategy/email-strategy.md` all exist for this client, ask "Reuse them, or redo them?" On reuse, skip Phases 2 and 3 and go to the Mode Branch.

7. **Check for existing voice profile**: Look for `config/voices/<client-slug>/voice-profile.md`. If it exists, pass it to Voice Profiler as a baseline.
8. Spawn **Business Researcher** (max_turns: 15) + **Voice Profiler** (max_turns: 15) in parallel
9. Verify `research/business-brief.md` and `research/voice-profile.md` exist
10. For any missing file: re-spawn with max_turns: 10, focused prompt, AND paths to completed research files

### Phase 3: Strategy
11. Spawn **Email Strategist** (max_turns: 15) -> `strategy/email-strategy.md`
12. Verify file exists

### Mode Branch (after Phase 3)
- If `mode: light` -> Phase L
- If `mode: full` -> Phase 4

### Phase 4: Sequence & Deliverable Writing (full mode only)

**Group A (2 parallel)** -- longest sequences first:
13. Spawn **Sequence Writer** x2: welcome-sequence (max_turns: 20) + nurture-sequence (max_turns: 20)
14. Verify Group A files exist

**Group B (3 parallel, after A)**:
15. Spawn **Sequence Writer** x3: re-engagement-sequence (max_turns: 15) + launch-campaign (max_turns: 15) + flash-sale-campaign (max_turns: 15)
16. Verify Group B files exist

**Group C (3 parallel, after B)**:
17. Spawn **Sequence Writer** x3: seasonal-campaign (max_turns: 15) + newsletter-template (max_turns: 12) + subject-line-swipe (max_turns: 12)
18. Verify Group C files exist

**Group D (2 parallel, after C)**:
19. Spawn **Sequence Writer** x2: segmentation-strategy (max_turns: 15) + platform-setup-guide (max_turns: 15)
20. Verify Group D files exist

### Phase 5: Cover Letter (full mode)
21. Spawn **Cover Letter Writer** (max_turns: 10) -> `sales/cover-letter.md`
22. Verify file exists

### Phase 6: Quality Gate (MANDATORY, full mode only)
23. Spawn **Quality Reviewer** (model: opus, max_turns: 25)
24. If APPROVED: proceed to Phase 7
25. If BLOCKED: re-spawn relevant agent(s) with QAS feedback, max 2 iterations

### Phase L: Light Output (light mode only)

Reached via Mode Branch after Phase 3. Research and strategy are preserved for full-mode upgrade.

L1. Spawn **Sequence Writer** (max_turns: 15) -> `light/email-audit-snapshot.md`
L2. Spawn **Sequence Writer** (max_turns: 15) -> `light/welcome-sequence-sample.md` (first 3 emails only)
L3. Spawn **Cover Letter Writer** (max_turns: 10) -> `sales/cold-email.md` (light mode differences)
L4. Generate `output/<client-slug>/README.md`, report results, STOP

### Phase 7: Output
26. Verify all files exist
27. Generate `output/<client-slug>/README.md`
28. Report results with next steps

## Quality Gate Checklist (Quality Reviewer Owns This)

### Voice Consistency
- [ ] All sequences sound like the same person
- [ ] Voice matches the voice profile
- [ ] No corporate drift in later emails of long sequences
- [ ] Vocabulary consistent across sequence types

### Sequence Quality
- [ ] Welcome: 5-7 emails, proper cadence, each has single purpose
- [ ] Nurture: 8-12 emails, value escalation arc
- [ ] Re-engagement: 3-4 emails, escalating urgency without desperation
- [ ] Each email has subject (40-60 chars), preview text, body, single CTA, send timing

### Campaign Quality
- [ ] 3 distinct frameworks, specific to client's products/services
- [ ] Proper urgency mechanics (not spammy)

### Template & Guide Quality
- [ ] Newsletter template has reusable sections and clear placeholders
- [ ] Subject line swipe has 30+ lines customized to this business
- [ ] Segmentation strategy has specific tags/triggers for THIS business
- [ ] Platform setup guide matches client's actual platform

### Cover Letter
- [ ] 150-250 words, 3 subject lines, no pricing, specific references, soft CTA

### Cross-Deliverable Consistency
- [ ] Sequence structures match email strategy document
- [ ] Segmentation tags consistent between strategy, sequences, and guide
- [ ] Platform setup covers automations described in strategy
- [ ] Client name spelled consistently everywhere

## Output Structure

```
output/<client-slug>/
  README.md
  plan.md
  research/
    business-brief.md
    voice-profile.md
  strategy/
    email-strategy.md
  sequences/
    welcome-sequence.md          (5-7 emails)
    nurture-sequence.md          (8-12 emails)
    re-engagement-sequence.md    (3-4 emails)
  campaigns/
    launch-campaign.md
    flash-sale-campaign.md
    seasonal-campaign.md
  templates/
    newsletter-template.md
    subject-line-swipe.md        (30+ subject lines)
  guides/
    segmentation-strategy.md
    platform-setup-guide.md
  sales/
    cover-letter.md
```

### Light Mode Output
```
output/<client-slug>/
  plan.md
  research/
    business-brief.md
    voice-profile.md
  strategy/
    email-strategy.md
  light/
    email-audit-snapshot.md
    welcome-sequence-sample.md   (3 emails only)
  sales/
    cold-email.md
```

## Skills (Domain Knowledge)

| Skill | Location | Used By |
|-------|----------|---------|
| Email Marketing | `.claude/skills/email-marketing/SKILL.md` | Business Researcher, Email Strategist, Sequence Writer |
| Email Copywriting | `.claude/skills/email-copywriting/SKILL.md` | Email Strategist, Sequence Writer |
| Voice Matching | `.claude/skills/voice-matching/SKILL.md` | Voice Profiler, Sequence Writer |
| Platform Guides | `.claude/skills/platform-guides/SKILL.md` | Email Strategist, Sequence Writer (platform-setup-guide spawn only) |
| Email Outreach | `.claude/skills/email-outreach/SKILL.md` | Cover Letter Writer |
| QAS Checklist | `.claude/skills/qas-checklist/SKILL.md` | Quality Reviewer (ONLY skill the QAS reads) |

## File Reference

| What | Where |
|------|-------|
| This file (orchestration hub) | `CLAUDE.md` |
| Settings | `.claude/settings.json` |
| Commands | `.claude/commands/build-emails.md`, `setup.md`, `voice.md` |
| Agents | `.claude/agents/business-researcher.md`, `voice-profiler.md`, `email-strategist.md`, `sequence-writer.md`, `cover-letter-writer.md`, `quality-reviewer.md` |
| Skills | `.claude/skills/email-marketing/`, `email-copywriting/`, `voice-matching/`, `platform-guides/`, `email-outreach/`, `qas-checklist/` |
| Member config | `config/member-profile.md` |
| Saved voice profiles | `config/voices/<client-slug>/voice-profile.md` |
| Output | `output/<client-slug>/` |

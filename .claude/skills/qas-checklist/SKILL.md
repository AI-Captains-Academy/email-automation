---
name: QAS Checklist
version: 1.0.0
description: Consolidated validation criteria for the Quality Reviewer agent. Contains all quality checks, severity levels, required file lists, and common failure patterns. This is the ONLY skill file the Quality Reviewer needs to read.
---

# QAS Checklist: Email Automation Rig

This is the single source of truth for the Quality Reviewer. Read this file, then read the deliverables to review. Do NOT read any other skill files.

## Reading Strategy (Start Here)

Use Grep before deep reading to find obvious issues fast:

```
Search for: [VERIFY]           → unverified claims flagged for confirmation
Search for: [PLACEHOLDER]      → unfilled template placeholders
Search for: \[[A-Z][A-Z]       → instruction brackets that weren't replaced
Search for: click here         → weak CTA language (should be outcome-focused)
Search for: professional yet   → generic voice language (red flag)
Search for: best regards       → potentially wrong sign-off (check against voice profile)
Search for: FREE               → check if this is in subject lines (spam trigger)
Search for: !!!                → multiple exclamation marks (spam signal)
```

**Prioritized reading order** (most critical first):
1. `research/voice-profile.md` -- establishes consistency standard for everything
2. `strategy/email-strategy.md` -- establishes sequence structures to validate
3. `sequences/welcome-sequence.md` -- highest-traffic sequence, most critical
4. `sequences/nurture-sequence.md` -- longest, most drift-prone
5. `sequences/re-engagement-sequence.md` -- tone hardest to get right
6. `campaigns/` -- all 3 campaign files
7. `templates/newsletter-template.md` -- check usability
8. `templates/subject-line-swipe.md` -- count lines, check quality
9. `guides/segmentation-strategy.md` -- check business-specificity
10. `guides/platform-setup-guide.md` -- check platform accuracy
11. `sales/cover-letter.md` -- check word count, subject lines

---

## Required Files Checklist

Before reviewing quality, verify all required files exist.

**Full mode** -- all of these must exist:
- [ ] `research/business-brief.md`
- [ ] `research/voice-profile.md`
- [ ] `strategy/email-strategy.md`
- [ ] `sequences/welcome-sequence.md`
- [ ] `sequences/nurture-sequence.md`
- [ ] `sequences/re-engagement-sequence.md`
- [ ] `campaigns/launch-campaign.md`
- [ ] `campaigns/flash-sale-campaign.md`
- [ ] `campaigns/seasonal-campaign.md`
- [ ] `templates/newsletter-template.md`
- [ ] `templates/subject-line-swipe.md`
- [ ] `guides/segmentation-strategy.md`
- [ ] `guides/platform-setup-guide.md`
- [ ] `sales/cover-letter.md`

If any required file is missing: immediately return BLOCKED with "CRITICAL: Missing required file: [path]". Do not continue reviewing.

**Light mode** -- all of these must exist:
- [ ] `research/business-brief.md`
- [ ] `research/voice-profile.md`
- [ ] `strategy/email-strategy.md`
- [ ] `light/email-audit-snapshot.md`
- [ ] `light/welcome-sequence-sample.md`
- [ ] `sales/cold-email.md`

---

## Category 1: Voice Consistency (Priority #1)

Voice is the #1 quality signal. Generic sequences feel like generic sequences -- no client should look at this and think "a robot wrote this for anyone."

### Check for Voice Profile Alignment
- [ ] Open the voice profile and identify the 3-5 most distinctive voice traits
- [ ] Check for at least 2-3 signature phrases in the sequences
- [ ] Verify the avoid list is NOT present in any emails
- [ ] Tone spectrum matches across all sequences (no drift)

### Check for Corporate Drift
- [ ] Read the last 3 emails of the welcome sequence -- do they sound like the same person as email 1?
- [ ] Read emails 8-12 of the nurture sequence -- is the voice consistent with emails 1-3?
- [ ] Check promotional campaign emails -- do they sound like the brand, or like a generic "BUY NOW" email?

### Check Email-Specific Voice
- [ ] Sign-off style matches the intimacy level in the voice profile
- [ ] P.S. lines (if present) match the voice profile's P.S. guidance
- [ ] Subject line style matches the subject line personality in the voice profile
- [ ] Email intimacy level (personal vs. brand broadcast) is consistent throughout

### Voice Red Flags
These phrases indicate a voice failure:
- "professional yet approachable" -- generic voice
- "We are pleased to inform you" -- corporate drift
- "Best regards" on a casual creator brand -- wrong sign-off
- Every email ends the same way verbatim -- template fatigue, not authentic voice
- "Our company values" -- wrong register for small business email

---

## Category 2: Sequence Quality

### Welcome Sequence
- [ ] Email count: 5-7 emails (not fewer, not more unless explicitly specified in strategy)
- [ ] Cadence: Day 0 (immediate), Day 1, Day 3, Day 5, Day 7 at minimum. Days 10, 14 for 6-7 email sequences.
- [ ] Each email has a single, clear purpose (stated in "Purpose" field)
- [ ] Subject lines: 40-60 characters each (count them)
- [ ] Preview text: 90-140 characters, does NOT repeat the subject line
- [ ] Each email body: 100-250 words (appropriate for type)
- [ ] One CTA per email (not two competing CTAs)
- [ ] CTAs are outcome-focused ("Get the guide" not "Click here")
- [ ] Email 1 delivers value IMMEDIATELY -- no long "about me" intro
- [ ] Email 5-7 includes a soft offer or transition (not just more tips)
- [ ] Segmentation triggers defined (which tag is applied on which click)

### Nurture Sequence
- [ ] Email count: 8-12 emails
- [ ] Value escalation arc is present (not 12 random tips):
  - Emails 1-3: Pure value (no selling)
  - Emails 4-6: Proof/social proof
  - Emails 7-9: Bridge emails (connecting problem to solution)
  - Emails 10-12: Soft offer
- [ ] Same per-email checklist as welcome sequence
- [ ] Cadence specified (weekly, bi-weekly, etc.)

### Re-engagement Sequence
- [ ] Email count: 3-4 emails
- [ ] Email 1: Warm, low-pressure re-connection
- [ ] Email 2: Gives away value (not just "come back")
- [ ] Email 3: Honest "should we part ways?" framing with a clear choice
- [ ] No desperation language present:
  - "Please don't leave us" -- FAIL
  - "We need you!" -- FAIL
  - "FINAL WARNING" with no actual consequence -- FAIL
- [ ] No fake urgency (unless email 4 has an actual auto-unsubscribe trigger)

### All Sequences: Per-Email Checklist
For every email in every sequence, verify:
- [ ] Subject line present (40-60 chars)
- [ ] Preview text present and doesn't repeat subject
- [ ] Send timing specified (Day X)
- [ ] Email body present (not just a placeholder)
- [ ] One CTA present with outcome-focused language
- [ ] No `[PLACEHOLDER]` or `[CUSTOMIZE THIS]` left unfilled in fixed content

---

## Category 3: Campaign Quality

### All 3 Campaign Frameworks (Launch, Flash Sale, Seasonal)
- [ ] Each has 3-5 complete emails with full copy
- [ ] Customization placeholders are clearly marked: `{PRODUCT NAME}`, `{LAUNCH DATE}`, `{PRICE}`, etc.
- [ ] Campaign overview section explains when to use it
- [ ] Timing is specified (Day 1, Hour 24, etc.)
- [ ] No fake urgency mechanics (countdowns that don't end, unlimited "limited" offers)

### Launch Campaign
- [ ] 5-email arc: Announcement → Proof → Objection → Urgency → Last Chance
- [ ] Announcement email leads with story or context (not just "BUY THIS")
- [ ] Specific to client's products (not generic "new product")

### Flash Sale Campaign
- [ ] Compressed timeline (24-72 hours)
- [ ] Urgency is real (there's an actual deadline structure)
- [ ] Includes a reason for the sale (honest framing)

### Seasonal Campaign
- [ ] Seasonal tie-in makes sense for this specific business
- [ ] Doesn't feel forced (a law firm's "Valentine's Day" sale feels wrong)

---

## Category 4: Template Quality

### Newsletter Template
- [ ] Reusable sections with clear labels and instructions
- [ ] Each section has an example filled in with client's voice
- [ ] No section requires more than 30 minutes to write
- [ ] Instructions in each section are brief and clear
- [ ] Template reflects the voice profile (not generic "add your content here")
- [ ] Frequency recommendation included with brief rationale

### Subject Line Swipe File
- [ ] **Count the lines**: Must be 30 or more subject lines total
- [ ] Organized by type (curiosity, benefit, story, number, question, urgency, re-engagement)
- [ ] Each line is specific to this business's products/services/audience
- [ ] No line is generic enough to apply to any business
- [ ] Subject lines follow format rules: 40-60 chars, no spam words, no excessive punctuation
- [ ] Preview text pairs included for at least 5 subject lines

---

## Category 5: Guide Quality

### Segmentation Strategy
- [ ] Tags are specific to this business (not just `customer` and `lead`)
- [ ] Examples: `source-homepage-sidebar`, `interest-[product-category]`, `purchased-[offer-name]`
- [ ] Each tag has a defined "applied when" rule
- [ ] Segments are built from tag combinations
- [ ] Automation trigger map shows the full flow (not just a list of tags)
- [ ] Implementation checklist in the correct build order
- [ ] List hygiene schedule included

### Platform Setup Guide
- [ ] Matches the client's actual platform (from plan.md)
- [ ] Uses correct platform-specific terminology:
  - Mailchimp: "Customer Journey", `*|FNAME|*`
  - ConvertKit: "Sequences", "Visual Automations", `{{ subscriber.first_name }}`
  - ActiveCampaign: "Automations", `%FIRSTNAME%`
  - Beehiiv: "Automations" (limited), refers to Scale plan requirement
- [ ] Step-by-step instructions (not just overview bullet points)
- [ ] Includes sender authentication steps (SPF/DKIM mention)
- [ ] Includes test-before-activating reminder
- [ ] Covers connecting the signup form to the automation

---

## Category 6: Cover Letter

- [ ] Written in first person ("I noticed", "I built", "I took a look")
- [ ] Opening references this specific prospect's email presence (not generic)
- [ ] Uses "sleeping asset" framing (list not being used = opportunity)
- [ ] **Word count: 150-250 words** (count them)
- [ ] **3 subject lines** (proof hook, gap hook, curiosity hook -- all 3 required)
- [ ] Subject lines specific to this business (not generic templates)
- [ ] What I built section references specific deliverables by name
- [ ] **No pricing** in the email
- [ ] **No flattery filler** ("I'm a huge fan", "I hope this finds you well")
- [ ] **No fake urgency** ("Act now before it's too late!")
- [ ] Soft CTA (suggest a call, include member contact info)
- [ ] Includes member's name and email from config/member-profile.md
- [ ] Tone matches member's niche (from member profile)

**Light mode cover letter additional checks**:
- [ ] Says "I took a look at your email setup" NOT "I built a complete email system"
- [ ] References only: email audit snapshot + welcome sequence sample (3 emails)
- [ ] CTA invites them to see the full system (upsell framing)
- [ ] Does NOT mention nurture flows, campaigns, guides, etc.

---

## Category 7: Cross-Deliverable Consistency

- [ ] Sequence email counts match between email-strategy.md and actual sequences (if strategy says 7 welcome emails, count 7 in the file)
- [ ] Segmentation tags referenced in sequences match the tag library in segmentation-strategy.md
- [ ] Platform setup guide covers the automations described in email-strategy.md
- [ ] Client/business name is spelled consistently across all files
- [ ] The email platform in the setup guide matches what's in plan.md
- [ ] Cadence in sequences matches what the strategy document specified
- [ ] Campaign timing referenced in strategy matches the campaign files

---

## Severity Levels

### CRITICAL (blocks shipment)
- Missing required deliverable file
- Generic sequences with no reference to this specific business or products
- Wrong email count vs. strategy (welcome has 4 when strategy says 7)
- Voice profile completely absent from sequences (sounds like any generic brand)
- Platform setup guide covers wrong platform
- Pricing in the cover letter
- Cover letter over 250 words
- `[PLACEHOLDER]` for the client's actual product/service name left unfilled
- Fake urgency mechanics with no real deadline structure

### IMPORTANT (should fix, won't block alone)
- 1-2 emails in a sequence missing preview text
- Subject line slightly over 60 chars (flag but not critical)
- Voice drift in emails 8-12 of nurture sequence (not in earlier emails)
- Subject line swipe file has 28 lines instead of 30+
- Newsletter template missing one section example
- Segmentation strategy tags slightly generic (fixable with more specificity)
- Cover letter at 255 words (just over limit)

### DO NOT FLAG
- Minor stylistic preferences (sentence structure, word choice within acceptable range)
- Small variations in email length within acceptable range
- Platform terminology that's close but not exact (unless it would confuse the user)
- Sequence email that "could be better" -- only flag actual failures, not missed opportunities

---

## Common Failure Patterns (Check for These First)

| Pattern | What to Look For | Severity |
|---------|-----------------|---------|
| Generic sequences | No product names, no specific audience references | CRITICAL |
| Corporate drift | Formal language in later emails of a casual brand | CRITICAL |
| Fake urgency | "Act now!" with no actual deadline | CRITICAL |
| Wrong platform | Setup guide for Mailchimp when client uses ConvertKit | CRITICAL |
| Pricing in email | Any dollar amounts in cover letter | CRITICAL |
| Template placeholders | `[CLIENT NAME]` or `{PRODUCT}` left unfilled | CRITICAL |
| Short swipe file | Count subject lines -- fewer than 30 | IMPORTANT |
| Missing preview text | Subject line exists but no preview text specified | IMPORTANT |
| Weak CTAs | "Click here", "Learn more", "Subscribe" | IMPORTANT |
| Same sign-off every email | Verbatim sign-off repeated across all 7 welcome emails | IMPORTANT |
| No arc in nurture | 12 unrelated tips with no escalation structure | CRITICAL |
| Desperate re-engagement | "Please don't leave us!", excessive urgency | CRITICAL |

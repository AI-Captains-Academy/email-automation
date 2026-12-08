# Email Automation Rig

**One-Liner:** Set up a complete email marketing system for any business -- welcome sequences, nurture flows, promo campaigns, and newsletter templates -- all in their voice.

## The Client Problem

Most businesses collect email addresses and do absolutely nothing with them. They have a Mailchimp or ConvertKit account with 500 to 5,000 subscribers sitting there, uncontacted. Maybe they send a holiday sale email once a year. The few that do send emails write them from scratch every time -- no templates, no sequences, no automation.

Email is still the highest-ROI marketing channel ($36-42 per $1 spent). But only if you actually send the emails.

## The Sales Motion

**The "sleeping asset" pitch**: Find businesses with email signup forms but no visible automation. Build their welcome sequence without asking. Send it to them: "Your email list has [X] subscribers who haven't heard from you. Here's what they should be receiving."

They see their own words in a professional welcome sequence they didn't have to write. The value is immediate and obvious.

## Requirements

- [Claude Code](https://code.claude.com/docs/en/setup) CLI installed and configured
- [Git](https://git-scm.com/downloads), to copy the rig

## Quick Start

Copy the rig and open it in Claude Code:

```bash
git clone https://github.com/AI-Captains-Academy/email-automation.git
cd email-automation
claude
```

Then:

```
/setup       -- Configure your branding, niche, and service pricing (run once)
/voice       -- (Optional) Pre-build a voice profile from writing samples
/build-emails -- Build an email system (choose light or full mode)
```

## What It Produces

**Light mode** (prospecting):
- Email audit snapshot -- their current email state + what they're missing
- Welcome sequence sample -- first 3 emails as proof of work
- Cold email -- "sleeping asset" outreach with 3 subject line options

**Full mode** (closing the deal):
- Welcome sequence (5-7 emails)
- Nurture sequence (8-12 emails)
- Re-engagement sequence (3-4 emails)
- Launch campaign framework
- Flash sale campaign framework
- Seasonal campaign framework
- Monthly newsletter template
- Subject line swipe file (30+ lines)
- Segmentation strategy
- Platform setup guide (Mailchimp / ConvertKit / ActiveCampaign / Beehiiv)
- Cover letter with 3 subject lines

## Input Required

- Business URL
- What they sell
- Email platform (or "recommend one for me")
- List size (approximate, or "unknown")
- Primary goal (lead nurturing / sales / relationship building / reactivation)
- Any existing email samples (optional)

## Revenue Model

| Service | Price Range | Type |
|---------|-------------|------|
| Welcome sequence only | $1,000 - $2,000 | One-time |
| Full email system setup | $3,000 - $5,000 | One-time |
| Email system + platform config | $4,000 - $7,000 | One-time |
| Monthly email management | $1,000 - $2,500/mo | Retainer |
| Monthly management + list growth | $2,000 - $4,000/mo | Retainer |

## Files

```
email-automation/
  CLAUDE.md                     -- Orchestration hub
  README.md                     -- This file
  .claude/
    settings.json               -- Pre-configured permissions
    commands/
      setup.md                  -- /setup wizard
      voice.md                  -- /voice command
      build-emails.md           -- /build-emails main workflow
    agents/
      business-researcher.md    -- Researches business + email presence
      voice-profiler.md         -- Builds voice profile
      email-strategist.md       -- Designs email architecture
      sequence-writer.md        -- Writes sequences/campaigns/guides (spawned 10x)
      cover-letter-writer.md    -- Writes outreach email
      quality-reviewer.md       -- Quality gate (APPROVED/BLOCKED)
    skills/
      email-marketing/          -- Sequences, automation, segmentation methodology
      email-copywriting/        -- Subject lines, CTAs, persuasion frameworks
      voice-matching/           -- Voice analysis and replication
      platform-guides/          -- Mailchimp, ConvertKit, ActiveCampaign, Beehiiv
      email-outreach/           -- Sleeping asset sales motion, cold email framework
      qas-checklist/            -- Quality review criteria (QAS only)
  config/
    member-profile.md           -- Your branding, niche, and service pricing (made by /setup)
    voices/                     -- Saved voice profiles per client
  output/                       -- Client project outputs
```

## Credits

Inspired by the [safe-agentic-workflow](https://github.com/bybren-llc/safe-agentic-workflow) pattern by Bybren LLC.

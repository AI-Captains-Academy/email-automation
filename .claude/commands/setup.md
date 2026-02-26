# /setup -- Member Customization Wizard

Walk the member through configuring their Email Automation instance. Fills out `config/member-profile.md` with their business details, branding, and preferences.

## Input: $ARGUMENTS

No arguments expected. This is an interactive wizard.

## Context Rules (MANDATORY)

Follow the Context Engineering rules in CLAUDE.md:
- This command runs directly (no agent spawning needed)
- Write the completed profile to `config/member-profile.md`

## Pipeline

### Step 1: Welcome

Tell the member:

```
Welcome to Email Automation setup.

I'll ask you a few questions to configure your branding and preferences.
This only needs to be done once -- your settings will be used for every
email system you build.
```

### Step 2: Collect Information

Ask the member for the following information. Collect in this order:

**Your Business**
1. What's your business or agency name?
2. What's your name?
3. What's your website URL?
4. What's your contact email?

**Your Niche**
5. What industry do you primarily serve? (e.g., coaches, SaaS, e-commerce, creators, local service businesses, general)
6. What terms do your prospects use? (niche-specific language)
7. What are the common pain points in this niche around email marketing?

**Your Service Packaging**
8. What do you charge for a welcome sequence only? (e.g., $1,500)
9. What do you charge for a full email system setup? (e.g., $4,500)
10. What do you charge for monthly email management? (e.g., $2,000/mo)

**Deliverable Branding**
11. What should the deliverable header say? (e.g., "Email System by [Name] | [Business]")
12. What should the footer say? (e.g., "Questions? Email me at [email]")

**Preferences**
13. What email platform do you usually recommend to clients? (Mailchimp / ConvertKit / ActiveCampaign / Beehiiv / auto-recommend based on client needs)
14. Include segmentation strategy by default? (yes / no)
15. Include platform setup guide by default? (yes / no)

### Step 3: Write Profile

Write the completed profile to `config/member-profile.md`:

```markdown
# Member Profile

## Your Business
- Business name: [answer]
- Your name: [answer]
- Website: [answer]
- Email: [answer]

## Your Niche
- Target industry: [answer]
- Niche-specific language: [answer]
- Common pain points in this niche: [answer]

## Your Service Packaging
- Welcome sequence only (one-time): [answer]
- Full email system setup (one-time): [answer]
- Monthly email management retainer: [answer]

## Deliverable Branding
- Report header: [answer]
- Footer: [answer]

## Preferences
- Default email platform: [answer]
- Include segmentation strategy: [answer]
- Include platform setup guide: [answer]
```

### Step 4: Confirm

Tell the member:

```
Setup complete. Your profile is saved at config/member-profile.md.

You can edit it anytime. Next steps:

  /build-emails  -- Build an email system for a client
  /voice         -- (Optional) Pre-build a voice profile for a client
                    by analyzing their website copy or writing samples.
                    This gives /build-emails a head start on matching
                    their voice.

Note: Tool permissions are pre-configured in .claude/settings.local.json.
You won't need to approve individual tool calls during email builds.
```

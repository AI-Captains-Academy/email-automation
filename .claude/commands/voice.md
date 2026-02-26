# /voice -- Standalone Voice Profile Builder

Build a voice profile for a client from their writing samples, website copy, or existing emails. Saves the profile to `config/voices/<client-slug>/voice-profile.md` so `/build-emails` can use it as a baseline on the first run.

This command is optional. If you skip it, `/build-emails` will build the voice profile from the client's website and any emails provided.

## Input: $ARGUMENTS

If no arguments provided, ask the user for:
1. **Client name**: The business or brand name
2. **Content sources**: Website URL + any blog/email URLs, or a file path to existing email samples

## Context Rules (MANDATORY)

Follow the Context Engineering rules in CLAUDE.md:
- Do NOT read agent or skill files yourself
- Pass file PATHS to agents, not contents
- Agents write to disk directly
- You track status and file paths only

## Pipeline

### Step 1: Input Collection

1. If no $ARGUMENTS, ask the user:
   - "Client name?"
   - "Content sources? (website URL, blog posts, any existing email samples -- paste URLs or file paths)"
2. Create a URL-safe client slug from the client name (lowercase, hyphens, no special chars)

### Step 2: Create Directory

```bash
mkdir -p config/voices/<client-slug>
```

### Step 3: Save Sources

If the user provided existing email samples as raw text, save them to a temporary file:
```bash
# Save pasted content to a temp file
echo "[content]" > config/voices/<client-slug>/raw-samples.md
```

### Step 4: Spawn Voice Profiler

```
Task tool:
  description: "Build client voice profile"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Voice Profiler for the Email Automation Rig.
    Read your full instructions at: .claude/agents/voice-profiler.md

    ## Your Task
    Build a voice profile for this client from their writing samples and website.
    This is a standalone run -- there is no existing profile to merge with.

    ## Client Details
    - Client name: <client-name>
    - Client slug: <client-slug>
    - Content sources: <list of URLs or file paths provided by user>

    ## Input Files (read these yourself, if they exist)
    - Raw samples: config/voices/<client-slug>/raw-samples.md (if present)

    ## Output Files (write these yourself)
    - config/voices/<client-slug>/voice-profile.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

### Step 5: Verify and Report

1. Check that `config/voices/<client-slug>/voice-profile.md` exists and has content
2. If missing: re-spawn Voice Profiler with max_turns: 10 and a more focused prompt

Report to user:
```
Voice profile built for [Client Name].

Saved to: config/voices/<client-slug>/voice-profile.md

When you run /build-emails for this client, the Voice Profiler will use
this profile as a baseline instead of building from scratch.
```

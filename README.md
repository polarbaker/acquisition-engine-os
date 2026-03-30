# Acquisition Engine OS

AI Operating System for AI-native lower middle market deal sourcing — 4 agents that handle off-market discovery, lead qualification, personalized outreach, and experiment validation.

## What's Inside

| Agent | What It Does |
|-------|-------------|
| **@deal-scanner** | Scans for businesses with succession signals using public data (Google Maps, LinkedIn, demographics) |
| **@lead-qualifier** | Scores businesses against 8 acquisition criteria, produces qualification reports |
| **@outreach-engine** | Generates personalized cold outreach based on deep enrichment briefs |
| **@experiment-lab** | Designs and tracks the 4 validation experiments using SFE methodology |

## Setup (~10 min)

```bash
git clone https://github.com/polarbaker/acquisition-engine-os.git
cd acquisition-engine-os
npx -y google-workspace-mcp serve
claude
```

Then try: `@experiment-lab Set up Experiment 1: Qualification Scoring Accuracy`

## File Structure
```
acquisition-engine-os/
├── CLAUDE.md
├── .mcp.json
├── README.md
└── .claude/skills/
    ├── deal-scanner/SKILL.md
    ├── lead-qualifier/SKILL.md
    ├── outreach-engine/SKILL.md
    └── experiment-lab/SKILL.md
```

## Privacy
Everything runs locally. Google Workspace data stays in your account. All outreach requires operator approval before sending.

---
Built by Gold Star AI — SFE HBS 1257

# skills

A collection of Claude Code skills I've built for my own workflow.

Skills are reusable instructions that Claude Code follows to produce consistent, high-quality output for specific tasks — without me having to re-explain things every session.

---

## Skills

### `app-mockup.skill`

Generates an interactive device mockup for any app project.

- **Phone frame** for mobile apps (React Native, Expo, Flutter)
- **Mac browser window** for web or desktop apps
- Reads the app's existing design tokens (colors, fonts, spacing) automatically
- Builds 4–6 realistic mock screens with dummy data matching the real UI
- Tap/click to advance screens, dot indicators to jump directly
- Outputs a reusable `AppMockup` component + a separate screens file
- Scales responsively on any screen size

**Trigger phrases:**
- "Create a mockup for [app]"
- "Show what this app looks like"
- "Build a phone preview for this project"
- "Add a browser mockup to the project page"

---

## How to install a skill

In Claude Code, drag and drop the `.skill` file into the chat, or run:

```bash
/install-skill path/to/skill-name.skill
```

---

## How to use after installing

Just describe what you want naturally. Claude Code reads the skill automatically when the task matches.

---

## Stack these skills are designed for

- Next.js + TypeScript + Tailwind (portfolio / web projects)
- React Native + Expo (mobile projects)
- n8n (automation workflows)

---

*Built by Mohammed Jamal · simojamal.com*

<div align="center">

# 🎓 Communication & Marketing Skills for Claude

**Five open-source skills that turn Claude into a communication, marketing and creative-direction partner.**

From a client brief to a finished poster: strategy, web marketing, social media, graphic design and advertising creation, each one packaged as a reusable [Claude skill](https://docs.claude.com).

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Skills](https://img.shields.io/badge/skills-5-blue)
![Language](https://img.shields.io/badge/language-English-brightgreen)
![Works with](https://img.shields.io/badge/works%20with-Claude.ai%20%7C%20Claude%20Code-orange)

</div>

---

## ✨ What is this?

A **skill** is a folder of instructions that Claude loads only when a task calls for it. Each skill here captures a **proven method** (the steps, the tests, the pitfalls and the formats) so Claude follows a real professional workflow instead of improvising.

They were built from the coursework of a communication and advertising bachelor's programme, with the **projects set aside** and only the **reusable procedures** kept. Use them on any brief, any brand, any client.

## 🧰 The five skills

| Skill | Use it when you need to… | Covers |
|---|---|---|
| 🧭 [`communication-strategy`](skills/communication-strategy) | Turn a brief into a defensible recommendation | Brief reading, audit ("so what?"), crossed SWOT, problem statement, objectives, core target, FCB grid, SMART KPIs, insight, creative brief, concept, POEM media strategy, schedule, budget |
| 📈 [`digital-marketing`](skills/digital-marketing) | Plan and optimise a website or e-shop | Digital marketing plan, competitor study and benchmark, personas, SEO, SEA (Google Ads), acquisition levers, landing pages, homepage, checkout funnel, KPIs |
| 📱 [`social-media`](skills/social-media) | Build a social or influence strategy | Platform choice and algorithms, star content format, hooks, editorial calendar, newsjacking, influencer selection, collaboration types, French influencer law, AI labelling, community management |
| 🎨 [`graphic-design`](skills/graphic-design) | Design, critique or fix a visual | Typography (Thibaudeau and Vox-Atypi), 11 composition principles, colour harmonies, WCAG accessibility, DTP pipeline, print preparation, case studies |
| 💡 [`advertising-creation`](skills/advertising-creation) | Create a brand and its poster campaign | Brand name → baseline → moodboard → logo → A4 posters, always 3 proposals per step with a justification, plus 13 creative mechanisms from reference ads |

## 🚀 Quick start

### In Claude.ai or the Claude apps

1. Zip a skill folder (for example `skills/communication-strategy`) so that `SKILL.md` sits inside it.
2. Open **Settings → Capabilities → Skills** and upload the zip.
3. Ask Claude something that matches the skill, and it loads automatically.

### In Claude Code

```bash
git clone https://github.com/BenjaminHeraudeau/claude-communication-skills.git
mkdir -p ~/.claude/skills
cp -r claude-communication-skills/skills/* ~/.claude/skills/
```

Restart Claude Code, then try one of the prompts below.

## 💬 Try it

```text
Here is a client brief for a solid-soap brand. Build the audit and a crossed SWOT.
```
```text
Audit this e-commerce site and list the friction points from the homepage to the checkout.
```
```text
Plan 3 months of Instagram and TikTok content for a sustainable sneaker brand.
```
```text
Critique this poster: hierarchy, colour contrast and typography.
```
```text
Create a brand for a women's running club: 3 names, then choose, then baseline, moodboard, logo and 3 posters.
```

## 🗂️ Repository structure

```text
skills/
├── communication-strategy/
│   ├── SKILL.md                    # workflow, rules, how to work with the user
│   └── references/                 # one file per group of steps (loaded on demand)
├── digital-marketing/
├── social-media/
├── graphic-design/
└── advertising-creation/
```

Every skill follows the same pattern: a short `SKILL.md` that routes Claude to the right file in `references/`, so only the relevant knowledge enters the context.

## 🧠 Design principles

- **Method over theory.** Each step has a deliverable, a validation test and a typical mistake to avoid.
- **Never invent data.** Missing information is written down ("data not published", "declared assumption").
- **Justify every choice.** Especially in creative work: 3 proposals, then a reasoned decision.
- **Progressive disclosure.** Small entry file, detailed references loaded only when needed.

## ⚠️ Good to know

- **Dated figures.** Platform statistics in `social-media` come from 2023-2025 material. Verify them before quoting them in a client deliverable.
- **French context.** Some legal content (influencer law of June 2023, RGAA accessibility rules) is specific to France and the EU.
- **Fictional examples.** The running example in `communication-strategy` (Odette, a solid-soap brand) is invented.
- **Placeholders.** The creative-brief headings in `communication-strategy` were reconstructed from the source material and are flagged as such.

## 🤝 Contributing

Contributions are welcome: fix a figure, add a platform sheet, translate a skill, or propose a new method. Open an issue or a pull request, and keep each skill's `SKILL.md` short with detail pushed into `references/`.

## 📄 License

Released under the [MIT License](LICENSE). You can use, copy, modify and share the material, including commercially, as long as you keep the copyright notice.

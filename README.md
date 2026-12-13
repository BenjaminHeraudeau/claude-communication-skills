# Communication Skills

<div align="center">

**Six open-source Claude skills for communication strategy, digital marketing, social media, copywriting, graphic design and advertising creation.**

[![Stars](https://img.shields.io/github/stars/BenjaminHeraudeau/communication-skills?style=flat&logo=github&color=yellow)](https://github.com/BenjaminHeraudeau/communication-skills/stargazers)
[![Forks](https://img.shields.io/github/forks/BenjaminHeraudeau/communication-skills?style=flat&logo=github&color=blue)](https://github.com/BenjaminHeraudeau/communication-skills/network/members)
[![Views](https://hits.sh/github.com/BenjaminHeraudeau/communication-skills.svg?style=flat&label=views&color=8250df)](https://hits.sh/github.com/BenjaminHeraudeau/communication-skills/)
[![Last commit](https://img.shields.io/github/last-commit/BenjaminHeraudeau/communication-skills?style=flat&color=brightgreen)](https://github.com/BenjaminHeraudeau/communication-skills/commits/main)
[![Issues](https://img.shields.io/github/issues/BenjaminHeraudeau/communication-skills?style=flat&color=orange)](https://github.com/BenjaminHeraudeau/communication-skills/issues)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat)](https://github.com/BenjaminHeraudeau/communication-skills/pulls)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey?style=flat)](LICENSE)

</div>

From a client brief to a finished poster: each skill captures a proven professional method that Claude loads only when a task calls for it. They come from the coursework of a communication and advertising bachelor's programme, with the projects set aside and only the reusable procedures kept.

* * *

## Quickstart

### 1. Pick a skill

Each folder in `skills/` is independent. Take one, or take all six.

### 2. Install it

In Claude.ai or the Claude apps, zip the skill folder (for example `skills/communication-strategy`) so that `SKILL.md` sits inside it. Open **Settings → Capabilities → Skills** and upload the zip.

From the command line:

```bash
git clone https://github.com/BenjaminHeraudeau/communication-skills.git
mkdir -p ~/.claude/skills
cp -r communication-skills/skills/* ~/.claude/skills/
```

### 3. Restart and try it

```text
Here is a client brief for a solid-soap brand. Build the audit and a crossed SWOT.
```

* * *

## Contents

- [What Are Claude Skills?](#what-are-claude-skills)
- [Skills](#skills)
  - [Strategy and Marketing](#strategy-and-marketing)
  - [Writing and Content](#writing-and-content)
  - [Design and Creation](#design-and-creation)
- [Example Prompts](#example-prompts)
- [How It Works](#how-it-works)
- [Design Principles](#design-principles)
- [Good to Know](#good-to-know)
- [Contributing](#contributing)
- [Star History](#star-history)
- [License](#license)

## What Are Claude Skills?

A skill is a folder of instructions that Claude loads only when a task calls for it. Each skill here captures a proven method (the steps, the tests, the pitfalls and the formats) so Claude follows a real professional workflow instead of improvising.

Only a name and a one-line description stay in context at all times. When your request matches, Claude loads the short `SKILL.md`, then opens only the reference file it needs.

## Skills

### Strategy and Marketing

- [communication-strategy](skills/communication-strategy) - Turn a brief into a defensible recommendation: brief reading, audit ("so what?"), crossed SWOT, problem statement, objectives, core target, FCB grid, SMART KPIs, insight, creative brief, concept, POEM media strategy, schedule and budget.
- [digital-marketing](skills/digital-marketing) - Plan and optimise a website or e-shop: marketing plan, competitor study and benchmark, personas, SEO, SEA (Google Ads), acquisition levers, landing pages, homepage, checkout funnel and KPIs.
- [social-media](skills/social-media) - Build a social or influence strategy: platform choice and algorithms, star content format, hooks, editorial calendar, newsjacking, influencer selection, collaboration types, French influencer law, AI labelling and community management.

### Writing and Content

- [conception-redaction](skills/conception-redaction) - Write texts that persuade, from editorial line to proofreading: tone and angle, facts and humanising, journalistic genres, interviews and portraits, figures of speech, puns and wordplay, headlines, slogans, and brand content by channel (podcast, blog, newsletter, press mailing, LinkedIn).

### Design and Creation

- [graphic-design](skills/graphic-design) - Design, critique or fix a visual: typography (Thibaudeau and Vox-Atypi), 11 composition principles, colour harmonies, WCAG accessibility, DTP pipeline, print preparation and case studies.
- [advertising-creation](skills/advertising-creation) - Create a brand and its poster campaign: brand name, baseline, moodboard, logo, then A4 posters, always 3 proposals per step with a justification, plus 13 creative mechanisms from reference ads.

## Example Prompts

```text
Audit this e-commerce site and list the friction points from the homepage to the checkout.
```
```text
Plan 3 months of Instagram and TikTok content for a sustainable sneaker brand.
```
```text
Write the headline, the subject line and the intro of a newsletter for a vegan food brand, with an offbeat tone.
```
```text
Critique this poster: hierarchy, colour contrast and typography.
```
```text
Create a brand for a women's running club: 3 names, then choose, then baseline, moodboard, logo and 3 posters.
```

## How It Works

Every skill follows the same pattern: a short `SKILL.md` that routes Claude to the right file in `references/`, so only the relevant knowledge enters the context.

```text
skills/
├── communication-strategy/
│   ├── SKILL.md                    # workflow, rules, how to work with the user
│   └── references/                 # one file per group of steps (loaded on demand)
├── digital-marketing/
├── social-media/
├── conception-redaction/
├── graphic-design/
└── advertising-creation/
```

## Design Principles

- **Method over theory.** Each step has a deliverable, a validation test and a typical mistake to avoid.
- **Never invent data.** Missing information is written down ("data not published", "declared assumption").
- **Justify every choice.** Especially in creative work: 3 proposals, then a reasoned decision.
- **Progressive disclosure.** Small entry file, detailed references loaded only when needed.

## Good to Know

- **Dated figures.** Platform statistics in `social-media` and `conception-redaction` come from 2023-2025 material and are flagged "re-verify". Check them before quoting them in a client deliverable.
- **French context.** The influencer law of June 2023 and the RGAA accessibility rules are specific to France and the EU. The methods themselves are universal.
- **Fictional examples.** The running example in `communication-strategy` (Odette, a solid-soap brand) is invented.
- **Placeholders.** The creative-brief headings in `communication-strategy` were reconstructed from the source material and are flagged as such.

* * *

## Contributing

Contributions are welcome: fix a figure, add a platform sheet, translate a skill, or propose a new method. Read [CONTRIBUTING.md](CONTRIBUTING.md) for the standards, the sign-off and the licensing of contributions.

### Quick Contribution Steps

1. Fork the repository.
2. Create a branch for your change.
3. Keep each skill's `SKILL.md` short and push detail into `references/`.
4. Sign off your commits (`git commit -s`).
5. Open a pull request that says what changed and why.

## Star History

<a href="https://www.star-history.com/#BenjaminHeraudeau/communication-skills&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=BenjaminHeraudeau/communication-skills&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=BenjaminHeraudeau/communication-skills&type=Date" />
    <img alt="Communication Skills star history" src="https://api.star-history.com/svg?repos=BenjaminHeraudeau/communication-skills&type=Date" />
  </picture>
</a>

## License

This work is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](LICENSE). You can copy, modify, share and use it commercially, as long as you give credit, link to the license and indicate if you made changes.

### How to credit

Add a line like this wherever you reuse or adapt the skills (README, documentation, repository, website):

```text
Based on "Communication Skills" by Benjamin Héraudeau
(https://github.com/BenjaminHeraudeau/communication-skills), licensed under CC BY 4.0.
Changes: <describe what you changed>.
```

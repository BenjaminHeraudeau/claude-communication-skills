<div align="center">

# 🎓 Communication & Marketing Skills for Claude

**Six open-source skills that turn Claude into a communication, marketing and creative-direction partner.**

From a client brief to a finished poster: strategy, web marketing, social media, copywriting, graphic design and advertising creation, each one packaged as a reusable [Claude skill](https://docs.claude.com).

[![Stars](https://img.shields.io/github/stars/BenjaminHeraudeau/communication-skills?style=flat&logo=github&color=yellow)](https://github.com/BenjaminHeraudeau/communication-skills/stargazers)
[![Forks](https://img.shields.io/github/forks/BenjaminHeraudeau/communication-skills?style=flat&logo=github&color=blue)](https://github.com/BenjaminHeraudeau/communication-skills/network/members)
[![Views](https://hits.sh/github.com/BenjaminHeraudeau/communication-skills.svg?style=flat&label=views&color=8250df)](https://hits.sh/github.com/BenjaminHeraudeau/communication-skills/)
[![Last commit](https://img.shields.io/github/last-commit/BenjaminHeraudeau/communication-skills?style=flat&color=brightgreen)](https://github.com/BenjaminHeraudeau/communication-skills/commits/main)
[![Issues](https://img.shields.io/github/issues/BenjaminHeraudeau/communication-skills?style=flat&color=orange)](https://github.com/BenjaminHeraudeau/communication-skills/issues)
[![Repo size](https://img.shields.io/github/repo-size/BenjaminHeraudeau/communication-skills?style=flat&color=lightgrey)](https://github.com/BenjaminHeraudeau/communication-skills)
[![License: MIT](https://img.shields.io/github/license/BenjaminHeraudeau/communication-skills?style=flat&color=informational)](LICENSE)

[**Skills**](#-the-six-skills) · [**Quick start**](#-quick-start) · [**Try it**](#-try-it) · [**How it works**](#-how-it-works) · [**FAQ**](#-faq) · [**Contributing**](#-contributing)

</div>

---

## ✨ What is this?

A **skill** is a folder of instructions that Claude loads only when a task calls for it. Each skill here captures a **proven method** (the steps, the tests, the pitfalls and the formats) so Claude follows a real professional workflow instead of improvising.

They were built from the coursework of a communication and advertising bachelor's programme, with the **projects set aside** and only the **reusable procedures** kept. Use them on any brief, any brand, any client.

## 🧰 The six skills

| Skill | Use it when you need to… | Covers |
|---|---|---|
| 🧭 [`communication-strategy`](skills/communication-strategy) | Turn a brief into a defensible recommendation | Brief reading, audit ("so what?"), crossed SWOT, problem statement, objectives, core target, FCB grid, SMART KPIs, insight, creative brief, concept, POEM media strategy, schedule, budget |
| 📈 [`digital-marketing`](skills/digital-marketing) | Plan and optimise a website or e-shop | Digital marketing plan, competitor study and benchmark, personas, SEO, SEA (Google Ads), acquisition levers, landing pages, homepage, checkout funnel, KPIs |
| 📱 [`social-media`](skills/social-media) | Build a social or influence strategy | Platform choice and algorithms, star content format, hooks, editorial calendar, newsjacking, influencer selection, collaboration types, French influencer law, AI labelling, community management |
| ✍️ [`conception-redaction`](skills/conception-redaction) | Write texts that persuade, from editorial line to proofreading | Editorial line, tone and angle, facts and humanising, journalistic genres, interviews and portraits, figures of speech, puns and wordplay, headlines, slogans, brand content by channel (podcast, blog, newsletter, press mailing, LinkedIn) |
| 🎨 [`graphic-design`](skills/graphic-design) | Design, critique or fix a visual | Typography (Thibaudeau and Vox-Atypi), 11 composition principles, colour harmonies, WCAG accessibility, DTP pipeline, print preparation, case studies |
| 💡 [`advertising-creation`](skills/advertising-creation) | Create a brand and its poster campaign | Brand name → baseline → moodboard → logo → A4 posters, always 3 proposals per step with a justification, plus 13 creative mechanisms from reference ads |

## 🚀 Quick start

### In Claude.ai or the Claude apps

1. Zip a skill folder (for example `skills/communication-strategy`) so that `SKILL.md` sits inside it.
2. Open **Settings → Capabilities → Skills** and upload the zip.
3. Ask Claude something that matches the skill, and it loads automatically.

### From the command line

```bash
git clone https://github.com/BenjaminHeraudeau/communication-skills.git
mkdir -p ~/.claude/skills
cp -r communication-skills/skills/* ~/.claude/skills/
```

Restart your Claude app, then try one of the prompts below.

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
Write the headline, the subject line and the intro of a newsletter for a vegan food brand, with an offbeat tone.
```
```text
Critique this poster: hierarchy, colour contrast and typography.
```
```text
Create a brand for a women's running club: 3 names, then choose, then baseline, moodboard, logo and 3 posters.
```

## ⚙️ How it works

1. **Claude reads the skill's description.** Only a name and a one-line description sit in context at all times.
2. **Your request matches a skill.** Claude loads that skill's short `SKILL.md`, which holds the workflow and the rules.
3. **Claude opens only the reference it needs.** A typography question loads `typography.md`, not the whole design course.
4. **You get a deliverable, not a lecture.** Each step ends with an output, a validation test and a justification.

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

## 🧠 Design principles

- **Method over theory.** Each step has a deliverable, a validation test and a typical mistake to avoid.
- **Never invent data.** Missing information is written down ("data not published", "declared assumption").
- **Justify every choice.** Especially in creative work: 3 proposals, then a reasoned decision.
- **Progressive disclosure.** Small entry file, detailed references loaded only when needed.

## ❓ FAQ

<details>
<summary><b>Can I use only one skill?</b></summary>

Yes. Each folder in `skills/` is independent. Upload or copy only the ones you need.

</details>

<details>
<summary><b>Are the statistics up to date?</b></summary>

Not always. Platform figures in `social-media` and `conception-redaction` come from 2023-2025 material and are flagged "re-verify". Check them before quoting them in a client deliverable.

</details>

<details>
<summary><b>Is the legal content valid outside France?</b></summary>

Partly. The influencer law of June 2023 and the RGAA accessibility rules are French or EU specific. The rest of the methods are universal.

</details>

<details>
<summary><b>Are the examples real?</b></summary>

No. The running example in `communication-strategy` (Odette, a solid-soap brand) is invented, and the creative-brief headings were reconstructed from the source material and are flagged as such.

</details>

<details>
<summary><b>Can I translate or adapt a skill?</b></summary>

Yes, that is what the MIT license is for. A pull request with a new language or a new platform sheet is welcome.

</details>

## 🤝 Contributing

Contributions are welcome: fix a figure, add a platform sheet, translate a skill, or propose a new method. Open an issue or a pull request, and keep each skill's `SKILL.md` short with detail pushed into `references/`.

## 📄 License

Released under the [MIT License](LICENSE). You can use, copy, modify and share the material, including commercially, as long as you keep the copyright notice.

## ⭐ Star history

If these skills save you time, a star helps other people find them.

<a href="https://www.star-history.com/#BenjaminHeraudeau/communication-skills&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=BenjaminHeraudeau/communication-skills&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=BenjaminHeraudeau/communication-skills&type=Date" />
    <img alt="Communication Skills star history" src="https://api.star-history.com/svg?repos=BenjaminHeraudeau/communication-skills&type=Date" />
  </picture>
</a>

# Contributing

Thank you for helping improve these skills. Fixes, new references, translations and new methods are all welcome.

## Ways to contribute

- **Fix or update a figure.** Platform statistics age fast. Replace the number and cite the source.
- **Add a reference file.** A new platform sheet, a new journalistic genre, a new creative mechanism.
- **Translate a skill.** Keep the folder structure and the frontmatter `name` identical.
- **Propose a new skill.** Open an issue first to describe the method and its source.
- **Report a problem.** Open an issue with the prompt you used, what Claude did and what you expected.

## Quality standards

1. **Keep `SKILL.md` short.** It routes Claude to the right file in `references/`. Detail belongs in the references, not in the entry file.
2. **One method, one deliverable.** Each step states what to produce, how to validate it and the typical mistake to avoid.
3. **Never invent data.** If a figure has no source, write "data not published" or "declared assumption".
4. **Cite and date your figures.** Add the year and the source, and flag anything that must be re-verified.
5. **Write the `description` carefully.** It decides when the skill triggers. Say what the skill does and in which situations to use it. Avoid a colon followed by a space inside it, which breaks the YAML frontmatter.
6. **Keep real people and private material out.** No student work, grading grids, personal names or copied lyrics, poems or long quotations.
7. **English only** in the repository, unless you are adding a translation in its own folder.

## Pull request process

1. Fork the repository and create a branch (`fix/instagram-figures`, `feat/podcast-reference`).
2. Make your change and check that each edited skill still has a valid `SKILL.md` with `name` and `description`.
3. Sign off every commit (see below).
4. Open a pull request that explains what changed, why, and where the information comes from.
5. Respond to review comments. Small, focused pull requests are merged faster.

## Sign-off (Developer Certificate of Origin)

Add a sign-off line to each commit to certify that you wrote the contribution or have the right to submit it:

```bash
git commit -s -m "Update Instagram figures"
```

This adds `Signed-off-by: Your Name <you@example.com>`. By signing off you agree to the [Developer Certificate of Origin 1.1](https://developercertificate.org/).

## Licensing of contributions

This repository is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). By submitting a contribution you agree that it is released under the same license.

Contributors stay credited through the Git history. The original author, Benjamin Héraudeau, must be credited by anyone who reuses or adapts the material, as described in the [License section of the README](README.md#license).

## Code of conduct

Be respectful and constructive. Assume good faith, give specific feedback and focus on the work. Harassment or discrimination is not tolerated, and maintainers may remove comments or contributions that cross the line.

# Contributing to InspireUI

Thanks for helping AI agents design better interfaces. This project is a collection of Markdown files, so contributing doesn't require any build tools.

## What we're looking for

- **Practical design knowledge:** specific values, rules of thumb, trade-offs and failure modes that an agent can act on.
- **New or improved examples:** realistic end-to-end walkthroughs of the workflow.
- **Corrections:** wrong contrast ratios, outdated framework APIs, broken links, unclear instructions.
- **Real-world testing reports:** how the skill performed on a real task with your agent, and what went wrong.

## What we'll decline

- **Generic filler:** "Good design is important. Make it look nice." Every sentence should help an agent make a better decision.
- **Copyrighted material:** no copied text from books, courses or design systems; no logos, screenshots or assets you don't own. Link to sources instead.
- **Fake integrations:** no instructions that claim APIs, endpoints or tools that don't exist, and no scraping instructions.
- **Unnecessary complexity:** no build steps, dependencies or agent-specific configuration files unless there is a strong reason.
- **Marketing claims** that can't be verified.

## Guidelines

### Writing style

- Write for an AI agent *and* a human reader: direct, imperative, scannable.
- Prefer **tables, checklists and concrete numbers** over prose.
- Explain *why* briefly when a rule isn't obvious. Agents make better edge-case decisions when they understand the reason.
- Use American English and sentence-case headings.
- Keep `SKILL.md` focused on the workflow. Put detailed knowledge in `references/` and link to it.

### Accuracy

- Verify contrast ratios with a tool or a calculation before quoting them.
- Cite standards precisely (for example "WCAG 2.2 SC 2.5.8").
- Framework-specific advice should name the version it applies to (for example "Tailwind v4").

### Structure

- The `SKILL.md` frontmatter must stay valid against the [Agent Skills specification](https://agentskills.io/specification): `name` is lowercase with hyphens and matches the folder name; `description` is at most 1024 characters.
- Keep `SKILL.md` under about 500 lines; move detail into `references/`.
- Every file in `references/` should have a table of contents if it's longer than about 100 lines.
- Use relative links between files, and check that they resolve.

## How to contribute

1. **Open an issue first** for anything larger than a small fix, so we can agree on the scope.
2. Fork the repository and create a branch: `git checkout -b improve-typography-guide`.
3. Make your changes.
4. **Test them with a real agent** if you changed `SKILL.md` or a workflow-relevant reference. Install your branch locally (see the README) and run a realistic task. Describe the result in the pull request.
5. Check that the relative links resolve and that the frontmatter is still valid.
6. Update `CHANGELOG.md` under **Unreleased**.
7. Open a pull request that explains what changed and why.

## Code of conduct

Be kind, assume good intent, and focus feedback on the work. Harassment or discrimination of any kind isn't tolerated.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).

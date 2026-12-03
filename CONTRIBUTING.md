# Contributing

Thanks for helping. The rules are short.

## English and Portuguese stay in parity

The repository ships two editions of the same content:

- `plugins/lastro` (English, the default)
- `plugins/lastro-pt` (Brazilian Portuguese)

Every change to one edition must be made in the other in the same pull request. This covers the skill, the load test template, commands, the agent, and the READMEs (`README.md` and `README.pt-BR.md`). A PR that touches only one language will not be merged, unless it fixes a translation or wording issue specific to that language.

## Pull requests

- Keep them small (about 300 lines). One change per PR.
- Use conventional commits: `feat(scope): ...`, `fix(scope): ...`, `docs(scope): ...`.
- Describe what changed, why, and how you checked it.
- Bump the version in both `plugin.json` files and in `marketplace.json`, and add a `CHANGELOG.md` entry, when behavior changes.

## Style

- Direct tone, short sentences, concrete numbers instead of adjectives.
- A rule needs a reason or a measurable limit. Remove rules that have neither.
- Do not add emojis, personal names, or e-mail addresses.

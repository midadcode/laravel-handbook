# Contributing

Thank you for helping. Small, focused pull requests are easiest to review.

## Ground rules

- Open a pull request. `main` does not take direct pushes.
- One rule or one fix per pull request.
- Use [Conventional Commits](https://www.conventionalcommits.org/) (`docs:`, `fix:`, `feat:`).
- Be kind. See the [Code of Conduct](CODE_OF_CONDUCT.md).

## Adding a rule

1. Open an issue with the problem, the proposed ID (the next free `MD-0NN`) and a link to the official documentation that supports it. IDs are shared with [midad-doctor](https://github.com/midadcode/midad-doctor), so we agree on them before anything is written.
2. Add `rules/en/MD-0NN.md` and `rules/ar/MD-0NN.md` with these sections, in this order: what the tool checks, why it matters, how to fix it, example, notes and false positives.
3. Add the rule to both tables in the README.
4. If the check can be automated, open a matching pull request in midad-doctor.

## Writing guidelines

- State only what you can support. If a claim depends on a Laravel version, name the version.
- Say plainly when a check can be wrong.
- Arabic: clear modern standard Arabic, short sentences. Keep code, file names, commands and product names in English. Do not machine-translate the English page. Write it for an Arabic-speaking developer.
- Examples must be minimal and safe to copy.

## Fixing wording

Typos and clearer phrasing, in either language, can go straight to a pull request.

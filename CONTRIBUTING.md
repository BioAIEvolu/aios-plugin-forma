# Contributing

Run `npm ci --ignore-scripts --no-audit --no-fund`, `npm test`, `npm run check`,
`npm run preflight`, and `npm pack` before proposing a change. Run
`FORMA_TEST_SOURCE_DIR=<reviewed-fixture> npm run dsh-forma` for a disposable
DSH acceptance. Regenerate the lockfile, integrity manifest, runtime digest and
acceptance evidence together.

Keep Core self-contained under `core/`; do not add workspace absolute paths,
remote configuration, GitHub automation, or production-profile mutation. Do not
add evidence, probes, test fixtures, lockfiles or temporary tarballs to the npm
publication set. The CLI must always require an explicit DSH_HOME.

## Feedback and issue reports

- **Bugs and feature requests**: use [GitHub Issues](https://github.com/BioAIEvolu/aios-plugin-forma/issues/new/choose) and choose the Bug or Feature form.
- **Usage questions and discussion**: use [Discussions](https://github.com/BioAIEvolu/aios-plugin-forma/discussions).
- Search existing issues before submitting, and remove tokens, credentials, private paths and personal data from logs, screenshots and examples.
- Keep pull requests focused and include the verification commands and results described above.

[![](https://img.shields.io/badge/powered_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)

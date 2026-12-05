# HANDOFF: macwhisper-transcription-automation

## 2026-12-04

**What it is:** a macOS workflow built on Shortcuts and scripts. You share an Apple Notes call recording. It transcribes the recording locally, files the `.txt` transcript in the chosen job folder, and returns Notes-ready plaintext. It does not scrape the Notes database.

**Where it stands (origin/main `720c20f`):**
- 2026-11-29: PR #9 clarified Notes append selection, and PR #8 fixed release workflow shellcheck. Dependabot PRs #5, #6 and #7 were merged (actions/checkout 7, actions/cache 6, markdownlint-cli2-action 24).
- There are no open PRs or issues.
- Docs: `docs/setup.md`, `docs/shortcut-workflow.md`, `docs/troubleshooting.md`. Changes are logged in `CHANGELOG.md`.

**Next steps:**
1. Cut a release for the 2026-11-29 changes if one hasn't gone out. Check `gh release list`.
2. GitHub Actions is billing-blocked, so run markdownlint and shellcheck locally as the gate.

**Ownership:** `.github/CODEOWNERS` default `* @tyhallcsu @essremodel`.

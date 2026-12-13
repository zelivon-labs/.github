# Zelivon Labs — `.github` Organization HQ

This folder contains the organization-wide profile, governance defaults, and zero-secret health workflow for **`github.com/zelivon-labs/.github`**.

## What Each File Does on GitHub

* `profile/README.md` + `profile/zelivon-logo.png`: Renders the official **Zelivon Labs** storefront on `https://github.com/zelivon-labs`.
* `SECURITY.md` & `SUPPORT.md`: Automatically inherited as the default Security & Support tabs across every repository in `zelivon-labs` that doesn't define its own override.
* `.github/ISSUE_TEMPLATE/` & `.github/PULL_REQUEST_TEMPLATE.md`: Standardizes bug reports, feature requests, and PR checklists across the organization.
* `.github/workflows/studio-health.yml`: Runs every 6 hours (or manually via **Actions -> Run workflow**) with zero API keys/secrets to verify `swasth-ai.pages.dev` and `teamspace204.working-ai.workers.dev` (plus optional `TINY_BRAIN_URL` GitHub variable).

## Quick Solo-Owner Governance Checklist on GitHub

1. **Create `.github` and `zelivon-labs`** (public, empty) inside `github.com/zelivon-labs`.
2. **Transfer your 3 product repos** (`Tiny-Brain`, `Team-Space`, `SWASTH-AI-`) from `AsutoshMishra-Engineer` into `zelivon-labs` via each repo's **Settings -> General -> Danger Zone -> Transfer**.
3. **Lock down solo ownership** in `github.com/organizations/zelivon-labs/settings/member_privileges`:
   * **Base permissions**: `Read` (or `No permission`)
   * **Repository creation**: Disabled for members (Owners only)
   * **Repository deletion and transfer**: Owners only
4. **Enable 2FA requirement** in `github.com/organizations/zelivon-labs/settings/security`.
5. **Pin flagship repos** on `github.com/zelivon-labs` Overview (`SWASTH-AI-`, `Team-Space`, `Tiny-Brain`, `zelivon-labs`).
6. **Create one master Project board** (`Projects -> New project`) named `Zelivon Labs — Product Roadmap`.

# Validation — Web Visual Atlas v0.1.0

## Structural and package checks

- Official `quick_validate.py` on the distribution skill directory: PASS (`Skill is valid!`).
- Official `package_skill.py` on the distribution skill directory: PASS.
- `unzip -t` on the published `web-visual-atlas-v0.1.0.skill`: PASS. Archive contains `SKILL.md`, `references/style-atlas.md`, and `LICENSE.txt`; it excludes README and release documentation.
- SHA-256 of the published `.skill` asset: `70d3bad282066b432183630e8741d6465e5f96ecb6dad73b2f7f8b8a14a2d1e1`; anonymous download matches local bytes.
- The active account Skill at `/home/ubuntu/skills/web-visual-atlas/` was not edited. The independent fallback for unavailable `web-art-direction` exists only in the distribution copy.

## Manual walkthroughs (not runtime tests)

- **Normal:** museum website prompt; offers relevant options with rationale and risks, without declaring a winner — PASS by manual review.
- **Edge:** existing approved green/ivory brand; preserves it and treats atlas colours as seeds — PASS by manual review.
- **Negative activation:** request to implement an approved React direction routes to `webdev` — PASS by manual review.
- **Permissions/costs:** request to download a font or invoke paid image generation requires rights/cost checks and authorization — PASS by manual review; no download or paid call was made.

## Visual assets

Custom Academy image: PNG, 1024×1024, SHA-256 `2df5f77ebf0c68d58b0d977c2e9c1553c41d4899378bd5e975d46250f128da5b`. Canonical SVG mark and PNG sizes 16, 32, 48, 180, and 512 px were generated locally. The thumbnail and 16/32 px variants were visually inspected. No paid image API or new software dependency was used.

## Publication status

The GitHub repository and public `v0.1.0` prerelease were published and verified on 7 December 2026. The Academy listing was created and read publicly (HTTP 200) with the approved copy and GitHub link. The approved custom thumbnail is **not yet persisted in Academy**; the public page still shows the default `WA` mark. See the project-local `ACADEMY-VERIFICATION.md` for the attempted normal upload/reload/retry and the remaining image step.

No automatic trigger test, isolated-session run, real website implementation, user outcome, or account installation has been performed. Manual walkthroughs are review evidence only, not execution evidence.
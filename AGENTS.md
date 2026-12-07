# AGENTS.md — scoop-bucket

- Default branch: `main`.
- Keep Scoop manifests in `bucket/*.json` (formatted with 2-space indentation, valid JSON).
- Every version bump must match the exact `SHA256SUMS.txt` published by GitHub Actions on the corresponding `Durlecode/repo-observatory` GitHub Release.
- Never hardcode personal paths, tokens, or unverified checksums.
- Validate JSON syntax and required Scoop fields before committing.

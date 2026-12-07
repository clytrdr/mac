# Container review reference

## Dockerfile, compose, and CI build files

Focus on pinned image versions, layer caching, image size, non-root users, exec form, and health checks. Keep secrets out of files, images, and history (leaked secrets are **major**).

## Ignore files (`.dockerignore`, `.gcloudignore`)

Git does not apply these files. A git-ignored file enters the build context unless these files exclude it. Check patterns against the real directory tree.

Syntax:
- `.gcloudignore` uses `.gitignore` syntax (`*.pem` matches at every depth).
- `.dockerignore` uses Go `filepath.Match` from the context root (`*.pem` matches root only; `**/*.pem` matches every depth).

Checks:
- Unexcluded credentials (service account keys, `.env`, `*.pem`) are **major**.
- Cross-check every `COPY` source against the patterns. An excluded source breaks the build or leaves the file out.
- If no ignore file exists, report large uploaded directories (`.git`, `node_modules`, `.venv`, `dist`, `__pycache__`).
- If `.dockerignore` and `.gcloudignore` both exist and differ, report the difference and ask which is correct.
- `.gcloudignore` only:
  - When absent, `gcloud` generates one (excluding `.git`, `.gitignore`, and git-ignored files). Report that this upload set is unreviewed.
  - Hand-written `.gcloudignore` files do not exclude `.git` automatically. Check that `.git` is listed.
  - `#!include:.gitignore` includes `.gitignore` patterns, so edits to `.gitignore` change the upload set.

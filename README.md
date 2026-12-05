# Apex Kaggle Single-Notebook Runner (`Grimm67123/apex-kaggle`)

Security-hardened GitHub Actions dispatcher bound strictly to Kaggle notebook **`grimm67123/apex-inference-v1`** (private) and optional input dataset **`grimm67123/apex-kaggle-inputs`** (private).

## Required Repository Secrets

Configure these secrets in **Settings -> Secrets and variables -> Actions** on `Grimm67123/apex-kaggle`:

| Secret | Scope / Purpose |
|---|---|
| `KAGGLE_USERNAME` | Kaggle username (`grimm67123`) |
| `KAGGLE_KEY` | Kaggle API key (or use `KAGGLE_API_TOKEN` if using token auth) |
| `PRIVATE_REPO_PAT` | Read-only fine-grained PAT covering private `Grimm67123/apex` |

## Security Guarantees

- `workflow_dispatch` only, restricted to repository owner, non-cancelling concurrency lock (`cancel-in-progress: false`).
- Additive-only Kaggle API operations (`push`, `status`, `output`, and dataset create/version without `-d`) — **never deletes Kaggle notebook or dataset version history**.
- Masks credentials, blocks credentialed URLs/PAT patterns inside notebooks/outputs, strips binary/source files from artifacts, and publishes only sanitized telemetry logs and benchmark summaries.

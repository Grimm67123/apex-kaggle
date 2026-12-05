# Apex Kaggle Hardened Runner (`Grimm67123/apex-kaggle`)

Security-hardened GitHub Actions dispatcher bound strictly to private Kaggle notebooks (`grimm67123/apex-testingandverification-for-agents` and `grimm67123/apex-inference-v1`) and private datasets (`grimm67123/<dataset_name>`).

## Required Repository Secrets

Configure these secrets in **Settings -> Secrets and variables -> Actions** on `Grimm67123/apex-kaggle`:

| Secret | Scope / Purpose |
|---|---|
| `KAGGLE_USERNAME` | Kaggle username (`grimm67123`) |
| `KAGGLE_KEY` | Kaggle API key (or `KAGGLE_API_TOKEN`) |
| `PRIVATE_REPO_PAT` | Read-only fine-grained PAT covering private `Grimm67123/apex` |

## Anti-Ban & Leak Safeguards

- `workflow_dispatch` only, repository owner check, global non-canceling concurrency lock (`<= 135 min` timeout).
- **TPU strictly banned** (`enable_tpu: false` hardcoded, no TPU accelerator option, metadata + cell scan blocks TPU APIs).
- **Everything strictly private**: `is_private: true` on notebooks, `isPrivate: true` on datasets; dataset deletion verifies `isPrivate == true` and owner `grimm67123` + exact confirmation name match.
- **Notebook version history preserved**: additive `kernels push` only; never deletes notebooks or versions.
- **Policy & exfiltration scanner**: blocks crypto-mining, reverse proxies/tunnels, port scanning, credential exfiltration, third-party code violations, and literal tokens pre-push; scrubs secrets/source/binaries from public logs & artifacts.

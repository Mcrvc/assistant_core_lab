# Lab 9 — deployment evidence

Tested by Trần Bảo Anh from a fresh clone of `main` at commit `5e84b00` on 2026-12-01.

| Item | Evidence (link / screenshot / command output) |
|---|---|
| `docker compose up --build` works on a teammate's laptop | **PASS.** Both `study-assistant-api:0.9` and `study-assistant-ui:0.9` built successfully. Compose created the network and named volume, started the API, waited for it to become healthy, and then started the UI. |
| `docker compose ps` shows api healthy | **PASS.** `lab9mainfresh-api-1` reported `Up (healthy)` on port `8000`; `GET /health` returned `{"status":"ok","version":"1.0.0"}`. |
| UI answers a question inside containers | **PASS.** Streamlit returned HTTP `200` on port `8501`. From the UI container, `POST http://api:8000/v1/chat` returned HTTP `200` and: `According to 3 Student card replacement: A lost student card can be replaced at Student Affairs (room I.102).` |
| CI green on the last PR | **PENDING.** On merged `main` commit `5e84b00`, the `test` job failed and the dependent `docker` job was skipped. The failure is in `ruff check .` (17 lint findings). [GitHub Actions run](https://github.com/Mcrvc/assistant_core_lab/actions/runs/46671069110) |
| image tags used for this release (e.g. 0.9) | `study-assistant-api:0.9` (`sha256:77e8f98c06b...`) and `study-assistant-ui:0.9` (`sha256:87c2951846d...`). |
| where the secrets live (not in the repo!) | Runtime secrets belong in the local `.env` file referenced by `compose.yaml`; `.gitignore` excludes `.env`. CI secrets, when needed, belong in GitHub Actions Secrets. |
| (if deployed) public / staging URL | Not deployed. The optional staging bonus was not attempted. |

## Commands used

```text
git clone --branch main --single-branch https://github.com/Mcrvc/assistant_core_lab.git
docker compose up --build -d
docker compose ps
```

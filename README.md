# TP DevOps

Application web API **Python / Flask + Redis** conteneurisée avec **Docker** et **Docker Compose**, testée avec **pytest** et automatisée via **GitHub Actions (CI/CD → GHCR)**.

## Endpoints de l'API

- `GET /` : retourne `{"message": "Bonjour DevOps"}`
- `GET /health` : retourne `{"status": "ok"}`
- `GET /visites` : incrémente et retourne le compteur de visites stocké dans Redis

## Exécution des tests (pytest)

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m pytest -v
```

## Exécution avec Docker Compose

```powershell
docker compose up -d --build
curl.exe http://localhost:5000/health
curl.exe http://localhost:5000/visites
```

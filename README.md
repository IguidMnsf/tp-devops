# TP DevOps multiplateforme

API **Flask + Redis** développée sur Windows, macOS ou Linux, conteneurisée avec Docker Compose, testée avec pytest et publiée sur GitHub Container Registry (GHCR) par GitHub Actions.

Le code de l'application et les fichiers Docker sont identiques sur les trois systèmes. Seules l'installation des outils, l'activation de l'environnement virtuel et la commande `curl` diffèrent.

## Endpoints

- `GET /` retourne `{"message": "Bonjour DevOps"}`.
- `GET /health` retourne `{"status": "ok"}`.
- `GET /visites` incrémente et retourne le compteur stocké dans Redis.

## Prérequis

Git, Python 3.12 et Docker avec Docker Compose. Sur Windows et macOS, démarrer Docker Desktop avant d'exécuter les commandes Docker. Sur Linux, utiliser Docker Engine et son plugin Compose; `sudo` peut être nécessaire.

## Installer et tester

### Windows 11 — PowerShell

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pytest -v
```

Si l'activation est bloquée, autoriser les scripts pour l'utilisateur courant avec `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, puis réessayer.

### macOS et Linux — Terminal

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest -v
```

Les deux tests vérifient les routes `/` et `/health`; ils ne nécessitent pas de serveur Redis.

## Démarrer Flask et Redis avec Docker Compose

Depuis la racine du projet :

```sh
docker compose up -d --build
docker compose ps
```

PowerShell :

```powershell
curl.exe http://localhost:5000/health
curl.exe http://localhost:5000/visites
curl.exe http://localhost:5000/visites
```

macOS et Linux :

```sh
curl http://localhost:5000/health
curl http://localhost:5000/visites
curl http://localhost:5000/visites
```

La réponse de `/health` indique `ok`; les appels successifs à `/visites` renvoient des compteurs croissants. Arrêter les services avec `docker compose down`.

## Intégration continue et publication

Le workflow `.github/workflows/ci.yml` installe Python 3.12 et exécute `python -m pytest -v` sur chaque Pull Request et chaque push vers `main`. Après un push sur `main`, le job `publish` ne s'exécute que si les tests réussissent; il construit l'image Docker et la publie dans GHCR sous `ghcr.io/<propriétaire>/tp-devops:latest` avec `GITHUB_TOKEN`.

## Questions de synthèse

- **Image et conteneur :** l'image est le modèle immuable; un conteneur est une instance lancée de cette image.
- **Environnement virtuel :** il isole les dépendances Python du projet de celles du système et des autres projets.
- **Redis :** il stocke le compteur de visites partagé par l'application.
- **`REDIS_HOST=redis` :** Compose fournit une résolution DNS par nom de service sur le réseau du projet; Flask joint ainsi le service Redis.
- **Dockerfile et Compose :** le Dockerfile décrit la construction de l'image Flask; `compose.yaml` décrit et orchestre les services Flask et Redis.
- **Job `test` :** il exécute automatiquement les tests pytest pour détecter les régressions.
- **Dépendance `publish` → `test` :** elle empêche la publication d'une image si les tests échouent.
- **Système local et Actions :** le workflow s'exécute sur un runner Ubuntu hébergé par GitHub; le système de développement local ne change pas son exécution.

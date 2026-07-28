# TP9 — CI/CD avec GitHub Actions et Docker

## Objectif

Mettre en place un pipeline GitHub Actions qui, à chaque push sur `main` (ou pull request), construit une image Docker contenant une petite API Flask, exécute les tests unitaires dans un conteneur, démarre l'application, vérifie qu'elle répond correctement, puis nettoie les ressources.

## Structure du dépôt

```
tp9-github-actions/
├── Dockerfile                    # Construction de l'image de l'application
├── app.py                        # API Flask (routes / et /health)
├── test_app.py                   # Tests unitaires (pytest)
├── requirements.txt              # Dépendances Python
├── README.md
└── .github/
    └── workflows/
        └── ci.yml                # Pipeline GitHub Actions
```

## L'application

`app.py` expose deux routes :
- `GET /` : renvoie un message de bienvenue + la version
- `GET /health` : renvoie `{"status": "ok"}`, utilisée par le pipeline et le `HEALTHCHECK` Docker pour vérifier que l'application est bien démarrée

`test_app.py` teste ces deux routes avec le client de test intégré de Flask (pas besoin de serveur lancé pour les tester).

## Le Dockerfile

Quelques choix à noter :
- Image de base `python:3.12-slim`, plus légère qu'une image complète
- `PYTHONDONTWRITEBYTECODE` / `PYTHONUNBUFFERED` : évite les `.pyc` inutiles et force l'affichage immédiat des logs Python (important pour bien voir les logs dans Actions)
- Installation des dépendances **avant** la copie du code source, pour profiter du cache Docker (si seul `app.py` change, `pip install` n'est pas rejoué)
- Création d'un utilisateur non-root (`appuser`) et exécution du conteneur avec cet utilisateur : bonne pratique de sécurité, on évite de tourner en root inutilement
- `HEALTHCHECK` intégré à l'image : Docker peut lui-même vérifier périodiquement que `/health` répond

## Le pipeline (`.github/workflows/ci.yml`)

Le job s'exécute sur `ubuntu-24.04`, qui fournit Docker nativement (pas besoin de l'installer).

| Étape | Rôle |
|---|---|
| Récupérer le dépôt | `actions/checkout@v6` clone le repo dans le runner |
| Afficher les versions | Vérifie que Docker/Buildx sont bien disponibles avant de continuer |
| Construire l'image Docker | `docker build` avec un tag basé sur `${GITHUB_SHA}`, pour avoir une image unique par commit |
| Exécuter les tests unitaires | Lance `pytest` **dans un conteneur** (donc dans les mêmes conditions que la prod), pas sur le runner directement |
| Démarrer le conteneur | Démarre l'app en arrière-plan, port 5000 du conteneur mappé sur le port 8080 du runner |
| Attendre que l'app soit disponible | Boucle de retry (15 tentatives, 2s d'intervalle) sur `/health`, car le conteneur met un instant à démarrer |
| Afficher l'état des conteneurs | `docker ps -a`, avec `if: ${{ !cancelled() }}` pour s'exécuter même si une étape précédente a échoué (diagnostic) |
| Afficher les logs en cas d'échec | `docker logs`, avec `if: ${{ failure() }}` — **ne s'exécute que si une étape précédente a échoué** |
| Nettoyer les ressources | `docker rm -f`, avec `if: ${{ always() }}` pour nettoyer même en cas d'échec, afin de ne pas laisser de conteneur orphelin sur le runner |

### Pourquoi l'étape « Afficher les logs en cas d'échec » apparaît avec un tiret (`-`) et non une coche

Cette étape est conditionnée par `if: ${{ failure() }}`. Dans l'interface GitHub Actions, une étape dont la condition n'est pas remplie est marquée comme **ignorée/skip** (tiret), pas comme échouée. Comme aucune étape précédente n'échoue dans une exécution normale du pipeline, cette étape ne se déclenche jamais — c'est le comportement attendu et voulu : elle sert de filet de sécurité pour le débogage, pas une étape systématique.

## Points de vigilance si le pipeline échoue

- **`docker build` échoue** : vérifier que `requirements.txt`, `app.py` et `test_app.py` sont bien à la racine du dépôt et que les noms correspondent exactement à ceux copiés dans le `Dockerfile` (`COPY app.py test_app.py ./`)
- **Les tests échouent dans le conteneur mais passent en local** : généralement un souci de version de dépendance — vérifier que `requirements.txt` fixe des bornes de version cohérentes
- **`/health` ne répond jamais** : vérifier le mapping de port (`--publish 8080:5000`) et que Flask écoute bien sur `0.0.0.0` (pas `127.0.0.1`) dans `app.py`, sinon le port n'est pas accessible depuis l'extérieur du conteneur
- **Conteneur qui ne démarre pas** : consulter l'étape « Afficher les logs en cas d'échec », qui se déclenchera automatiquement dans ce cas précis

## Déploiement local (hors pipeline)

```bash
docker build -t tp9-app .
docker run --rm tp9-app pytest -q
docker run -d --name tp9-app -p 8080:5000 tp9-app
curl http://127.0.0.1:8080/health
docker rm -f tp9-app
```

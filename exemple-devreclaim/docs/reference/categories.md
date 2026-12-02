# Référence des catégories

> [!NOTE]
> **Exemple pédagogique** — type **référence** ([howtodoc, B.5](../../../README.md#b5-la-référence)) : des tableaux au format identique, exhaustifs, factuels.

## `project-artifacts` : artefacts de projets

Un dossier n'est détecté que s'il est accompagné du fichier qui permet de le reconstruire.

| Dossier | Détecté si le projet contient… | Reconstruire avec | Compté comme récupérable si… |
| --- | --- | --- | --- |
| `node_modules` | `package.json` | `npm ci` / `pnpm install` / `yarn install` | un lockfile est présent (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `bun.lock`…) |
| `target` | `Cargo.toml` ou `pom.xml` | `cargo build` / `mvn package` | toujours |
| `.venv`, `venv` | un `pyvenv.cfg` dans le dossier | recréer depuis le fichier de dépendances | `requirements.txt`, `pyproject.toml`, `Pipfile`, `poetry.lock`, `uv.lock` ou `setup.py` est présent |
| `bin`, `obj` | un `.csproj`, `.fsproj`, `.vbproj` ou `.sln` | `dotnet build` | toujours |
| `.gradle` | `build.gradle(.kts)` ou `settings.gradle(.kts)` | `gradle build` | toujours |
| `build`, `dist` | `package.json`, `pyproject.toml`, `setup.py`, `pom.xml`, `build.gradle(.kts)` ou `CMakeLists.txt` | reconstruire le projet | le dossier est listé dans `.gitignore` |
| `__pycache__` | — | automatique (Python) | toujours |

Un élément **non compté** apparaît dans `scan` avec une note (ex. `no lockfile: not counted`) et n'est jamais nettoyé.

## `package-caches` : caches de paquets

| Cache | Risque | Compté | Commande de nettoyage |
| --- | --- | --- | --- |
| npm | `safe` | oui | `npm cache clean --force` |
| yarn | `safe` | oui | `yarn cache clean` |
| pip | `safe` | oui | `pip cache purge` |
| uv | `safe` | oui | `uv cache clean` |
| pnpm store | `low` | non (partagé avec tes projets) | `pnpm store prune` |
| NuGet packages | `safe` | oui | `dotnet nuget locals all --clear` |
| Go build cache | `safe` | oui | `go clean -cache` |
| Go module cache | `safe` | oui | `go clean -modcache` |
| cargo registry, cargo git | `safe` | oui | aucune : dossier envoyé à la Corbeille |
| Gradle caches | `medium` | oui | aucune ; seulement avec `--include-medium-risk` |
| Maven repository | `medium` | oui | aucune ; seulement avec `--include-medium-risk` |

Quand l'outil est installé et répond, devreclaim lance sa propre commande de nettoyage (uniquement les commandes de ce tableau). Sinon, le dossier du cache est envoyé à la Corbeille. **Dans une distribution WSL**, seule la commande est utilisée : un cache sans commande y est listé mais jamais nettoyé.

## `wsl` : disques virtuels WSL2

Utilisée par `wsl status` et `wsl compact`. Le gain estimé est la différence entre la taille du fichier `.vhdx` et l'espace réellement utilisé dans la distribution.

## Niveaux de risque

| Niveau | Signification |
| --- | --- |
| `safe` | Recréé automatiquement par l'outil concerné |
| `low` | Reconstructible avec une commande, les fichiers nécessaires sont présents |
| `medium` | Reconstructible, mais coûteux ou incertain ; exclu par défaut |
| `high` | Jamais proposé |

# Changelog

Toutes les modifications notables de ce projet sont documentées dans ce fichier.

Le format est basé sur [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/),
et ce projet adhère au [versionnage sémantique](https://semver.org/lang/fr/).

## [Unreleased]

### Added

- `devreclaim scan` : liste les artefacts de projets (`node_modules`, `target`, `.venv`, `bin`/`obj`, `build`, `dist`…) et les caches de paquets (npm, pnpm, yarn, pip, uv, cargo, NuGet, Gradle, Maven, Go), en lecture seule.
- `devreclaim clean` : nettoyage en simulation par défaut ; `--apply` envoie les dossiers à la Corbeille après confirmation.
- `devreclaim wsl status` : taille de chaque disque virtuel WSL2 et espace récupérable estimé.
- `devreclaim wsl compact` : réduit le disque virtuel d'une distribution WSL2 (terminal administrateur requis).
- Option `--wsl` pour `scan` et `clean` : caches de paquets et anciennes révisions snap à l'intérieur des distributions.
- Sortie `--json` versionnée (`schemaVersion: 1`) pour `scan`, `clean` et `wsl status`.
- Journal de chaque suppression dans `%LOCALAPPDATA%\devreclaim\logs\`.

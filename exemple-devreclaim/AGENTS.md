# AGENTS.md

devreclaim : CLI Go qui scanne (en lecture seule) et nettoie les artefacts de projets, caches de paquets et disques WSL2 sous Windows. Un seul binaire, aucune dépendance réseau.

## Commandes

- Compiler : `go build ./cmd/devreclaim`
- Tests : `go test ./...` (un paquet : `go test ./internal/clean/`)
- Lint : `golangci-lint run`
- Lancer sans installer : `go run ./cmd/devreclaim scan`

Avant de considérer une tâche terminée : `go test ./... && golangci-lint run`.

## Organisation

- `cmd/devreclaim/` : point d'entrée.
- `internal/cli/` : commandes Cobra (`scan`, `clean`, `wsl status`, `wsl compact`, `version`).
- `internal/scanners/` : un scanner par catégorie (`projects`, `pkgcaches`, `wsl`, `wslinside`).
- `internal/clean/` : plan, exécution et journal des suppressions.
- `internal/safety/` : vérifications faites juste avant chaque suppression.
- `internal/wslcompact/` : compaction des disques virtuels WSL2.
- `internal/report/` : sortie texte et JSON.

## Règles importantes

- **Rien ne doit être supprimé sans `--apply`.** Toute nouvelle action destructive passe par `internal/clean` et `internal/safety`.
- Ne modifie pas la forme de la sortie JSON sans incrémenter `SchemaVersion` (`internal/report/report.go`).
- Aucun appel réseau, aucune télémétrie.
- Les commandes externes passent par l'interface `exec` de `internal/platform` (pour pouvoir les simuler en test) et par la liste blanche existante.
- Dans WSL, on ne lance jamais `rm` : uniquement la commande de nettoyage propre à l'outil (`npm cache clean --force`…).

## Conventions

- Messages de commit : voir `docs/COMMITS.md` (Conventional Commits, en anglais, impératif, 72 caractères max).
- Messages affichés à l'utilisateur : en anglais, phrases courtes, disent ce qui a été fait **et** ce qui ne l'a pas été.
- Chaque fonctionnalité arrive avec ses tests ; les tests ne doivent pas dépendre de Windows (utiliser les doubles de `internal/platform`).

## Pièges connus

- `wsl compact --apply` exige un terminal administrateur : les tests utilisent un faux compacteur.
- `--wsl` démarre les distributions arrêtées : ne l'active pas dans les tests d'intégration.

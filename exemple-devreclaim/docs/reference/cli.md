# Référence de la ligne de commande

> [!NOTE]
> **Exemple pédagogique** — type **référence** ([howtodoc, B.5](../../../README.md#b5-la-référence)) : chaque commande a la même structure (usage, description, options, exemple), sans conseil ni tutoriel. Dans un vrai projet, cette page serait idéalement générée depuis l'aide de la CLI (`devreclaim <commande> --help`).

| Commande | Rôle | Modifie le disque ? |
| --- | --- | --- |
| [`scan`](#devreclaim-scan) | Lister les artefacts et caches reconstructibles | Non |
| [`clean`](#devreclaim-clean) | Nettoyer ce que `scan` trouve | Seulement avec `--apply` |
| [`wsl status`](#devreclaim-wsl-status) | Taille des disques WSL2 et gain estimé | Non |
| [`wsl compact`](#devreclaim-wsl-compact) | Réduire le disque virtuel d'une distribution | Seulement avec `--apply` |
| [`version`](#devreclaim-version) | Afficher la version | Non |

## `devreclaim scan`

```text
devreclaim scan [--root <dossier>]... [--min-size <taille>] [--category <catégorie>] [--wsl] [--json]
```

Trouve les artefacts de build et les caches de paquets qui peuvent être reconstruits. Lecture seule.

| Option | Type | Défaut | Description |
| --- | --- | --- | --- |
| `--root` | chemin, répétable | dossier courant | Dossier à scanner |
| `--min-size` | taille | `50MB` | Masque les résultats plus petits (unités en base 1024 : `KB`, `MB`, `GB`, `TB`) |
| `--category` | `project-artifacts` \| `package-caches` | toutes | Limite le scan à une [catégorie](categories.md) |
| `--wsl` | booléen | `false` | Inspecte aussi l'intérieur des distributions WSL (démarre celles qui sont arrêtées) |
| `--json` | booléen | `false` | Sortie JSON (voir [Sortie JSON](#sortie-json)) |

```powershell
devreclaim scan --root D:\code --root C:\Users\<toi>\Projets --min-size 200MB
```

## `devreclaim clean`

```text
devreclaim clean [options de scan] [--older-than <durée>] [--apply] [--yes] [--trash | --delete] [--include-medium-risk]
```

Construit un plan avec les éléments reconstructibles, l'affiche, et ne l'exécute qu'avec `--apply`.

| Option | Type | Défaut | Description |
| --- | --- | --- | --- |
| `--root`, `--min-size`, `--category`, `--wsl`, `--json` | | | Comme pour [`scan`](#devreclaim-scan) |
| `--older-than` | durée | aucune | Seulement les projets non modifiés depuis cette durée : `30d`, `2w`, ou une durée Go (`72h`) |
| `--apply` | booléen | `false` | Exécute le plan ; sans elle, simulation uniquement |
| `--yes` | booléen | `false` | Pas de demande de confirmation |
| `--trash` | booléen | activé | Envoie les dossiers à la Corbeille |
| `--delete` | booléen | `false` | Supprime définitivement ; incompatible avec `--trash` |
| `--include-medium-risk` | booléen | `false` | Inclut les éléments à risque moyen (caches Gradle, Maven) |

Contraintes :

- `--trash` et `--delete` ne peuvent pas être utilisées ensemble.
- `--json` avec `--apply` exige `--yes` (personne ne peut répondre à la confirmation).

```powershell
devreclaim clean --older-than 30d --apply
```

## `devreclaim wsl status`

```text
devreclaim wsl status [--json]
```

Affiche chaque disque virtuel WSL2 et l'espace qui pourrait en être récupéré. Lecture seule ; lire l'espace utilisé démarre les distributions arrêtées.

| Option | Type | Défaut | Description |
| --- | --- | --- | --- |
| `--json` | booléen | `false` | Sortie JSON |

## `devreclaim wsl compact`

```text
devreclaim wsl compact (--distro <nom> | --all) [--method <méthode>] [--apply] [--yes]
```

Réduit le disque virtuel d'une ou plusieurs distributions WSL2. Simulation sans `--apply` ; `--apply` exige un terminal administrateur.

| Option | Type | Défaut | Description |
| --- | --- | --- | --- |
| `--distro` | texte | — | Nom de la distribution (obligatoire si `--all` est absent) |
| `--all` | booléen | `false` | Toutes les distributions WSL2 compatibles |
| `--method` | `auto` \| `optimize-vhd` \| `diskpart` | `auto` | Méthode de compaction ; `auto` utilise `Optimize-VHD` si Hyper-V est disponible, sinon `diskpart` |
| `--apply` | booléen | `false` | Exécute la compaction |
| `--yes` | booléen | `false` | Pas de demande de confirmation |

Étapes exécutées avec `--apply` : `fstrim -av` dans la distribution (un échec ne donne qu'un avertissement), `wsl --shutdown`, compaction, mesure de la taille avant et après.

## `devreclaim version`

```text
devreclaim version
```

Affiche la version de devreclaim.

## Codes de sortie

| Code | Signification |
| --- | --- |
| `0` | Succès (y compris une simulation, ou « rien à nettoyer ») |
| `1` | Erreur : option invalide, élément impossible à nettoyer, compaction échouée |
| `3` | Droits administrateur nécessaires (`wsl compact --apply` hors terminal administrateur) |

## Sortie JSON

`scan --json` et `wsl status --json` produisent un rapport versionné :

| Champ | Type | Description |
| --- | --- | --- |
| `schemaVersion` | entier | Version du format (actuellement `1`) ; change si la forme de la sortie change |
| `tool` | texte | Toujours `"devreclaim"` |
| `version` | texte | Version de l'outil |
| `generatedAt` | date ISO 8601 (UTC) | Date du scan |
| `summary.totalBytes` | entier | Taille totale des éléments trouvés |
| `summary.reclaimableBytes` | entier | Espace récupérable estimé |
| `summary.candidates` | entier | Nombre d'éléments |
| `candidates` | tableau | Les éléments, du plus gros gain au plus petit |
| `warnings` | tableau de textes | Scanners qui n'ont pas pu démarrer |

`clean --json` produit `schemaVersion`, `dryRun`, `mode`, `plan` et `results`.

## Fichiers

| Chemin | Contenu |
| --- | --- |
| `%LOCALAPPDATA%\devreclaim\logs\AAAA-MM-JJ.jsonl` | Journal : une ligne JSON par élément nettoyé ou disque compacté |

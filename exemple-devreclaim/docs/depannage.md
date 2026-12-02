# Dépannage

> [!NOTE]
> **Exemple pédagogique** — page de **dépannage** ([howtodoc, F.6](../../README.md#f6-documenter-la-configuration-et-les-erreurs) et [L.10](../../README.md#l10-page-de-dépannage)) : chaque titre est le message d'erreur **exact**, pour qu'on le trouve avec Ctrl+F ou un moteur de recherche.

Cherche ton message d'erreur avec Ctrl+F. Les messages de devreclaim sont affichés en anglais, précédés de `error:`.

## `devreclaim` n'est pas reconnu

**Cause :** le dossier où `go install` place les binaires n'est pas dans ton `PATH`.

**Solution :** ajoute `%USERPROFILE%\go\bin` à ton `PATH` (Paramètres > Système > Informations système > Paramètres système avancés > Variables d'environnement), puis ouvre un nouveau terminal.

## `administrator rights are required: reopen the terminal as administrator`

**Cause :** `wsl compact --apply` a besoin de droits administrateur. Le programme s'arrête avec le code `3`.

**Solution :** ferme le terminal, rouvre-le avec clic droit > **Exécuter en tant qu'administrateur**, et relance la commande.

## `choose what to compact: --distro <name> or --all`

**Cause :** `wsl compact` a reçu ni `--distro` ni `--all`, ou les deux.

**Solution :** précise une seule des deux options. `devreclaim wsl status` liste les noms des distributions.

## `the virtual disk of <distro> is sparse`

**Cause :** le disque est en mode *sparse* : il rétrécit déjà seul et `Optimize-VHD` ne fonctionne pas dessus.

**Solution :** en général, rien à faire. Pour compacter quand même, désactive le mode sparse toi-même, puis relance :

```powershell
wsl --manage <distro> --set-sparse false
```

## `diskpart cannot read the path`

Message complet : `diskpart cannot read the path "…" (non-ASCII characters): use --method optimize-vhd`.

**Cause :** le chemin du disque virtuel contient des caractères accentués (souvent ton nom d'utilisateur), que `diskpart` ne sait pas lire.

**Solution :** utilise `--method optimize-vhd`. Cette méthode exige Hyper-V, qui n'existe pas sous Windows Famille ; dans ce cas, déplace la distribution vers un chemin sans accents (`wsl --export` puis `wsl --import`).

## `not enough free disk space for compaction`

**Cause :** la compaction a besoin d'espace temporaire : au moins 1 Go, ou 10 % de la taille du disque virtuel.

**Solution :** libère de la place sur le disque, par exemple avec `devreclaim clean --apply`, vide la Corbeille, puis recommence.

## `--json with --apply needs --yes`

**Cause :** en mode JSON, personne ne peut répondre à la demande de confirmation.

**Solution :** ajoute `--yes`, après avoir vérifié le plan avec `devreclaim clean --json` (sans `--apply`).

## Le disque `C:` n'a pas récupéré de place après `clean`

**Cause :** les dossiers sont dans la Corbeille, qui occupe toujours le disque.

**Solution :** vide la Corbeille une fois que tu as vérifié que tes projets se reconstruisent correctement.

## Toujours bloqué ?

Ouvre une [issue](https://github.com/LoicRU/devreclaim/issues) avec la sortie de `devreclaim version`, ta version de Windows, la commande lancée et la sortie complète.

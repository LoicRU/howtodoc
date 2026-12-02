# Compacter un disque WSL

> [!NOTE]
> **Exemple pédagogique** — type **guide pratique** ([howtodoc, B.4](../../../README.md#b4-le-guide-pratique-how-to)) : un objectif, des étapes numérotées, les variantes réelles, une vérification à la fin. Le « pourquoi » est laissé à l'explication.

Ce guide explique comment rendre à Windows la place libérée à l'intérieur d'une distribution WSL2. Tu en as besoin quand tu as supprimé des fichiers dans la distribution, mais que son disque virtuel (`ext4.vhdx`) garde la même taille sur `C:`.

## Avant de commencer

- Un **terminal PowerShell ouvert en tant qu'administrateur** (clic droit sur Terminal > **Exécuter en tant qu'administrateur**). devreclaim ne demande jamais l'élévation lui-même.
- **Enregistre ton travail dans toutes les distributions** : la compaction lance `wsl --shutdown`, qui les arrête toutes.
- (Facultatif mais conseillé) Une sauvegarde de la distribution :

  ```powershell
  wsl --export Ubuntu C:\Sauvegardes\ubuntu.tar
  ```

## Étapes

1. Repère la distribution à compacter et le gain estimé :

   ```powershell
   devreclaim wsl status
   ```

   La colonne **RECLAIMABLE (est.)** donne l'espace récupérable estimé pour chaque distribution.

2. Affiche le plan de compaction (rien n'est modifié) :

   ```powershell
   devreclaim wsl compact --distro Ubuntu
   ```

   Sortie d'exemple :

   ```text
   Ubuntu
     disk:   C:\Users\<toi>\AppData\Local\wsl\{...}\ext4.vhdx (48.2 GB)
     method: optimize-vhd
     1. fstrim -av inside Ubuntu (free blocks, a failure only warns)
     2. wsl --shutdown (stops every WSL distro)
     3. compact C:\Users\<toi>\AppData\Local\wsl\{...}\ext4.vhdx with optimize-vhd
     4. measure the size before and after

   Dry run: nothing was changed. Add --apply, from a terminal opened as administrator.
   ```

3. Lance la compaction :

   ```powershell
   devreclaim wsl compact --distro Ubuntu --apply
   ```

   Réponds `y` à la confirmation. La durée dépend de la taille du disque (de quelques secondes à plusieurs minutes).

> [!NOTE]
> **Sans Hyper-V (Windows Famille) :** la méthode `auto` choisit `diskpart` à la place d'`Optimize-VHD`. Tu n'as rien à changer. Si le chemin du disque contient des caractères non ASCII (accents dans ton nom d'utilisateur), `diskpart` ne sait pas le lire : voir le [dépannage](../depannage.md#diskpart-cannot-read-the-path).

> [!NOTE]
> **Plusieurs distributions :** remplace `--distro Ubuntu` par `--all` pour compacter toutes les distributions WSL2 compatibles.

## Vérifier

La dernière ligne indique la taille avant et après, mesurées réellement :

```text
ok Ubuntu: 48.2 GB -> 21.7 GB, reclaimed 26.5 GB
```

Si devreclaim affiche `Compaction ran, but little space was recovered`, la compaction a fonctionné mais la distribution n'avait presque pas de blocs libres : supprime d'abord des fichiers à l'intérieur (voir [Nettoyer les caches dans WSL](nettoyer-les-caches-dans-wsl.md)), puis recommence.

## Distributions refusées

devreclaim refuse de compacter, avant toute action :

| Cas | Pourquoi | Que faire |
| --- | --- | --- |
| Distribution `docker-desktop` | Gérée par Docker Desktop | Utilise les options de nettoyage de Docker Desktop |
| Distribution WSL1 | Pas de disque virtuel | Rien : il n'y a rien à compacter |
| Disque *sparse* | Il rétrécit déjà seul | Voir le [dépannage](../depannage.md#the-virtual-disk-of-distro-is-sparse) |
| Trop peu d'espace libre sur `C:` | La compaction a besoin de place temporaire | Libère au moins 1 Go (ou 10 % de la taille du disque) |

## Voir aussi

- [Référence : `devreclaim wsl compact`](../reference/cli.md#devreclaim-wsl-compact)
- [Pourquoi le disque WSL ne rétrécit pas seul](../explications/modele-de-securite.md#pourquoi-le-disque-wsl-ne-rétrécit-pas-seul)

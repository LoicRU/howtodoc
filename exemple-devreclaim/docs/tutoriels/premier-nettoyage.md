# Tutoriel : ton premier nettoyage

> [!NOTE]
> **Exemple pédagogique** — type **tutoriel** ([howtodoc, B.3](../../../README.md#b3-le-tutoriel)) : un seul chemin, un résultat concret, le résultat attendu après chaque étape, aucune option superflue.

Dans ce tutoriel, tu vas scanner ton dossier de projets, lire le rapport de devreclaim, puis envoyer à la Corbeille les dossiers qui peuvent être reconstruits. À la fin, tu auras récupéré de la place et tu sauras restaurer un dossier si besoin.

Durée : 15 minutes. Rien n'est supprimé définitivement pendant ce tutoriel.

## Prérequis

- Windows 10 ou 11.
- [Go](https://go.dev/dl/) 1.27 ou plus récent (devreclaim n'a pas encore de version publiée : on l'installe depuis les sources).
- Un dossier qui contient quelques projets (par exemple `C:\Users\<toi>\Projets`).

## Étape 1 : installer devreclaim

Dans un terminal PowerShell :

```powershell
go install github.com/LoicRU/devreclaim/cmd/devreclaim@latest
devreclaim version
```

La seconde commande affiche le numéro de version. Si `devreclaim` est introuvable, voir le [dépannage](../depannage.md#devreclaim-nest-pas-reconnu).

## Étape 2 : scanner ton dossier de projets

Place-toi dans ton dossier de projets et lance un scan des artefacts de projets :

```powershell
cd C:\Users\<toi>\Projets
devreclaim scan --category project-artifacts
```

Le scan est en **lecture seule** : il ne modifie rien. Tu obtiens un tableau trié par taille récupérable (sortie d'exemple) :

```text
NAME                           SIZE       RECLAIMABLE (est.)   NOTE
site-vitrine/node_modules      812.4 MB   812.4 MB
api-reservation/target         1.2 GB     1.2 GB
vieux-script/.venv             254.0 MB   0 B                  no requirements file: not counted

Total: 2.2 GB, reclaimable (estimate): 2.0 GB

Read-only scan: nothing was deleted. Sizes are logical sizes.
```

## Étape 3 : lire le rapport

- **SIZE** est la taille du dossier.
- **RECLAIMABLE (est.)** est ce que devreclaim considère comme récupérable **sans risque**.
- Une ligne à `0 B` avec une **NOTE** n'est pas comptée : ici, le dossier `.venv` n'a pas de fichier de dépendances à côté, donc devreclaim ne peut pas garantir que tu sauras le recréer.

Tu n'as rien à faire pour ces lignes : `clean` les ignorera.

## Étape 4 : voir le plan de nettoyage

```powershell
devreclaim clean --category project-artifacts
```

Sans `--apply`, `clean` affiche seulement ce qu'il **ferait** (sortie d'exemple) :

```text
NAME                        RECLAIMABLE (est.)   RISK   ACTION
api-reservation/target      1.2 GB               low    Recycle Bin
site-vitrine/node_modules   812.4 MB             low    Recycle Bin

2 item(s), 2.0 GB reclaimable (estimate)

Dry run: nothing was deleted. Add --apply to clean.
```

Vérifie la liste. Si un projet doit rester intact, déplace-le hors du dossier scanné ou relance avec `--root` sur un dossier plus précis.

## Étape 5 : nettoyer

```powershell
devreclaim clean --category project-artifacts --apply
```

devreclaim affiche le même plan, puis te demande confirmation :

```text
Clean 2 item(s), 2.0 GB, to the Recycle Bin? [y/N]
```

Tape `y` puis Entrée. Chaque dossier est revérifié juste avant d'être envoyé à la Corbeille, puis une ligne `ok` s'affiche par dossier, avec le chemin du journal à la fin.

## Étape 6 : vérifier et, si besoin, restaurer

1. Ouvre la **Corbeille** de Windows : les dossiers `target` et `node_modules` y sont.
2. Pour reconstruire un projet, utilise sa commande habituelle : `npm ci` dans `site-vitrine`, `cargo build` dans `api-reservation`.
3. Pour annuler, fais un clic droit sur un dossier dans la Corbeille, puis **Restaurer**.

## Ce que tu as fait

Tu as scanné tes projets en lecture seule, lu un rapport qui distingue la taille brute de l'espace réellement récupérable, vérifié un plan de nettoyage, puis récupéré de la place de façon **réversible**.

## Et maintenant ?

- Pour nettoyer aussi les caches de npm, pip ou Go : relance les étapes 2 à 5 sans `--category`.
- Pour réduire un disque WSL2 : [Compacter un disque WSL](../guides/compacter-un-disque-wsl.md).
- Pour comprendre toutes les vérifications faites avant une suppression : [Modèle de sécurité](../explications/modele-de-securite.md).

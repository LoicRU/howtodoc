# Exemple complet : la documentation de devreclaim

> [!NOTE]
> **Exemple pédagogique.** Ce dossier montre à quoi ressemble une documentation organisée selon le guide [howtodoc](../README.md). Il s'appuie sur un vrai projet public, [devreclaim](https://github.com/LoicRU/devreclaim) : un outil en ligne de commande qui montre ce qui remplit le disque d'un développeur sous Windows (artefacts de projets, caches de paquets, disques WSL) et le nettoie sans danger.
>
> Le contenu (commandes, options, garde-fous) a été relevé dans le code de devreclaim au commit `f70ec9f` (novembre 2026). Les **sorties de terminal** montrées dans les pages sont **illustratives** : leur format suit le code, mais les chemins et les tailles sont inventés. Ce n'est pas la documentation officielle du projet.

## Ce que contient l'exemple

```text
exemple-devreclaim/
├── AGENTS.md                              # instructions pour les agents IA        → guide, I
├── CHANGELOG.md                           # historique des versions                 → guide, E.2
└── docs/
    ├── index.md                           # page d'accueil et orientation           → guide, D.2
    ├── tutoriels/
    │   └── premier-nettoyage.md           # TUTORIEL : apprendre en faisant         → guide, B.3
    ├── guides/
    │   ├── compacter-un-disque-wsl.md     # GUIDE PRATIQUE : un objectif précis     → guide, B.4
    │   └── nettoyer-les-caches-dans-wsl.md
    ├── reference/
    │   ├── cli.md                         # RÉFÉRENCE : commandes, options, codes   → guide, B.5
    │   └── categories.md
    ├── explications/
    │   └── modele-de-securite.md          # EXPLICATION : le pourquoi               → guide, B.6
    ├── adr/
    │   ├── README.md                      # index des décisions                     → guide, G.4
    │   └── 0001-corbeille-par-defaut.md   # ADR                                     → guide, G
    └── depannage.md                       # erreurs fréquentes                      → guide, F.6
```

## Comment le lire

Commence par [`docs/index.md`](docs/index.md), comme le ferait un utilisateur. Puis compare deux pages qui parlent **du même sujet** sous deux angles différents, c'est là que les quatre types prennent leur sens :

| Sujet | Tutoriel | Guide pratique | Référence | Explication |
| --- | --- | --- | --- | --- |
| Nettoyer | [Premier nettoyage](docs/tutoriels/premier-nettoyage.md) | [Nettoyer dans WSL](docs/guides/nettoyer-les-caches-dans-wsl.md) | [`clean`](docs/reference/cli.md#devreclaim-clean) | [Modèle de sécurité](docs/explications/modele-de-securite.md) |
| Disque WSL | — | [Compacter un disque WSL](docs/guides/compacter-un-disque-wsl.md) | [`wsl compact`](docs/reference/cli.md#devreclaim-wsl-compact) | [Pourquoi le disque ne rétrécit pas](docs/explications/modele-de-securite.md#pourquoi-le-disque-wsl-ne-rétrécit-pas-seul) |

À observer en particulier :

- Le **tutoriel** suit un seul chemin et ne cite que les options nécessaires ; la **référence** les liste toutes, dans un format identique.
- Le **guide pratique** commence par l'objectif et finit par une vérification ; il renvoie vers l'explication au lieu de la recopier.
- L'**explication** dit *pourquoi* l'outil refuse certaines actions ; l'**ADR** garde la trace d'une décision précise et des options écartées.
- `AGENTS.md` ne répète pas la doc utilisateur : il donne les commandes et règles utiles à quelqu'un (ou un agent) qui **modifie** le code.

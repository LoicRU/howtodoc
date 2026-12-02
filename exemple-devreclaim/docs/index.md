# Documentation de devreclaim

> [!NOTE]
> **Exemple pédagogique** — page d'accueil d'une documentation ([howtodoc, D.2](../../README.md#d2-la-page-daccueil-de-la-doc)). Elle oriente, elle ne détaille rien.

devreclaim montre ce qui remplit ton disque de développeur sous Windows (dossiers de build, caches de paquets, disques WSL2) et récupère cette place **sans danger** : rien n'est supprimé sans `--apply`, et les dossiers partent à la Corbeille.

## Par où commencer

| Je veux… | Va à… |
| --- | --- |
| Essayer l'outil pour la première fois | [Tutoriel : ton premier nettoyage](tutoriels/premier-nettoyage.md) |
| Réduire un disque WSL2 qui a trop grossi | [Compacter un disque WSL](guides/compacter-un-disque-wsl.md) |
| Nettoyer les caches à l'intérieur de WSL | [Nettoyer les caches dans WSL](guides/nettoyer-les-caches-dans-wsl.md) |
| Connaître toutes les commandes et options | [Référence de la ligne de commande](reference/cli.md) |
| Savoir ce que chaque catégorie peut supprimer | [Référence des catégories](reference/categories.md) |
| Comprendre comment l'outil évite les erreurs | [Modèle de sécurité](explications/modele-de-securite.md) |
| Résoudre une erreur | [Dépannage](depannage.md) |

## Toute la documentation

**Tutoriels** : pour apprendre en faisant.

- [Ton premier nettoyage](tutoriels/premier-nettoyage.md) : scanner un dossier de projets, lire le rapport, nettoyer en toute sécurité (15 minutes).

**Guides pratiques** : pour accomplir une tâche précise.

- [Compacter un disque WSL](guides/compacter-un-disque-wsl.md)
- [Nettoyer les caches dans WSL](guides/nettoyer-les-caches-dans-wsl.md)

**Référence** : pour consulter un détail exact.

- [Ligne de commande](reference/cli.md) : commandes, options, codes de sortie, sortie JSON.
- [Catégories](reference/categories.md) : ce qui est détecté, ce qui est compté, comment c'est nettoyé.

**Explications** : pour comprendre les choix.

- [Modèle de sécurité](explications/modele-de-securite.md)
- [Décisions d'architecture (ADR)](adr/README.md)

## Obtenir de l'aide

Consulte d'abord le [dépannage](depannage.md). Sinon, ouvre une [issue](https://github.com/LoicRU/devreclaim/issues) avec la sortie de `devreclaim version` et la commande lancée.

# Le modèle de sécurité de devreclaim

> [!NOTE]
> **Exemple pédagogique** — type **explication** ([howtodoc, B.6](../../../README.md#b6-lexplication)) : le contexte, les raisons, les compromis. Aucune instruction pas à pas : elles sont dans les guides.

Un outil qui supprime des dossiers récursivement sur la machine d'un développeur a droit à **zéro erreur** : une seule suppression de trop (un dossier de travail non commité, une clé SSH) suffit à perdre la confiance pour toujours. Cette page explique les choix qui découlent de ce constat.

## Le principe : prouver que c'est reconstructible

devreclaim ne cherche pas « ce qui est gros », mais « ce qui est gros **et** peut être reconstruit à l'identique ». C'est pour cela qu'un dossier n'est jamais jugé seul : `node_modules` n'est compté que si un lockfile l'accompagne, `build` seulement s'il est ignoré par Git, `.venv` seulement si un fichier de dépendances existe (voir la [référence des catégories](../reference/categories.md)).

Conséquence assumée : devreclaim **sous-estime** volontairement l'espace récupérable. Un dossier douteux est affiché avec une note, mais pas compté ni nettoyé. Un chiffre plus petit mais vrai vaut mieux qu'un chiffre impressionnant qui pousse à supprimer quelque chose d'irremplaçable.

## Trois barrières avant une suppression

```mermaid
flowchart LR
    S["scan<br/>lecture seule"] --> P["plan<br/>simulation par défaut"]
    P -->|--apply + confirmation| V["revérification<br/>juste avant chaque dossier"]
    V -->|OK| C["Corbeille<br/>+ journal"]
    V -->|échec| X["ignoré"]
```

1. **La simulation par défaut.** `clean` sans `--apply` ne fait qu'afficher le plan. Il faut deux gestes volontaires (l'option, puis la confirmation) pour agir.
2. **La revérification au dernier moment.** Entre le scan et la suppression, le disque a pu changer. Juste avant chaque dossier, devreclaim vérifie de nouveau que : le chemin est un vrai dossier atteint sans lien ni jonction ; il est strictement à l'intérieur d'un dossier scanné ; ce n'est pas (et il ne contient pas) un dossier protégé (racine du disque, Windows, Program Files, ton dossier utilisateur, Documents, Bureau…) ; aucun composant `.git`, `.ssh` ou `.gnupg` n'apparaît dans le chemin ; les fichiers du projet (lockfile, `package.json`…) sont toujours là.
3. **La réversibilité.** Les dossiers vont à la Corbeille par défaut. La suppression définitive (`--delete`) existe, mais il faut la demander explicitement. Ce choix est détaillé dans l'[ADR-0001](../adr/0001-corbeille-par-defaut.md).

Enfin, chaque action est écrite dans un **journal** (`%LOCALAPPDATA%\devreclaim\logs\`). Si le journal ne peut pas être écrit, le nettoyage s'arrête : une suppression sans trace n'est pas acceptable.

## Déléguer aux outils quand c'est possible

Pour les caches de paquets, devreclaim préfère lancer la commande officielle de l'outil (`npm cache clean --force`, `go clean -cache`…) plutôt que de supprimer le dossier lui-même. L'outil connaît son propre format de cache mieux que quiconque. Seule une courte liste blanche de programmes peut être lancée.

## Pourquoi le disque WSL ne rétrécit pas seul

Une distribution WSL2 stocke ses fichiers dans un disque virtuel (`ext4.vhdx`). Ce fichier **grandit** quand la distribution a besoin de place, mais **ne rétrécit pas** quand tu supprimes des fichiers à l'intérieur : Windows ne sait pas quels blocs Linux a libérés.

La compaction se fait donc en deux temps : `fstrim` dans la distribution signale les blocs libres, puis Windows réécrit le disque virtuel sans eux (`Optimize-VHD`, ou `diskpart` sans Hyper-V). Cela exige d'arrêter WSL (`wsl --shutdown`) et des droits administrateur.

devreclaim ne s'élève **jamais** lui-même en administrateur : il s'arrête avec le code `3` et te laisse ouvrir un terminal administrateur. Une élévation automatique serait plus pratique, mais une action administrateur doit rester une décision visible de l'utilisateur.

Les disques *sparse* (une option récente de WSL) rétrécissent déjà seuls, et `Optimize-VHD` ne fonctionne pas dessus : devreclaim refuse donc de les compacter plutôt que de lancer une opération inutile.

Enfin, si la compaction récupère moins de 5 % de place, devreclaim le **dit** au lieu d'afficher un succès neutre : un outil honnête sur ses limites inspire plus confiance qu'un outil qui annonce toujours une réussite.

## Dans les distributions WSL

Avec `--wsl`, devreclaim agit à l'intérieur de Linux, où il connaît moins bien l'environnement. Les règles sont donc plus strictes : uniquement la commande officielle de chaque outil, lancée par `wsl.exe -d <distro> --`, et **jamais** `rm`. Les caches sans commande officielle (cargo, Gradle, Maven) sont affichés mais jamais nettoyés. Pour snap, seule une révision désactivée peut être retirée, et seulement si une autre révision active existe : retirer la dernière désinstallerait le logiciel.

## Ce que devreclaim ne fait pas

- **Aucun accès réseau** pour scanner ou nettoyer, **aucune télémétrie.**
- Pas de nettoyage des images et volumes Docker (pas encore).
- Pas de « nettoyage intelligent » de fichiers personnels : uniquement des catégories connues et reconstructibles.

## Pour aller plus loin

- [Tutoriel : ton premier nettoyage](../tutoriels/premier-nettoyage.md), pour voir ces barrières en action.
- [ADR-0001 : la Corbeille par défaut](../adr/0001-corbeille-par-defaut.md).

# ADR-0001 : Envoyer les dossiers à la Corbeille par défaut

> [!NOTE]
> **Exemple pédagogique** — **ADR** au format MADR simplifié ([howtodoc, G](../../../README.md#g-documenter-les-décisions-adr)). Il reconstitue une décision réelle du plan de devreclaim (révision du 2026-10-19), rédigée ici sous forme d'ADR.

- **Statut :** Accepté
- **Date :** 2026-10-19
- **Décideurs :** mainteneur du projet

## Contexte

devreclaim supprime des dossiers récursivement. En v0.1, c'est un binaire neuf, non signé, sans historique ni utilisateurs : personne n'a de raison de lui faire confiance. Une seule suppression erronée lors d'une première utilisation (bug de détection, lien symbolique inattendu, projet sans lockfile) détruirait cette confiance définitivement.

La suppression définitive est plus rapide et libère la place immédiatement. Envoyer à la Corbeille est plus lent sur de gros dossiers comme `node_modules` (des dizaines de milliers de fichiers), et la place n'est réellement libérée qu'une fois la Corbeille vidée.

## Options envisagées

1. **Suppression définitive par défaut** — rapide, place libérée tout de suite / irréversible : une erreur est définitive.
2. **Corbeille par défaut, suppression définitive sur demande (`--delete`)** — réversible, l'utilisateur peut restaurer / plus lent, la place n'est libérée qu'après avoir vidé la Corbeille.
3. **Sauvegarde dans un dossier interne avant suppression** — réversible et contrôlé / double l'espace utilisé pendant l'opération, ce qui va à l'encontre du but de l'outil.

## Décision

Nous envoyons les dossiers **à la Corbeille par défaut** (option 2). La suppression définitive reste disponible avec `--delete`, demandée explicitement, et la confirmation l'annonce clairement (`PERMANENTLY (no way back)`).

## Conséquences

- ✅ Toute erreur de la v0.1 est récupérable par l'utilisateur, avec un geste qu'il connaît déjà (Restaurer depuis la Corbeille).
- ✅ Le message « rien n'est perdu » devient un argument de confiance dans le README.
- ⚠️ Le nettoyage est plus lent, et l'espace n'est libéré qu'après avoir vidé la Corbeille : il faut l'expliquer dans le tutoriel.
- ⚠️ Les caches nettoyés par leur propre commande (`npm cache clean`…) ne passent pas par la Corbeille : la doc doit le préciser.
- 🔁 À réexaminer quand l'outil aura un historique d'utilisation sans incident : un nouvel ADR pourra alors remplacer celui-ci.

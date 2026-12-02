# Nettoyer les caches dans WSL

> [!NOTE]
> **Exemple pédagogique** — type **guide pratique** ([howtodoc, B.4](../../../README.md#b4-le-guide-pratique-how-to)).

Ce guide explique comment supprimer les caches de paquets (npm, pip, Go…) et les anciennes révisions snap **à l'intérieur** de tes distributions WSL2, puis rendre cette place à Windows.

## Avant de commencer

- devreclaim installé (voir le [tutoriel](../tutoriels/premier-nettoyage.md#étape-1--installer-devreclaim)).
- Les distributions arrêtées **seront démarrées** pour être inspectées.

## Étapes

1. Affiche ce qui peut être nettoyé dans les distributions :

   ```powershell
   devreclaim scan --wsl --category package-caches
   ```

   Les lignes des distributions sont préfixées par leur nom (`Ubuntu: npm`, `Ubuntu: pip`…).

2. Affiche le plan :

   ```powershell
   devreclaim clean --wsl --category package-caches
   ```

   La colonne **ACTION** montre la commande exacte qui sera lancée dans la distribution, par exemple `npm cache clean --force`.

3. Nettoie :

   ```powershell
   devreclaim clean --wsl --category package-caches --apply
   ```

4. Rends la place à Windows : le disque virtuel ne rétrécit pas tout seul. Suis [Compacter un disque WSL](compacter-un-disque-wsl.md).

## Ce qui n'est pas nettoyé

- Les caches **sans commande de nettoyage officielle** (cargo, Gradle, Maven) sont listés mais jamais supprimés dans WSL : devreclaim ne lance jamais `rm` dans une distribution.
- Une révision snap n'est proposée que si elle est **désactivée** et qu'une autre révision du même snap est active. Supprimer la dernière révision désinstallerait le snap.
- Les images et volumes Docker ne sont pas encore gérés.

## Voir aussi

- [Référence des catégories](../reference/categories.md)
- [Modèle de sécurité : dans les distributions WSL](../explications/modele-de-securite.md#dans-les-distributions-wsl)

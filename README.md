# howtodoc — Écrire une vraie bonne documentation

> Guide de référence, du débutant à l'avancé, pour documenter un projet logiciel au-delà du README : les quatre types de documentation, l'écriture claire, l'organisation d'un dossier `docs/`, les fichiers standards d'un dépôt, la doc dans le code, les décisions d'architecture, les diagrammes, la doc pour les agents IA, la publication d'un site et la maintenance « docs as code ». Chaque section se lit indépendamment.

Ce guide fait partie d'une série : [howtogit](https://github.com/LoicRU/howtogit) (l'outil), [howtocommit](https://github.com/LoicRU/howtocommit) (l'historique et les pull requests), [howtoreadme](https://github.com/LoicRU/howtoreadme) (la vitrine du projet) et **howtodoc** (tout le reste de la documentation).

## Comment utiliser ce guide

| Je veux… | Va à… |
| --- | --- |
| Savoir pourquoi et pour qui documenter | [A. Comprendre la documentation](#a-comprendre-la-documentation) |
| Savoir **quel genre de page** écrire | [B. Les quatre types de documentation](#b-les-quatre-types-de-documentation) |
| Écrire des phrases claires et efficaces | [C. Écrire clairement](#c-écrire-clairement) |
| Organiser un dossier `docs/` | [D. Structurer une documentation](#d-structurer-une-documentation) |
| Ajouter `CHANGELOG`, `CONTRIBUTING`, `SECURITY`… | [E. Les fichiers standards d'un dépôt](#e-les-fichiers-standards-dun-dépôt) |
| Bien commenter mon code, générer une référence d'API | [F. La documentation dans le code](#f-la-documentation-dans-le-code) |
| Garder la trace d'un choix technique | [G. Documenter les décisions (ADR)](#g-documenter-les-décisions-adr) |
| Faire des schémas maintenables | [H. Les diagrammes](#h-les-diagrammes) |
| Écrire un `AGENTS.md` ou un `CLAUDE.md` | [I. La documentation pour les agents IA](#i-la-documentation-pour-les-agents-ia) |
| Publier un site de documentation | [J. Publier la documentation](#j-publier-la-documentation) |
| Empêcher la doc de devenir obsolète | [K. Docs as code : maintenir la documentation](#k-docs-as-code--maintenir-la-documentation) |
| Copier un modèle et l'adapter | [L. Templates prêts à copier](#l-templates-prêts-à-copier) |
| Voir une documentation complète, page par page | [L.11 Exemple complet](#l11-exemple-complet--la-doc-de-devreclaim) et le dossier [`exemple-devreclaim/`](exemple-devreclaim/) |
| Corriger une doc existante | [M. Erreurs fréquentes](#m-erreurs-fréquentes) et [N. Checklist finale](#n-checklist-finale) |

**Conventions du guide.**

- Les exemples de Markdown source sont placés dans un bloc **externe** de quatre backticks, pour que les backticks internes ne cassent pas l'affichage (principe expliqué dans [howtoreadme, C.8](https://github.com/LoicRU/howtoreadme#c8-erreurs-de-délimitation-et-backticks-imbriqués)).
- Les valeurs à remplacer sont écrites en `MAJUSCULES` ou entre chevrons : `OWNER`, `REPO`, `<ton-projet>`.
- « Doc » désigne toute documentation écrite pour des humains (ou des agents) qui utilisent, maintiennent ou font évoluer un projet.
- Les outils tiers (générateurs de sites, linters, actions GitHub) évoluent vite : les versions citées sont celles connues en décembre 2026, vérifie leur documentation avant de copier une configuration.

## Table des matières

- [Comment utiliser ce guide](#comment-utiliser-ce-guide)
- [A. Comprendre la documentation](#a-comprendre-la-documentation)
  - [A.1 Pourquoi documenter](#a1-pourquoi-documenter)
  - [A.2 Pour qui : les quatre lecteurs](#a2-pour-qui--les-quatre-lecteurs)
  - [A.3 README, docs, wiki, commentaires : qui fait quoi](#a3-readme-docs-wiki-commentaires--qui-fait-quoi)
  - [A.4 Les qualités d'une bonne documentation](#a4-les-qualités-dune-bonne-documentation)
  - [A.5 Combien documenter](#a5-combien-documenter)
- [B. Les quatre types de documentation](#b-les-quatre-types-de-documentation)
  - [B.1 Le cadre Diátaxis](#b1-le-cadre-diátaxis)
  - [B.2 La boussole : quel type écrire](#b2-la-boussole--quel-type-écrire)
  - [B.3 Le tutoriel](#b3-le-tutoriel)
  - [B.4 Le guide pratique (how-to)](#b4-le-guide-pratique-how-to)
  - [B.5 La référence](#b5-la-référence)
  - [B.6 L'explication](#b6-lexplication)
  - [B.7 Ne pas mélanger les types](#b7-ne-pas-mélanger-les-types)
- [C. Écrire clairement](#c-écrire-clairement)
  - [C.1 Écrire pour un lecteur précis](#c1-écrire-pour-un-lecteur-précis)
  - [C.2 Les règles de style essentielles](#c2-les-règles-de-style-essentielles)
  - [C.3 Les mots à éviter](#c3-les-mots-à-éviter)
  - [C.4 Les procédures (étapes numérotées)](#c4-les-procédures-étapes-numérotées)
  - [C.5 Les exemples de code](#c5-les-exemples-de-code)
  - [C.6 La terminologie et le glossaire](#c6-la-terminologie-et-le-glossaire)
  - [C.7 Écrire en français](#c7-écrire-en-français)
  - [C.8 Accessibilité et lecteurs internationaux](#c8-accessibilité-et-lecteurs-internationaux)
- [D. Structurer une documentation](#d-structurer-une-documentation)
  - [D.1 L'arborescence type d'un dossier docs](#d1-larborescence-type-dun-dossier-docs)
  - [D.2 La page d'accueil de la doc](#d2-la-page-daccueil-de-la-doc)
  - [D.3 Anatomie d'une bonne page](#d3-anatomie-dune-bonne-page)
  - [D.4 Navigation et liens](#d4-navigation-et-liens)
  - [D.5 Nommer les fichiers](#d5-nommer-les-fichiers)
  - [D.6 Quand découper une page](#d6-quand-découper-une-page)
- [E. Les fichiers standards d'un dépôt](#e-les-fichiers-standards-dun-dépôt)
  - [E.1 Vue d'ensemble](#e1-vue-densemble)
  - [E.2 CHANGELOG.md](#e2-changelogmd)
  - [E.3 CONTRIBUTING.md](#e3-contributingmd)
  - [E.4 SECURITY.md](#e4-securitymd)
  - [E.5 SUPPORT.md et CODE_OF_CONDUCT.md](#e5-supportmd-et-code_of_conductmd)
  - [E.6 LICENSE et CITATION.cff](#e6-license-et-citationcff)
  - [E.7 Modèles d'issues et de pull requests](#e7-modèles-dissues-et-de-pull-requests)
  - [E.8 Les fichiers par défaut pour tous tes dépôts](#e8-les-fichiers-par-défaut-pour-tous-tes-dépôts)
- [F. La documentation dans le code](#f-la-documentation-dans-le-code)
  - [F.1 Commentaire ou documentation ?](#f1-commentaire-ou-documentation-)
  - [F.2 Quand commenter, quand ne pas commenter](#f2-quand-commenter-quand-ne-pas-commenter)
  - [F.3 Les docstrings par langage](#f3-les-docstrings-par-langage)
  - [F.4 Générer une référence d'API](#f4-générer-une-référence-dapi)
  - [F.5 Documenter une API HTTP (OpenAPI)](#f5-documenter-une-api-http-openapi)
  - [F.6 Documenter la configuration et les erreurs](#f6-documenter-la-configuration-et-les-erreurs)
- [G. Documenter les décisions (ADR)](#g-documenter-les-décisions-adr)
  - [G.1 Qu'est-ce qu'un ADR](#g1-quest-ce-quun-adr)
  - [G.2 Quand en écrire un](#g2-quand-en-écrire-un)
  - [G.3 Le format de Nygard et MADR](#g3-le-format-de-nygard-et-madr)
  - [G.4 Statuts, numérotation et cycle de vie](#g4-statuts-numérotation-et-cycle-de-vie)
  - [G.5 ARCHITECTURE.md : la carte du code](#g5-architecturemd--la-carte-du-code)
- [H. Les diagrammes](#h-les-diagrammes)
  - [H.1 Diagrams as code](#h1-diagrams-as-code)
  - [H.2 Mermaid sur GitHub](#h2-mermaid-sur-github)
  - [H.3 Le modèle C4 : choisir le bon niveau de zoom](#h3-le-modèle-c4--choisir-le-bon-niveau-de-zoom)
  - [H.4 Règles pour un schéma lisible](#h4-règles-pour-un-schéma-lisible)
- [I. La documentation pour les agents IA](#i-la-documentation-pour-les-agents-ia)
  - [I.1 Pourquoi un fichier dédié](#i1-pourquoi-un-fichier-dédié)
  - [I.2 AGENTS.md, CLAUDE.md et les autres](#i2-agentsmd-claudemd-et-les-autres)
  - [I.3 Que mettre dedans](#i3-que-mettre-dedans)
  - [I.4 Ce qu'il ne faut pas y mettre](#i4-ce-quil-ne-faut-pas-y-mettre)
  - [I.5 llms.txt pour un site de documentation](#i5-llmstxt-pour-un-site-de-documentation)
  - [I.6 Garder ces fichiers à jour](#i6-garder-ces-fichiers-à-jour)
- [J. Publier la documentation](#j-publier-la-documentation)
  - [J.1 Rester dans le dépôt ou publier un site ?](#j1-rester-dans-le-dépôt-ou-publier-un-site-)
  - [J.2 Le wiki GitHub : quand l'utiliser](#j2-le-wiki-github--quand-lutiliser)
  - [J.3 Choisir un générateur de site](#j3-choisir-un-générateur-de-site)
  - [J.4 Héberger : GitHub Pages et Read the Docs](#j4-héberger--github-pages-et-read-the-docs)
  - [J.5 Versionner la documentation](#j5-versionner-la-documentation)
- [K. Docs as code : maintenir la documentation](#k-docs-as-code--maintenir-la-documentation)
  - [K.1 Le principe](#k1-le-principe)
  - [K.2 La doc fait partie de la pull request](#k2-la-doc-fait-partie-de-la-pull-request)
  - [K.3 Vérifier automatiquement : structure, style, liens](#k3-vérifier-automatiquement--structure-style-liens)
  - [K.4 Un workflow GitHub Actions complet](#k4-un-workflow-github-actions-complet)
  - [K.5 Tester les exemples de code](#k5-tester-les-exemples-de-code)
  - [K.6 Relire une page de documentation](#k6-relire-une-page-de-documentation)
  - [K.7 Lutter contre l'obsolescence](#k7-lutter-contre-lobsolescence)
  - [K.8 Recueillir les retours des lecteurs](#k8-recueillir-les-retours-des-lecteurs)
- [L. Templates prêts à copier](#l-templates-prêts-à-copier)
  - [L.1 Tutoriel](#l1-tutoriel)
  - [L.2 Guide pratique](#l2-guide-pratique)
  - [L.3 Page de référence](#l3-page-de-référence)
  - [L.4 Explication](#l4-explication)
  - [L.5 CHANGELOG.md](#l5-changelogmd)
  - [L.6 CONTRIBUTING.md](#l6-contributingmd)
  - [L.7 SECURITY.md](#l7-securitymd)
  - [L.8 ADR](#l8-adr)
  - [L.9 AGENTS.md](#l9-agentsmd)
  - [L.10 Page de dépannage](#l10-page-de-dépannage)
  - [L.11 Exemple complet : la doc de devreclaim](#l11-exemple-complet--la-doc-de-devreclaim)
- [M. Erreurs fréquentes](#m-erreurs-fréquentes)
  - [Avant / après](#avant--après)
- [N. Checklist finale](#n-checklist-finale)
- [O. Cas des étudiants et des projets d'équipe](#o-cas-des-étudiants-et-des-projets-déquipe)
- [P. Sources et limites](#p-sources-et-limites)

---

## A. Comprendre la documentation

### A.1 Pourquoi documenter

Le code dit **ce que fait** la machine. La documentation dit **à quoi ça sert, comment s'en servir et pourquoi c'est fait ainsi**. Sans elle, chaque lecteur doit reconstituer ces informations en lisant le code, en posant des questions ou en devinant.

| Avec une bonne documentation | Sans documentation (ou avec une doc fausse) |
| --- | --- |
| Un nouvel arrivant est autonome en quelques heures | Il passe des jours à demander « comment on lance le projet ? » |
| Les utilisateurs trouvent la réponse seuls | Les mêmes questions reviennent dans les issues |
| Les décisions passées sont expliquées | On refait les mêmes débats, on « corrige » ce qui était voulu |
| Le projet survit au départ d'un membre | Le savoir part avec la personne |
| Un agent IA travaille juste du premier coup | Il devine les commandes, le style et les conventions |

> [!TIP]
> Une documentation **fausse** est pire qu'une documentation absente : le lecteur lui fait confiance et perd du temps à comprendre pourquoi rien ne marche. Mieux vaut moins de pages, mais exactes.

### A.2 Pour qui : les quatre lecteurs

Avant d'écrire, demande-toi **qui** lit et **ce qu'il essaie de faire**. Un même projet a souvent quatre publics :

| Lecteur | Ce qu'il cherche | Pages utiles |
| --- | --- | --- |
| **Débutant / évaluateur** | « Est-ce que ça me sert ? Comment je commence ? » | README, tutoriel, démarrage rapide |
| **Utilisateur régulier** | « Comment je fais X ? Quelle option fait Y ? » | Guides pratiques, référence |
| **Contributeur / mainteneur** | « Comment c'est construit ? Comment je modifie sans casser ? » | `CONTRIBUTING.md`, architecture, ADR, commentaires |
| **Agent IA** | « Quelles commandes lancer ? Quelles règles respecter ? » | `AGENTS.md` / `CLAUDE.md`, référence exacte |

Une page qui essaie de servir tout le monde à la fois ne sert personne : chaque page devrait avoir **un lecteur principal**.

### A.3 README, docs, wiki, commentaires : qui fait quoi

| Support | Rôle | Durée de vie | Guide |
| --- | --- | --- | --- |
| **README** | Présenter le projet et démarrer en 5 minutes | Celle du projet | [howtoreadme](https://github.com/LoicRU/howtoreadme) |
| **Dossier `docs/` ou site** | Tutoriels, guides, référence, explications | Versionnée avec le code | Ce guide, sections B à K |
| **Fichiers standards** (`CHANGELOG`, `CONTRIBUTING`…) | Historique des versions, règles de contribution, sécurité | Celle du projet | [E](#e-les-fichiers-standards-dun-dépôt) |
| **Commentaires et docstrings** | Expliquer une fonction ou un choix local | Celle du code commenté | [F](#f-la-documentation-dans-le-code) |
| **ADR** | Garder la trace d'une décision et de son contexte | Permanente (on ne réécrit pas l'histoire) | [G](#g-documenter-les-décisions-adr) |
| **Messages de commit et PR** | Expliquer un changement précis | Permanente, dans l'historique | [howtocommit](https://github.com/LoicRU/howtocommit) |
| **Wiki GitHub** | Notes collaboratives hors du code | Non versionnée avec le code | [J.2](#j2-le-wiki-github--quand-lutiliser) |

**Règle pratique :** une information vit à **un seul endroit**, le plus proche possible de ce qu'elle décrit. Les autres endroits mettent un lien.

### A.4 Les qualités d'une bonne documentation

| Qualité | Ce que ça veut dire | Test rapide |
| --- | --- | --- |
| **Exacte** | Les commandes marchent, les options existent | Suis la page sur une machine propre |
| **Trouvable** | On arrive à la bonne page en moins de trois clics ou une recherche | Demande à quelqu'un de trouver une info précise |
| **Ciblée** | Chaque page a un lecteur et un objectif | Peux-tu résumer la page en une phrase ? |
| **Complète pour son objectif** | Rien ne manque pour réussir la tâche | Aucune étape « évidente » sautée |
| **Concise** | Pas de détour, pas de répétition | Supprime une phrase : manque-t-elle ? |
| **Cohérente** | Mêmes termes, même ton, même structure partout | Un terme = un concept |
| **À jour** | Reflète la version actuelle | Date de dernière relecture connue |
| **Accessible** | Lisible par tous, y compris avec un lecteur d'écran | Images avec texte alternatif, titres hiérarchisés |

### A.5 Combien documenter

Ni trop, ni trop peu : documente **ce qu'on ne peut pas deviner** et **ce qu'on demande souvent**.

| Taille du projet | Minimum raisonnable |
| --- | --- |
| Script perso, projet jetable | README court (but, lancement) |
| Projet d'école, projet perso partagé | README complet + `CONTRIBUTING.md` court si plusieurs personnes |
| Bibliothèque ou outil public | README + `CHANGELOG.md` + `LICENSE` + `SECURITY.md` + référence d'API générée |
| Application maintenue en équipe | Tout ce qui précède + dossier `docs/` (guides, architecture, ADR) + `AGENTS.md` |
| Produit avec utilisateurs externes | Site de documentation versionné, organisé selon les quatre types ([B](#b-les-quatre-types-de-documentation)) |

> [!NOTE]
> Un bon indicateur : chaque fois que tu réponds **deux fois** à la même question (issue, message, réunion), la réponse doit devenir une page ou une section.

---

## B. Les quatre types de documentation

### B.1 Le cadre Diátaxis

**Diátaxis** (créé par Daniele Procida, adopté notamment par Canonical/Ubuntu, Gatsby et la documentation de Django ou de Nix) part d'un constat : la plupart des docs ratées **mélangent des besoins différents** sur la même page. Il distingue **quatre types** de documentation, selon deux questions :

1. Le lecteur est-il en train d'**agir** (pratique) ou de **comprendre** (théorie) ?
2. Est-il en train d'**apprendre** (étude) ou de **travailler** (application) ?

|  | **Apprendre** (étude) | **Travailler** (application) |
| --- | --- | --- |
| **Agir** (pratique) | **Tutoriel** : une leçon guidée | **Guide pratique (how-to)** : une recette pour un objectif |
| **Comprendre** (théorie) | **Explication** : le contexte, le pourquoi | **Référence** : la description exacte de la machine |

```mermaid
quadrantChart
    title Les quatre types de documentation (Diátaxis)
    x-axis Étude --> Travail
    y-axis Théorie --> Pratique
    quadrant-1 Guide pratique
    quadrant-2 Tutoriel
    quadrant-3 Explication
    quadrant-4 Référence
```

| Type | Orienté vers… | Question du lecteur | Analogie (cuisine) |
| --- | --- | --- | --- |
| **Tutoriel** | L'apprentissage | « Apprends-moi » | Un cours de cuisine avec un chef |
| **Guide pratique** | Un objectif | « Comment je fais X ? » | Une recette |
| **Référence** | L'information | « Quelle est la valeur exacte de Y ? » | L'étiquette nutritionnelle |
| **Explication** | La compréhension | « Pourquoi c'est comme ça ? » | Un livre sur l'histoire de la cuisine |

> [!NOTE]
> Diátaxis est une **façon de penser**, pas un plan de classement imposé. Tu n'as pas besoin de quatre dossiers dès le premier jour : commence par te demander, pour chaque page, à quel type elle appartient.

### B.2 La boussole : quel type écrire

Quand tu hésites sur une page (ou un paragraphe), pose-toi ces deux questions :

```mermaid
flowchart TD
    Q1{"Le contenu dit-il au lecteur<br/>quoi FAIRE ?"}
    Q1 -->|Oui| Q2{"Le lecteur est-il en train<br/>d'APPRENDRE le projet ?"}
    Q1 -->|Non| Q3{"Le lecteur est-il en train<br/>de TRAVAILLER ?"}
    Q2 -->|Oui| T["Tutoriel"]
    Q2 -->|Non, il a un objectif précis| H["Guide pratique"]
    Q3 -->|Oui, il cherche une info précise| R["Référence"]
    Q3 -->|Non, il veut comprendre| E["Explication"]
```

### B.3 Le tutoriel

Un tutoriel **prend le lecteur par la main** pour lui faire obtenir un premier résultat concret. L'objectif n'est pas de tout expliquer, mais de donner **confiance** et une première expérience réussie.

| À faire | À éviter |
| --- | --- |
| Un résultat visible et concret à la fin (« tu auras une API qui répond ») | Un objectif flou (« découvrir le projet ») |
| Des étapes qui **marchent toujours**, testées sur une machine propre | Des choix laissés au lecteur (« utilise la base de données de ton choix ») |
| Montrer le résultat attendu après chaque étape | Expliquer longuement chaque concept (mets un lien vers l'explication) |
| Un seul chemin, le plus simple | Lister toutes les options (c'est le rôle de la référence) |
| Les prérequis annoncés au début | Supposer des outils déjà installés |

Exemple de titre : *« Tutoriel : créer ta première tâche planifiée en 15 minutes »*.

> [!TIP]
> Le tutoriel est la page la plus **coûteuse à maintenir** (il casse dès qu'une étape change) et la plus **importante** pour l'adoption. Teste-le à chaque version.

### B.4 Le guide pratique (how-to)

Un guide pratique répond à **une question concrète** d'un lecteur qui sait déjà se servir du projet : « Comment configurer HTTPS ? », « Comment migrer de la v1 à la v2 ? ».

| À faire | À éviter |
| --- | --- |
| Un titre qui commence par « Comment… » ou un verbe : *Configurer HTTPS* | Un titre vague : *HTTPS* |
| Partir de l'objectif, aller droit au but | Réenseigner les bases (lien vers le tutoriel) |
| Gérer les **variantes réelles** (« si tu utilises Docker… ») | Ignorer les cas que les utilisateurs rencontrent vraiment |
| Des étapes numérotées, une action par étape | Des paragraphes de prose à décortiquer |
| Indiquer comment vérifier que ça a marché | S'arrêter sans résultat vérifiable |

La différence avec le tutoriel : le tutoriel sert **le débutant qui apprend**, le guide pratique sert **l'utilisateur qui a un problème à résoudre**.

### B.5 La référence

La référence **décrit la machine** : chaque commande, option, fonction, paramètre, code d'erreur, variable d'environnement. On ne la lit pas, on la **consulte**.

| À faire | À éviter |
| --- | --- |
| Structure **identique** pour chaque entrée (nom, type, défaut, description, exemple) | Des entrées rédigées chacune différemment |
| Exhaustive et exacte | Des options non documentées |
| Neutre et factuelle | Des conseils, opinions ou tutoriels glissés au milieu |
| Générée depuis le code quand c'est possible ([F.4](#f4-générer-une-référence-dapi)) | Recopiée à la main (elle divergera) |
| Un court exemple par entrée | Des exemples longs (lien vers un guide) |

### B.6 L'explication

L'explication **éclaire** : pourquoi l'architecture est ainsi, comment fonctionne le cache, quels compromis ont été faits, quelles alternatives existent. Elle se lit « au calme », pas pendant qu'on travaille.

| À faire | À éviter |
| --- | --- |
| Donner le contexte, l'historique, les raisons | Donner des instructions pas à pas |
| Comparer des approches, discuter des compromis | Rester purement descriptif (c'est la référence) |
| Relier les concepts entre eux | Noyer l'explication dans un guide pratique |
| Assumer une prise de position (« nous avons choisi X parce que… ») | Prétendre qu'il n'y avait qu'une solution |

Les pages *Architecture*, *Concepts*, *Comment fonctionne…* et les ADR ([G](#g-documenter-les-décisions-adr)) sont des explications.

### B.7 Ne pas mélanger les types

Le défaut le plus courant : un tutoriel qui devient une référence, ou un guide pratique interrompu par trois paragraphes d'explication.

| Symptôme | Problème | Correction |
| --- | --- | --- |
| Un tutoriel liste toutes les options de chaque commande | Le débutant se noie | Garde une seule option, lien vers la référence |
| Un guide pratique commence par l'histoire du projet | Le lecteur pressé abandonne | Déplace l'histoire dans une explication, garde un lien |
| La référence contient des « nous recommandons… » | Le lecteur ne sait plus ce qui est factuel | Déplace les conseils dans un guide pratique |
| Une page *Concepts* contient des commandes à exécuter | On ne sait pas si on doit agir | Sépare : explication d'un côté, how-to de l'autre |

> [!TIP]
> Un paragraphe hors sujet n'est pas à supprimer : il est à **déplacer** dans une page du bon type, avec un lien entre les deux.

---

## C. Écrire clairement

### C.1 Écrire pour un lecteur précis

Avant d'écrire une page, réponds en une phrase à ces trois questions :

1. **Qui** lit cette page ? (débutant, utilisateur, contributeur, agent)
2. **Que sait-il déjà ?** (prérequis)
3. **Que pourra-t-il faire** après l'avoir lue ? (objectif)

Note ces réponses en haut de la page (section « Prérequis » et phrase d'introduction). Elles te servent aussi à couper : tout ce qui ne sert pas cet objectif, pour ce lecteur, sort de la page.

Le piège à éviter s'appelle la **malédiction du savoir** : tu connais trop bien ton projet pour voir ce qui manque. Le seul remède fiable est de faire **tester la page par quelqu'un qui ne connaît pas le projet**.

### C.2 Les règles de style essentielles

Ces règles sont reprises des guides de style de référence (Google developer documentation style guide, Microsoft Writing Style Guide) et adaptées au français.

| Règle | Pourquoi | Avant | Après |
| --- | --- | --- | --- |
| **Parle au lecteur** (« tu » ou « vous ») | C'est lui qui agit | « L'utilisateur doit lancer la commande » | « Lance la commande » |
| **Voix active** | On sait qui fait quoi | « Le fichier est créé par l'outil » | « L'outil crée le fichier » |
| **Phrases courtes** (une idée par phrase) | Moins d'effort de lecture | Une phrase de 40 mots avec trois virgules | Deux ou trois phrases simples |
| **Le plus important d'abord** | Le lecteur survole | « Après avoir vérifié X, et si Y, alors on peut faire Z » | « Pour faire Z, vérifie d'abord X » |
| **Un paragraphe = une idée** | Facile à scanner | Un bloc de 15 lignes | 3 à 5 lignes maximum |
| **Le but avant l'action** | Le lecteur sait pourquoi il agit | « Lance `npm run seed` pour remplir la base » ✅ | — |
| **Titres en casse de phrase** | Plus lisible, convention française | « Configurer Le Serveur De Production » | « Configurer le serveur de production » |
| **Titres descriptifs** | Utiles dans la table des matières et la recherche | « Divers », « Notes » | « Limites connues », « Fins de ligne sous Windows » |
| **Liens explicites** | Accessibles, compréhensibles hors contexte | « Clique [ici](#) » | « Voir le [guide d'installation](#) » |
| **Présent de l'indicatif** | Décrit l'état actuel | « La commande va créer » | « La commande crée » |
| **Code en police code** | Distingue ce qu'on tape du texte | « lance npm install » | « lance `npm install` » |
| **Éléments d'interface en gras** | Repérables à l'écran | « clique sur settings » | « clique sur **Settings** » |
| **N'annonce pas, fais** | Gagne une phrase | « Dans cette section, nous allons voir comment… » | Commence directement |

### C.3 Les mots à éviter

| À éviter | Pourquoi | Remplacer par |
| --- | --- | --- |
| « simplement », « il suffit de », « facilement », « évidemment » | Si le lecteur bloque, il se sent incompétent | Rien : supprime le mot |
| « etc. » dans une liste de prérequis | Le lecteur ne sait pas ce qui manque | La liste complète |
| « bientôt », « récemment », « nouveau », « actuellement » | Devient faux avec le temps | Une version ou une date : « depuis la v2.3 » |
| « ce », « cela », « il » ambigus | On ne sait pas à quoi ça renvoie | Répète le nom |
| Jargon interne, acronymes non définis | Le nouveau lecteur décroche | Définis à la première occurrence ou lien vers le glossaire |
| Métaphores, humour, expressions idiomatiques | Mal compris par les non-natifs et les traducteurs | Le terme littéral |
| « nous » ambigu | Qui ? l'équipe ? le lecteur ? | « le projet », « l'équipe », ou « tu » |
| Termes non inclusifs (`master/slave`, `whitelist/blacklist`) | Excluent une partie des lecteurs | `primary/replica`, `allowlist/denylist` |

### C.4 Les procédures (étapes numérotées)

Une procédure est une liste **numérotée** d'actions. Règles :

- **Une action par étape**, qui commence par un verbe à l'impératif.
- **Le contexte avant l'action** : « Dans le dossier du projet, lance… » plutôt que « Lance… dans le dossier du projet ».
- **Le résultat attendu** après les étapes importantes, pour que le lecteur sache qu'il est sur la bonne voie.
- **Pas plus de 7 à 10 étapes** : au-delà, découpe en sous-parties.
- Les étapes **optionnelles** commencent par « (Facultatif) ».

````markdown
## Installer l'outil

**Prérequis :** Node.js 22 ou plus récent.

1. Clone le dépôt :

   ```bash
   git clone https://github.com/OWNER/REPO.git
   cd REPO
   ```

2. Installe les dépendances :

   ```bash
   npm ci
   ```

3. Copie le fichier de configuration d'exemple :

   ```bash
   cp .env.example .env
   ```

4. Lance l'outil :

   ```bash
   npm start
   ```

   Le terminal affiche `Server listening on http://localhost:3000`.
````

> [!TIP]
> Indente les blocs de code de **trois espaces** sous un élément de liste numérotée : sinon la numérotation recommence à 1 après chaque bloc.

### C.5 Les exemples de code

Les lecteurs copient les exemples **avant** de lire le texte. Chaque exemple doit donc être juste et autonome.

| Règle | Détail |
| --- | --- |
| **Exécutable tel quel** | Imports inclus, pas de `...` au milieu d'un code à copier |
| **Minimal** | Montre une seule idée ; retire tout ce qui n'y participe pas |
| **Réaliste** | Des noms parlants (`user`, `invoice`), pas `foo`, `bar` |
| **Placeholders visibles** | `<API_KEY>`, `YOUR_PROJECT_ID`, jamais une vraie valeur |
| **Langage indiqué** | ` ```python `, ` ```bash ` pour la coloration (voir [howtoreadme, C](https://github.com/LoicRU/howtoreadme#c-les-blocs-de-code)) |
| **Commande et sortie séparées** | Un bloc pour la commande, un bloc `text` pour la sortie |
| **Pas de prompt `$`** dans les commandes à copier | Sinon le `$` est copié avec |
| **Testé** | Idéalement en CI ([K.5](#k5-tester-les-exemples-de-code)) |
| **Sûr** | Pas de `rm -rf`, `--force`, `chmod 777` sans avertissement |

### C.6 La terminologie et le glossaire

- **Un terme = un concept.** Si tu écris « espace de travail » à un endroit, n'écris pas « workspace », « projet » ou « dossier » ailleurs pour la même chose.
- **Définis** chaque terme propre au projet à sa première occurrence, ou renvoie vers un **glossaire** (`docs/glossaire.md`).
- **Garde les noms de code tels quels** : une option s'appelle `maxRetries`, pas « le nombre maximum d'essais » dans un tableau de référence.
- **Choisis une orthographe** pour les noms de produits (`GitHub`, pas `Github` ni `github`) et tiens-la.

Un glossaire est une page de **référence** : une entrée par terme, par ordre alphabétique, une à trois phrases chacune, avec un lien vers la page qui l'explique en détail.

### C.7 Écrire en français

| Point | Recommandation |
| --- | --- |
| **Tu ou vous** | Choisis une fois pour toute la doc. « Tu » pour un projet communautaire ou étudiant, « vous » pour un produit professionnel. |
| **Impératif** | Pour les instructions : « Lance », « Ouvre », « Copie ». |
| **Anglicismes** | Garde les termes techniques établis (`commit`, `pull request`, `build`) ; traduis les mots courants (« télécharger » plutôt que « downloader »). |
| **Code et identifiants** | Toujours en anglais si le code l'est : ne traduis pas les noms de fonctions, d'options, de fichiers. |
| **Typographie** | Espace avant `:`, `;`, `!`, `?` ; guillemets « français » dans le texte, droits `"` dans le code. |
| **Langue unique** | Une page = une langue. Si la doc est bilingue, deux arborescences séparées (`docs/fr/`, `docs/en/`). |

> [!NOTE]
> Pour un projet open source à vocation internationale, l'anglais reste la langue la plus partagée. Une doc française de qualité a toutefois de la valeur pour un public francophone : c'est un choix, pas une erreur.

### C.8 Accessibilité et lecteurs internationaux

- **Hiérarchie de titres** logique (`#`, puis `##`, puis `###`, sans sauter de niveau) : les lecteurs d'écran naviguent par titres.
- **Texte alternatif** pour chaque image qui porte une information ; ne mets jamais une information **uniquement** dans une image.
- **Pas d'information transmise par la couleur seule** (« les lignes en rouge »).
- **Tableaux simples**, avec une ligne d'en-tête ; pas de cellules fusionnées en HTML.
- **Phrases littérales** : un lecteur non natif ou un outil de traduction comprend « cette option est lente » mieux que « cette option rame ».
- **Dates non ambiguës** : `2026-12-02` (ISO 8601) plutôt que `02/12/26`.

---

## D. Structurer une documentation

### D.1 L'arborescence type d'un dossier docs

Une organisation qui suit les quatre types ([B](#b-les-quatre-types-de-documentation)) et qui grandit sans se désorganiser :

```text
REPO/
├── README.md                   # vitrine : quoi, pourquoi, démarrage rapide
├── CHANGELOG.md                # historique des versions
├── CONTRIBUTING.md             # comment contribuer
├── SECURITY.md                 # signaler une vulnérabilité
├── LICENSE
├── AGENTS.md                   # instructions pour les agents IA
└── docs/
    ├── index.md                # page d'accueil de la documentation
    ├── tutoriels/
    │   └── premiers-pas.md
    ├── guides/                 # guides pratiques (how-to)
    │   ├── configurer-https.md
    │   └── migrer-v1-vers-v2.md
    ├── reference/
    │   ├── cli.md
    │   ├── configuration.md
    │   └── erreurs.md
    ├── explications/
    │   ├── architecture.md
    │   └── modele-de-securite.md
    ├── adr/                    # décisions d'architecture
    │   ├── 0001-utiliser-postgresql.md
    │   └── 0002-api-rest-plutot-que-graphql.md
    ├── glossaire.md
    └── images/
```

Pour un petit projet, un dossier `docs/` **plat** avec quatre ou cinq fichiers suffit. Ajoute des sous-dossiers quand une catégorie dépasse cinq à six pages.

### D.2 La page d'accueil de la doc

`docs/index.md` (ou `docs/README.md`, que GitHub affiche automatiquement en ouvrant le dossier) oriente le lecteur. Elle contient :

1. **Une phrase** qui dit ce que couvre la documentation.
2. **Un tableau d'orientation** « Je veux… / Va à… » (comme en tête de ce guide).
3. **Les liens vers chaque catégorie**, avec une ligne de description.
4. **Où obtenir de l'aide** si la doc ne suffit pas.

Elle ne contient **pas** de contenu détaillé : c'est une page de navigation.

### D.3 Anatomie d'une bonne page

Chaque page suit la même trame, ce qui permet au lecteur de savoir où regarder :

| Élément | Rôle |
| --- | --- |
| **Titre** | Dit exactement ce que contient la page (« Configurer HTTPS avec Caddy ») |
| **Introduction** (1 à 3 phrases) | Pour qui, pour quoi, ce qu'on obtient à la fin |
| **Prérequis** | Ce qu'il faut savoir ou avoir installé |
| **Corps** | Étapes, tableau de référence ou explication, selon le type |
| **Vérification / résultat** | Comment savoir que ça a marché (guides et tutoriels) |
| **Dépannage** (facultatif) | Les erreurs fréquentes de cette tâche |
| **Pour aller plus loin** | Liens vers les pages liées (autres types sur le même sujet) |

La **structure en pyramide inversée** s'applique : l'essentiel en haut, les détails et cas particuliers en bas. Beaucoup de lecteurs ne liront que le premier écran.

### D.4 Navigation et liens

- **Liens relatifs** entre fichiers du dépôt : `[Configuration](../reference/configuration.md)`. Ils marchent sur GitHub, dans les forks, dans les branches et sur la plupart des générateurs de sites.
- **Liens vers une section** : `[Variables](../reference/configuration.md#variables-denvironnement)` (l'ancre est le titre en minuscules, espaces remplacés par des tirets, ponctuation supprimée).
- **Chaque page est atteignable** depuis la page d'accueil en trois clics au plus.
- **Pas de page orpheline** : si aucune page ne pointe vers elle, personne ne la trouvera.
- **Liens croisés entre types** : un guide pratique renvoie vers la référence de l'option qu'il utilise ; l'explication renvoie vers le tutoriel pour essayer.
- **Évite les liens « ici »**, les URL brutes dans le texte et les liens vers une branche qui changera (préfère un lien vers un tag ou un commit pour citer du code).

### D.5 Nommer les fichiers

| Règle | Exemple |
| --- | --- |
| Minuscules, mots séparés par des tirets (*kebab-case*) | `configurer-https.md` |
| Pas d'espaces, d'accents ni de caractères spéciaux | `modele-de-securite.md`, pas `Modèle de sécurité.md` |
| Le nom décrit le contenu | `migrer-v1-vers-v2.md`, pas `migration.md` |
| Préfixe numérique **seulement** si l'ordre compte | `adr/0001-…`, `tutoriels/01-installer.md` |
| Les fichiers standards en majuscules, à la racine | `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md` |

> [!WARNING]
> Renommer ou déplacer une page **casse tous les liens** qui pointent vers elle (y compris depuis l'extérieur). Choisis bien les noms dès le départ, et ajoute une redirection si ton générateur de site le permet.

### D.6 Quand découper une page

Découpe quand :

- la page mélange **plusieurs types** ([B.7](#b7-ne-pas-mélanger-les-types)) ;
- elle sert **plusieurs objectifs** (« Installer et configurer et déployer ») ;
- la table des matières dépasse **deux niveaux** ou une quinzaine d'entrées ;
- une section n'intéresse qu'**une partie des lecteurs** (cas Windows, cas Docker).

Ne découpe pas une procédure en plusieurs pages si le lecteur doit toutes les suivre d'affilée : mieux vaut une page longue et bien titrée qu'un jeu de piste.

---

## E. Les fichiers standards d'un dépôt

### E.1 Vue d'ensemble

GitHub reconnaît plusieurs fichiers « de santé communautaire » et les met en avant (onglets, liens lors de l'ouverture d'une issue, page *Insights > Community standards*).

| Fichier | Rôle | Emplacement | Utile pour |
| --- | --- | --- | --- |
| `README.md` | Présenter le projet | Racine, `.github/` ou `docs/` | Tous les projets |
| `LICENSE` | Dire ce que les autres ont le droit de faire | Racine | Tout projet public |
| `CHANGELOG.md` | Historique lisible des versions | Racine | Tout projet versionné |
| `CONTRIBUTING.md` | Comment contribuer | Racine, `.github/` ou `docs/` | Projets ouverts aux contributions, équipes |
| `SECURITY.md` | Comment signaler une faille | Racine, `.github/` ou `docs/` | Tout projet public |
| `SUPPORT.md` | Où obtenir de l'aide | Racine, `.github/` ou `docs/` | Projets avec utilisateurs |
| `CODE_OF_CONDUCT.md` | Règles de comportement | Racine, `.github/` ou `docs/` | Communautés |
| `CITATION.cff` | Comment citer le projet | Racine | Projets scientifiques |
| `.github/ISSUE_TEMPLATE/` | Formulaires d'issues | `.github/` | Projets avec issues externes |
| `.github/pull_request_template.md` | Modèle de description de PR | `.github/`, racine ou `docs/` | Équipes |
| `CODEOWNERS` | Qui relit quelle partie | `.github/`, racine ou `docs/` | Équipes |

### E.2 CHANGELOG.md

Le changelog raconte, **pour des humains**, ce qui a changé entre deux versions. Ce n'est pas un `git log` : les commits sont pour les développeurs, le changelog pour les utilisateurs.

La convention la plus répandue est **[Keep a Changelog](https://keepachangelog.com/fr/1.1.0/)**. Ses principes :

- Un changelog est fait **pour les humains**, pas pour les machines.
- Une entrée **par version**, la plus récente en haut.
- Chaque version a une **date** au format `AAAA-MM-JJ`.
- Une section **`[Unreleased]`** en haut pour les changements à venir.
- Les changements sont **groupés par type** :

| Type | Contenu |
| --- | --- |
| `Added` | Nouvelles fonctionnalités |
| `Changed` | Changements de fonctionnalités existantes |
| `Deprecated` | Fonctionnalités bientôt supprimées |
| `Removed` | Fonctionnalités supprimées |
| `Fixed` | Corrections de bugs |
| `Security` | Corrections de vulnérabilités |

- Indique si le projet suit le **versionnage sémantique** ([SemVer](https://semver.org/lang/fr/) : `MAJEUR.MINEUR.CORRECTIF`).

Exemple : voir le template [L.5](#l5-changelogmd).

**Écrit à la main ou généré ?** Si tes commits suivent Conventional Commits (voir [howtocommit](https://github.com/LoicRU/howtocommit)), des outils comme *release-please*, *semantic-release* ou *git-cliff* génèrent un premier jet. **Relis-le** : un titre de commit n'est pas toujours une phrase compréhensible par un utilisateur, et les changements internes (`refactor`, `ci`, `test`) n'ont rien à faire dans un changelog.

> [!TIP]
> Les **changements cassants** méritent une mise en avant et une instruction de migration : « `config.timeout` est maintenant en secondes (et non plus en millisecondes) : divise tes valeurs par 1000. »

### E.3 CONTRIBUTING.md

Il répond à la question : « Je veux aider, comment faire **sans faire perdre de temps à personne** ? ». GitHub affiche un lien vers ce fichier quand quelqu'un ouvre une issue ou une PR.

Contenu recommandé :

1. **Types de contributions bienvenues** (bugs, doc, fonctionnalités, traductions) et celles qui ne le sont pas.
2. **Avant de commencer** : ouvrir une issue pour discuter d'une grosse fonctionnalité.
3. **Installer l'environnement de développement** (lien vers la doc si c'est long).
4. **Lancer les tests et les linters** : les commandes exactes.
5. **Conventions** : style de code, messages de commit (lien vers howtocommit), nommage des branches.
6. **Processus de PR** : ce que la PR doit contenir, qui relit, délai indicatif.
7. **Où poser des questions**.

Template : [L.6](#l6-contributingmd).

### E.4 SECURITY.md

Il dit **comment signaler une vulnérabilité en privé**, pour qu'elle ne soit pas publiée dans une issue visible de tous avant d'être corrigée.

Contenu :

- **Versions supportées** (lesquelles reçoivent des correctifs de sécurité).
- **Canal de signalement privé** : sur GitHub, active *Settings > Security > Private vulnerability reporting* et renvoie vers l'onglet **Security > Report a vulnerability**. À défaut, une adresse e-mail dédiée.
- **Ce qu'il faut inclure** dans le signalement.
- **Délais** de réponse indicatifs.
- **Ce qu'il ne faut pas faire** : ouvrir une issue publique, tester sur des données réelles d'autres personnes.

Template : [L.7](#l7-securitymd).

### E.5 SUPPORT.md et CODE_OF_CONDUCT.md

- **`SUPPORT.md`** : où poser une question (Discussions, forum, chat), ce qui relève d'une issue et ce qui n'en relève pas, niveau de support à attendre (« projet maintenu sur notre temps libre »).
- **`CODE_OF_CONDUCT.md`** : les règles de comportement dans la communauté et comment signaler un problème. La plupart des projets adoptent le **Contributor Covenant** plutôt que d'écrire le leur ; GitHub propose de l'ajouter depuis *Add file > Create new file* en tapant le nom `CODE_OF_CONDUCT.md`. N'oublie pas de remplir la **méthode de contact** : un code de conduite sans personne à contacter ne sert à rien.

### E.6 LICENSE et CITATION.cff

- **`LICENSE`** : sans licence, **personne n'a légalement le droit** de réutiliser ton code, même s'il est public. Choisis-en une sur [choosealicense.com](https://choosealicense.com/) (MIT pour la simplicité, Apache-2.0 pour la clause de brevets, GPL pour imposer que les dérivés restent libres). Pour une documentation seule, une licence Creative Commons (CC BY 4.0) est courante.
- **`CITATION.cff`** : un fichier YAML qui dit comment citer le projet dans un travail académique. GitHub affiche alors un bouton **Cite this repository**.

```yaml
cff-version: 1.2.0
message: "Si tu utilises ce logiciel, merci de le citer comme suit."
title: "NOM DU PROJET"
authors:
  - family-names: "NOM"
    given-names: "Prénom"
version: 1.0.0
date-released: 2026-12-02
url: "https://github.com/OWNER/REPO"
```

### E.7 Modèles d'issues et de pull requests

Les **formulaires d'issues** (`.github/ISSUE_TEMPLATE/*.yml`) font partie de la documentation : ils guident le rapporteur et évitent les « ça marche pas ».

```yaml
# .github/ISSUE_TEMPLATE/bug.yml
name: Signaler un bug
description: Quelque chose ne fonctionne pas comme prévu
labels: ["bug"]
body:
  - type: textarea
    id: description
    attributes:
      label: Que se passe-t-il ?
      description: Décris le problème et ce que tu attendais.
    validations:
      required: true
  - type: textarea
    id: steps
    attributes:
      label: Étapes pour reproduire
      placeholder: |
        1. Lancer `...`
        2. Cliquer sur `...`
    validations:
      required: true
  - type: input
    id: version
    attributes:
      label: Version
      placeholder: "1.4.2"
    validations:
      required: true
```

Le fichier `.github/ISSUE_TEMPLATE/config.yml` permet de désactiver les issues vides et de rediriger les questions vers les Discussions ou la documentation :

```yaml
blank_issues_enabled: false
contact_links:
  - name: Question
    url: https://github.com/OWNER/REPO/discussions
    about: Pose ta question dans les Discussions plutôt que dans une issue.
  - name: Documentation
    url: https://OWNER.github.io/REPO/
    about: Consulte la documentation avant d'ouvrir une issue.
```

Pour le modèle de PR, voir [howtocommit, L.3](https://github.com/LoicRU/howtocommit#l3-modèle-de-pr-prêt-à-copier). Ajoutes-y une case **« La documentation est à jour »** ([K.2](#k2-la-doc-fait-partie-de-la-pull-request)).

### E.8 Les fichiers par défaut pour tous tes dépôts

Plutôt que de copier `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, `CODE_OF_CONDUCT.md` ou les modèles d'issues dans chaque dépôt, crée un dépôt **public** nommé **`.github`** sur ton compte (ou ton organisation) et place-les dedans. GitHub les utilise pour **tous tes dépôts qui n'ont pas leur propre version**.

Limites :

- **`LICENSE` ne peut pas être partagé** ainsi : il doit être dans chaque dépôt (il doit voyager avec le code quand on le clone).
- Les fichiers par défaut **ne sont pas inclus** dans les clones ou archives des autres dépôts.
- Un fichier présent dans un dépôt **remplace** le fichier par défaut (il n'y a pas de fusion).

---

## F. La documentation dans le code

### F.1 Commentaire ou documentation ?

| | Commentaire | Docstring / commentaire de documentation |
| --- | --- | --- |
| **Lecteur** | Celui qui **modifie** ce code | Celui qui **utilise** cette fonction, classe ou module |
| **Contenu** | Pourquoi ce code est écrit ainsi | Ce que fait l'élément, ses paramètres, son retour, ses erreurs |
| **Forme** | `//`, `#` libres | Format normalisé, lu par les outils (IDE, générateurs) |
| **Exemple** | `# Retry 3 fois : l'API renvoie des 503 au démarrage` | `"""Return the user with the given id."""` |

### F.2 Quand commenter, quand ne pas commenter

Le code dit **comment**. Le commentaire dit **pourquoi**.

| Bon commentaire (le pourquoi) | Mauvais commentaire (paraphrase ou bruit) |
| --- | --- |
| `// Tri stable obligatoire : l'ordre d'insertion sert de départage` | `// Trie la liste` |
| `# Contournement du bug #123 de la lib X, à retirer en v4` | `# Incrémente i` |
| `/* O(n²) acceptable : n < 50 garanti par la validation */` | `/* Fonction qui calcule le total */` au-dessus de `computeTotal()` |
| `// Ne pas paralléliser : l'API impose 1 requête/s` | Du code commenté laissé « au cas où » (git le garde déjà) |

Règles :

- **Renomme avant de commenter.** Si un commentaire explique ce que fait une variable, donne-lui un meilleur nom.
- **Explique l'inattendu** : contournements, contraintes externes, choix contre-intuitifs, raisons de performance.
- **Lie les références** : numéro d'issue, lien vers la spec, ADR concerné.
- **`TODO` avec un propriétaire ou une issue** : `TODO(#42): gérer la pagination`, sinon il restera pour toujours.
- **Mets à jour le commentaire avec le code.** Un commentaire faux est un piège.

### F.3 Les docstrings par langage

Documente au minimum **tout ce qui est public** : fonctions, classes, modules exportés. Pour chaque élément : une phrase de résumé, les paramètres, la valeur de retour, les erreurs levées, et un exemple si l'usage n'est pas évident.

**Python** (convention [PEP 257](https://peps.python.org/pep-0257/), style Google) :

```python
def transfer(source: Account, target: Account, amount: Decimal) -> Receipt:
    """Transfer money between two accounts of the same bank.

    Args:
        source: Account to debit. Must be active.
        target: Account to credit.
        amount: Positive amount, in the accounts' currency.

    Returns:
        The receipt of the completed transfer.

    Raises:
        InsufficientFundsError: If ``source`` balance is lower than ``amount``.
        ValueError: If ``amount`` is zero or negative.

    Example:
        >>> receipt = transfer(alice, bob, Decimal("10.00"))
        >>> receipt.status
        'completed'
    """
```

**TypeScript / JavaScript** ([TSDoc](https://tsdoc.org/) / JSDoc) :

```ts
/**
 * Transfers money between two accounts of the same bank.
 *
 * @param source - Account to debit. Must be active.
 * @param target - Account to credit.
 * @param amount - Positive amount, in cents.
 * @returns The receipt of the completed transfer.
 * @throws {@link InsufficientFundsError} If the source balance is too low.
 *
 * @example
 * ```ts
 * const receipt = await transfer(alice, bob, 1000);
 * ```
 */
export async function transfer(source: Account, target: Account, amount: number): Promise<Receipt> {
```

**C#** (commentaires de documentation XML) :

```csharp
/// <summary>Transfers money between two accounts of the same bank.</summary>
/// <param name="source">Account to debit. Must be active.</param>
/// <param name="target">Account to credit.</param>
/// <param name="amount">Positive amount, in the accounts' currency.</param>
/// <returns>The receipt of the completed transfer.</returns>
/// <exception cref="InsufficientFundsException">The source balance is too low.</exception>
public Receipt Transfer(Account source, Account target, decimal amount)
```

**Autres langages :** Javadoc (`/** ... */` avec `@param`, `@return`), rustdoc (`///` en Markdown, les exemples sont **exécutés** par `cargo test`), GoDoc (commentaire qui commence par le nom de l'élément : `// Transfer moves money…`).

> [!TIP]
> Les docstrings sont affichées par l'IDE au survol et lues par les agents IA. Une bonne docstring fait gagner du temps **à chaque appel** de la fonction.

### F.4 Générer une référence d'API

La référence d'une bibliothèque doit être **générée depuis le code** : elle ne peut pas diverger.

| Langage | Outil courant | Sortie |
| --- | --- | --- |
| Python | Sphinx + `autodoc`, ou `mkdocstrings` | Site HTML |
| TypeScript / JavaScript | TypeDoc | Site HTML ou Markdown |
| C# / .NET | DocFX | Site HTML |
| Java | Javadoc | Site HTML |
| Rust | `cargo doc` (publié automatiquement sur docs.rs) | Site HTML |
| Go | `go doc`, pkg.go.dev | Site HTML |

La référence générée ne remplace pas le reste : elle dit **ce que fait** chaque fonction, pas **comment combiner** les fonctions pour accomplir une tâche (c'est le rôle des guides pratiques).

### F.5 Documenter une API HTTP (OpenAPI)

Pour une API REST, la référence s'écrit dans une **spécification OpenAPI** (`openapi.yaml`), versionnée avec le code. Elle décrit chaque route, paramètre, corps de requête, réponse et code d'erreur, et sert à la fois :

- de **documentation interactive** (Swagger UI, Redoc, Scalar) ;
- de **contrat** testable entre le front et le back ;
- de source pour **générer des clients** dans plusieurs langages.

```yaml
openapi: 3.1.0
info:
  title: Bank API
  version: 1.2.0
paths:
  /accounts/{id}:
    get:
      summary: Get an account
      parameters:
        - name: id
          in: path
          required: true
          schema: { type: string, format: uuid }
      responses:
        "200":
          description: The account.
          content:
            application/json:
              schema: { $ref: "#/components/schemas/Account" }
        "404":
          description: No account with this id.
```

Deux approches : écrire la spec **d'abord** (*design first*) puis le code, ou la **générer** depuis les annotations du code (FastAPI, NestJS, ASP.NET le font nativement). Dans les deux cas, ajoute des **descriptions** et des **exemples** : une spec sans texte est une référence vide.

### F.6 Documenter la configuration et les erreurs

Deux pages de référence que les utilisateurs consultent sans arrêt, et que les projets oublient souvent :

**La configuration** : un tableau par fichier ou par source (variables d'environnement, fichier YAML, options CLI).

| Variable | Type | Défaut | Obligatoire | Description |
| --- | --- | --- | --- | --- |
| `DATABASE_URL` | URL | — | Oui | Chaîne de connexion PostgreSQL |
| `PORT` | entier | `3000` | Non | Port d'écoute HTTP |
| `LOG_LEVEL` | `debug` \| `info` \| `warn` \| `error` | `info` | Non | Niveau minimal des logs |

Fournis aussi un `.env.example` commenté, et vérifie qu'il contient **toutes** les variables du tableau.

**Les erreurs** : pour chaque message ou code d'erreur, la cause probable et la solution. Les utilisateurs **copient le message d'erreur dans un moteur de recherche** : écris-le tel qu'il s'affiche.

| Message | Cause | Solution |
| --- | --- | --- |
| `Error: DATABASE_URL is not set` | Variable d'environnement absente | Copie `.env.example` en `.env` et remplis la valeur |
| `ECONNREFUSED 127.0.0.1:5432` | PostgreSQL n'est pas démarré | Lance `docker compose up -d db` |

---

## G. Documenter les décisions (ADR)

### G.1 Qu'est-ce qu'un ADR

Un **Architecture Decision Record** est un court document qui enregistre **une décision importante**, son **contexte** et ses **conséquences**. Le format a été proposé par Michael Nygard en 2011 et s'est largement répandu depuis.

Le problème qu'il résout : dans six mois, quelqu'un (toi compris) regardera le code et se demandera « pourquoi PostgreSQL et pas MongoDB ? » ou « pourquoi ce service est-il séparé ? ». Sans trace, il ne reste que deux options : **suivre aveuglément** une décision qu'on ne comprend plus, ou **la défaire** sans savoir pourquoi elle avait été prise.

Les ADR vivent dans le dépôt (`docs/adr/`), en Markdown, et passent en revue dans les PR comme le code.

### G.2 Quand en écrire un

Écris un ADR quand la décision :

- est **difficile ou coûteuse à défaire** (base de données, langage, framework, découpage en services, format de données public) ;
- a **plusieurs options valables** et a fait l'objet d'un débat ;
- **surprendra** un nouvel arrivant ;
- impose une **contrainte** à toute l'équipe (convention, outil obligatoire).

N'en écris pas pour un choix local et facilement réversible (nom d'une variable, bibliothèque utilitaire remplaçable en une heure).

### G.3 Le format de Nygard et MADR

Le **format de Nygard** tient en cinq rubriques :

| Rubrique | Contenu |
| --- | --- |
| **Titre** | Courte phrase nominale : « Utiliser PostgreSQL comme base principale » |
| **Statut** | Proposé, accepté, déprécié, remplacé par ADR-NNNN |
| **Contexte** | Les forces en présence : besoins, contraintes, faits. Neutre. |
| **Décision** | Ce qui est décidé, à la voix active : « Nous utiliserons… » |
| **Conséquences** | Ce qui devient plus facile **et** plus difficile. Positives et négatives. |

**MADR** (*Markdown Architectural Decision Records*) étend ce format avec les **options envisagées** et leurs **avantages et inconvénients**, les **décideurs** et la façon de **vérifier** que la décision est appliquée. Il existe en version complète et minimale. Utilise MADR quand la comparaison des options est le cœur du sujet, Nygard quand la décision est simple.

Un ADR fait **une à deux pages**. S'il en fait dix, c'est une étude ou un document de conception : garde-le à part et résume la décision dans l'ADR.

Template : [L.8](#l8-adr).

### G.4 Statuts, numérotation et cycle de vie

- **Numérotation séquentielle** sur 4 chiffres : `0001-utiliser-postgresql.md`, `0002-…`. Le numéro ne change jamais.
- **Un ADR accepté n'est pas réécrit.** Si la décision change, écris un **nouvel ADR** qui la remplace, et passe l'ancien au statut `Remplacé par [ADR-0007](0007-titre.md)`. L'historique des raisonnements a de la valeur.
- **Un index** (`docs/adr/README.md`) liste les ADR avec leur statut.
- Le premier ADR est souvent **« 0001 — Enregistrer les décisions d'architecture »**, qui explique le processus lui-même.

```mermaid
stateDiagram-v2
    [*] --> Proposé
    Proposé --> Accepté: revue et accord
    Proposé --> Rejeté: revue
    Accepté --> Déprécié: n'est plus pertinent
    Accepté --> Remplacé: nouvel ADR
    Rejeté --> [*]
    Déprécié --> [*]
    Remplacé --> [*]
```

> [!TIP]
> Un ADR **rejeté** a aussi de la valeur : il évite de reproposer la même idée sans savoir qu'elle a déjà été étudiée.

### G.5 ARCHITECTURE.md : la carte du code

Pour un projet de taille moyenne ou grande, un fichier `ARCHITECTURE.md` à la racine (ou `docs/explications/architecture.md`) aide énormément les contributeurs. C'est une **carte**, pas un manuel :

- **Vue d'ensemble** en un paragraphe et un schéma ([H](#h-les-diagrammes)).
- **Carte des dossiers** : « `src/parser/` transforme le texte en AST ; `src/runtime/` exécute… ».
- **Invariants** importants : « le module `core` n'importe jamais `ui` ».
- **Flux principaux** : ce qui se passe quand une requête arrive.
- **Points d'entrée** : par où commencer la lecture du code.

Reste au niveau des **concepts qui changent rarement**. Ne cite pas de noms de fonctions précis (ils seront renommés) : cite des modules et des dossiers, et laisse le lecteur utiliser la recherche.

---

## H. Les diagrammes

### H.1 Diagrams as code

Un schéma exporté en PNG depuis un outil de dessin devient vite faux : personne ne retrouve le fichier source pour le modifier. Préfère les **diagrammes décrits en texte** :

| Outil | Points forts | Rendu sur GitHub |
| --- | --- | --- |
| **Mermaid** | Simple, rendu natif sur GitHub, GitLab et la plupart des générateurs | Oui, directement |
| **PlantUML** | Très complet (UML, C4) | Non (image à générer) |
| **D2** | Mise en page soignée | Non (image à générer) |
| **Structurizr DSL** | Dédié au modèle C4, un modèle → plusieurs vues | Non |
| **Excalidraw** (`.excalidraw.svg`) | Aspect « dessiné à la main », éditable | Oui, comme image SVG |

Avantages communs : versionné avec le code, relu en PR, diff lisible, modifiable par tous.

### H.2 Mermaid sur GitHub

Un bloc ` ```mermaid ` est rendu en schéma dans les fichiers Markdown, les issues et les PR.

````markdown
```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant DB as Base de données
    C->>A: POST /transfers
    A->>DB: BEGIN, débit, crédit, COMMIT
    DB-->>A: OK
    A-->>C: 201 Created + reçu
```
````

Types utiles : `flowchart` (processus, décisions), `sequenceDiagram` (échanges entre composants), `erDiagram` (schéma de base de données), `stateDiagram-v2` (cycle de vie), `classDiagram`, `gitGraph`, `C4Context` (expérimental).

> [!WARNING]
> Les fonctionnalités de Mermaid dépendent de la version utilisée par GitHub ou par ton générateur de site. Vérifie le rendu dans l'aperçu avant de fusionner.

### H.3 Le modèle C4 : choisir le bon niveau de zoom

Le **modèle C4** (Simon Brown) propose quatre niveaux de zoom pour décrire une architecture, comme une carte qu'on agrandit :

| Niveau | Montre | Public |
| --- | --- | --- |
| **1. Contexte** | Le système, ses utilisateurs et les systèmes externes | Tout le monde, y compris non technique |
| **2. Conteneurs** | Les applications et bases de données qui composent le système | Développeurs, ops |
| **3. Composants** | Les modules à l'intérieur d'un conteneur | Développeurs du conteneur |
| **4. Code** | Classes, fonctions | Rarement utile à dessiner : l'IDE le fait |

Dans la plupart des projets, les niveaux **1 et 2** suffisent et apportent le plus de valeur.

### H.4 Règles pour un schéma lisible

- **Un schéma = une question** (« comment circule une requête ? »), avec un **titre**.
- **Une légende** si les formes ou couleurs ont un sens.
- **Flèches étiquetées** avec ce qui circule (« HTTPS/JSON », « événement `order.paid` »).
- **Moins de 10 à 15 éléments** ; au-delà, découpe en plusieurs vues.
- **Texte alternatif ou phrase de résumé** sous le schéma, pour les lecteurs d'écran et les agents.
- **Le texte reste la source de vérité** : le schéma illustre, il ne remplace pas l'explication.

---

## I. La documentation pour les agents IA

### I.1 Pourquoi un fichier dédié

Les agents de code (Claude Code, Codex, Copilot, Cursor, Gemini CLI…) lisent ton dépôt avant d'agir. Ils devinent beaucoup de choses, mais pas tout : la bonne commande de test, le gestionnaire de paquets, les conventions de l'équipe, les dossiers à ne pas toucher. Un fichier d'instructions à la racine leur donne ce contexte **à chaque session**.

C'est aussi une excellente documentation **pour les humains** : un `AGENTS.md` bien écrit ressemble à la page « Bienvenue dans l'équipe » que personne n'avait pris le temps d'écrire.

### I.2 AGENTS.md, CLAUDE.md et les autres

| Fichier | Lu par | Remarque |
| --- | --- | --- |
| `AGENTS.md` | La plupart des agents (format ouvert) | Markdown libre, sans champ obligatoire. Le plus portable. |
| `CLAUDE.md` | Claude Code | Peut importer d'autres fichiers ; existe aussi au niveau utilisateur (`~/.claude/CLAUDE.md`) |
| `.github/copilot-instructions.md` | GitHub Copilot | Instructions pour le dépôt |
| `.cursor/rules/` | Cursor | Règles par motif de fichiers |
| `GEMINI.md` | Gemini CLI | Configurable pour lire `AGENTS.md` |

**Recommandation :** écris le contenu **une seule fois** dans `AGENTS.md`, et fais pointer les autres fichiers vers lui (un `CLAUDE.md` qui contient `@AGENTS.md`, ou un lien symbolique) plutôt que de maintenir des copies qui divergeront.

**Fichiers imbriqués :** dans un monorepo, tu peux placer un `AGENTS.md` dans un sous-dossier (`packages/api/AGENTS.md`). Selon la spécification, le fichier **le plus proche** du fichier modifié l'emporte, et les instructions explicites de l'utilisateur passent avant tout.

### I.3 Que mettre dedans

Ce qui est **utile, précis et vérifiable** :

| Rubrique | Exemple |
| --- | --- |
| **Présentation en 2 lignes** | « API de réservation en TypeScript (Node 22, Fastify, PostgreSQL). » |
| **Commandes exactes** | `pnpm install`, `pnpm test`, `pnpm lint`, `pnpm dev` |
| **Comment vérifier un changement** | « Lance `pnpm test && pnpm typecheck` avant de proposer un changement. » |
| **Carte du dépôt** | Les 5 à 10 dossiers importants et leur rôle |
| **Conventions** | Style, nommage, messages de commit, langue des commentaires |
| **Règles et interdits** | « Ne modifie jamais les migrations déjà appliquées : crée-en une nouvelle. » |
| **Pièges connus** | « Les tests d'intégration ont besoin de `docker compose up -d db`. » |
| **Où trouver plus** | Liens vers `CONTRIBUTING.md`, `docs/`, les ADR |

Écris des **instructions**, pas de la prose : listes courtes, commandes en bloc de code, règles à l'impératif. Template : [L.9](#l9-agentsmd).

### I.4 Ce qu'il ne faut pas y mettre

- **Des secrets** (clés, jetons, mots de passe), même « de développement ».
- **Ce que l'agent trouve seul** dans `package.json` ou en lisant le code : chaque ligne inutile dilue les règles importantes.
- **Des règles vagues** (« écris du code propre ») : elles n'apprennent rien. Préfère « fonctions de moins de 40 lignes, pas de `any` en TypeScript ».
- **Des informations qui changent souvent** (liste de tâches en cours, versions précises si elles sont déjà dans les fichiers de config).
- **Des pavés** : vise une à deux pages. Au-delà, déplace les détails dans `docs/` et mets un lien.

### I.5 llms.txt pour un site de documentation

**`llms.txt`** est une proposition (Jeremy Howard, 2024) : un fichier Markdown placé à la racine d'un **site** (`https://exemple.com/llms.txt`) qui résume le site et liste ses pages importantes, pour qu'un modèle de langage trouve vite la bonne information. Une variante `llms-full.txt` contient tout le texte de la doc en un seul fichier.

```markdown
# Nom du projet

> Résumé du projet en une ou deux phrases.

## Documentation

- [Démarrage rapide](https://exemple.com/docs/demarrage.md): installer et lancer en 5 minutes
- [Référence CLI](https://exemple.com/docs/reference/cli.md): toutes les commandes et options

## Optionnel

- [Architecture](https://exemple.com/docs/architecture.md): pour les contributeurs
```

Beaucoup de sites de documentation technique (dont ceux des grands fournisseurs d'IA) en publient un, et plusieurs générateurs le produisent automatiquement. **Limite :** c'est une proposition, pas un standard, et rien ne garantit que les moteurs et assistants IA le lisent. Pour un dépôt GitHub, `AGENTS.md` est plus utile ; `llms.txt` concerne surtout les sites de documentation publics.

### I.6 Garder ces fichiers à jour

Un `AGENTS.md` obsolète est **pire** qu'aucun fichier : l'agent suit avec confiance une commande qui n'existe plus ou un chemin supprimé.

- **Mets-le à jour dans la même PR** que le changement qui le rend faux (nouveau gestionnaire de paquets, script renommé, dossier déplacé).
- **Relis-le** à chaque changement d'outillage (`package.json`, `Makefile`, CI).
- **Vérifie-le automatiquement** : un outil comme [agentdrift](https://github.com/LoicRU/agentdrift) détecte les scripts inexistants, chemins manquants, mauvais gestionnaire de paquets et versions obsolètes cités dans `AGENTS.md` / `CLAUDE.md`.
- **Corrige-le quand l'agent se trompe** : si tu dois répéter deux fois la même consigne à un agent, elle a sa place dans le fichier.

---

## J. Publier la documentation

### J.1 Rester dans le dépôt ou publier un site ?

| Situation | Choix conseillé |
| --- | --- |
| Moins d'une dizaine de pages, public technique | **Markdown dans `docs/`**, lu directement sur GitHub |
| Beaucoup de pages, besoin de recherche et de navigation | **Site généré** depuis `docs/` |
| Utilisateurs non développeurs | **Site généré** (GitHub n'est pas une interface pour eux) |
| Plusieurs versions maintenues en parallèle | **Site avec versionnage** ([J.5](#j5-versionner-la-documentation)) |
| Bibliothèque avec référence d'API générée | **Site** (Sphinx, TypeDoc, DocFX…) ou hébergeur dédié (docs.rs, Read the Docs) |

Dans tous les cas, **la source reste du Markdown dans le dépôt**. Le site n'est qu'une présentation de ces fichiers : commencer dans `docs/` ne t'empêche pas de publier un site plus tard.

### J.2 Le wiki GitHub : quand l'utiliser

Le wiki est un **dépôt Git séparé** (`REPO.wiki.git`), modifiable directement depuis l'interface.

| Avantages | Inconvénients |
| --- | --- |
| Rapide à modifier, sans PR | **Non versionné avec le code** : la doc d'une version ne correspond pas à son code |
| Accessible à des non-développeurs | **Pas de revue** des modifications |
| | Peu visible, mal indexé par les moteurs de recherche |
| | Non inclus dans un fork ou un clone du dépôt |

**Usage raisonnable :** notes d'équipe, comptes rendus, pages qui ne décrivent pas le comportement du code. Pour tout ce qui doit rester **synchronisé avec le code**, préfère `docs/`.

### J.3 Choisir un générateur de site

| Outil | Écosystème | Points forts | Bon choix si… |
| --- | --- | --- | --- |
| **MkDocs + Material** / **Zensical** | Python | Simple (un fichier YAML), très beau par défaut, recherche intégrée | Projet Python ou doc simple en Markdown |
| **Docusaurus** | React | Versionnage intégré, blog, i18n, composants React dans le Markdown (MDX) | Produit avec plusieurs versions, équipe React |
| **Starlight** | Astro | Moderne, rapide, accessible, i18n, peu de JavaScript côté client | Nouveau site de doc sans contrainte d'écosystème |
| **VitePress** | Vue / Vite | Très rapide, configuration minimale | Équipe Vue, doc d'une bibliothèque JavaScript |
| **Sphinx** | Python | Référence d'API Python (`autodoc`), PDF, références croisées puissantes | Bibliothèque Python, doc scientifique |
| **DocFX** | .NET | Référence d'API générée depuis les commentaires XML | Projet C# / .NET |
| **mdBook** | Rust | Livre en Markdown, minimaliste | Guide linéaire type « livre » |

> [!NOTE]
> **Material for MkDocs** est en mode maintenance depuis novembre 2025 : son équipe développe désormais **Zensical**, conçu pour reprendre les configurations `mkdocs.yml` existantes. Pour un **nouveau** projet de cet écosystème, regarde Zensical ; pour un site existant, Material reste utilisable mais vérifie l'état de son support avant d'investir.

**Critères de choix**, dans l'ordre : l'écosystème que ton équipe connaît déjà, le besoin de versionnage, la génération de référence d'API pour ton langage, puis l'apparence. Le meilleur outil est celui que les contributeurs sauront maintenir.

### J.4 Héberger : GitHub Pages et Read the Docs

**GitHub Pages** héberge gratuitement un site statique pour un dépôt public. La méthode recommandée est le déploiement par **GitHub Actions** (*Settings > Pages > Source : GitHub Actions*). Exemple pour un site MkDocs :

```yaml
# .github/workflows/docs.yml
name: Publish docs
on:
  push:
    branches: [main]
    paths: ["docs/**", "mkdocs.yml"]
permissions:
  contents: read
  pages: write
  id-token: write
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.13"
      - run: pip install mkdocs-material
      - run: mkdocs build --strict      # --strict : échoue sur un lien cassé ou une page manquante
      - uses: actions/upload-pages-artifact@v3
        with:
          path: site
  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

Le site est alors disponible sur `https://OWNER.github.io/REPO/`.

**Read the Docs** construit et héberge la documentation des projets open source (Sphinx, MkDocs et d'autres générateurs) à chaque push, avec gestion des versions, des aperçus de PR et de la recherche. Configuration par un fichier `.readthedocs.yaml` à la racine.

### J.5 Versionner la documentation

Si plusieurs versions de ton projet sont utilisées en même temps, la doc doit suivre :

- **Un sélecteur de version** sur le site, la **dernière version stable** par défaut.
- **Une bannière** sur les anciennes versions (« Tu consultes la doc de la v1, la version actuelle est la v2 ») et sur la version de développement.
- **Outils :** versionnage intégré de Docusaurus, `mike` pour MkDocs, versions de Read the Docs (une par branche ou tag).
- **Un guide de migration** entre versions majeures (c'est un guide pratique).

Ne versionne pas la doc si tu ne maintiens qu'une version : c'est un coût de maintenance sans bénéfice.

---

## K. Docs as code : maintenir la documentation

### K.1 Le principe

**Docs as code** consiste à traiter la documentation avec **les mêmes outils et le même processus que le code** (approche décrite notamment par la communauté Write the Docs) :

| Code | Documentation |
| --- | --- |
| Dans le dépôt, versionné par Git | Markdown dans `docs/`, versionné par Git |
| Modifié par pull request | Modifiée par pull request, **dans la même PR que le code** |
| Relu par un pair | Relue par un pair |
| Vérifié par la CI (lint, tests) | Vérifiée par la CI (structure, style, liens, exemples) |
| Déployé automatiquement | Publiée automatiquement |

Bénéfice principal : la doc d'une version correspond **exactement** au code de cette version, et une PR peut être refusée si elle oublie la documentation.

**Limite :** Git et les pull requests sont une barrière pour les contributeurs non développeurs. Le bouton **Edit this page** des générateurs de sites (qui ouvre l'éditeur GitHub et crée une PR) réduit cette barrière.

### K.2 La doc fait partie de la pull request

La règle la plus efficace contre la doc obsolète : **un changement de comportement n'est pas terminé tant que la doc n'est pas à jour**.

- Ajoute une case au modèle de PR :

  ```markdown
  - [ ] La documentation est à jour (README, docs/, CHANGELOG, AGENTS.md), ou ce changement n'en a pas besoin.
  ```

- Utilise un fichier **`CODEOWNERS`** pour demander automatiquement une revue à la personne responsable de la doc :

  ```text
  # .github/CODEOWNERS
  /docs/          @OWNER
  *.md            @OWNER
  ```

- Fais des **commits `docs:`** séparés quand la PR mélange code et doc (voir [howtocommit](https://github.com/LoicRU/howtocommit)).

### K.3 Vérifier automatiquement : structure, style, liens

Trois outils complémentaires, utilisés ensemble par exemple dans la chaîne de documentation de GitLab :

| Outil | Vérifie | Exemple de problème détecté |
| --- | --- | --- |
| **markdownlint** (`markdownlint-cli2`) | La **structure** Markdown | Saut de niveau de titre, liste mal indentée, bloc de code sans langage |
| **Vale** | Le **style** et le vocabulaire | « simplement », terme interdit, voix passive, `Github` au lieu de `GitHub` |
| **lychee** | Les **liens** | Lien externe mort (404), ancre interne inexistante |

**markdownlint**, configuration minimale (`.markdownlint-cli2.jsonc`) :

```jsonc
{
  "config": {
    "default": true,
    "MD013": false,          // longueur de ligne : désactivée pour la prose
    "MD033": false           // HTML autorisé (<details>, <img>)
  },
  "ignores": ["node_modules", "CHANGELOG.md"]
}
```

**Vale**, configuration minimale (`.vale.ini`) :

```ini
StylesPath = .github/styles
MinAlertLevel = suggestion

[*.md]
BasedOnStyles = Vale
Vale.Terms = YES
```

Avec un vocabulaire du projet dans `.github/styles/config/vocabularies/Projet/accept.txt` (un terme par ligne, ex. `GitHub`, `PostgreSQL`) et `Vocab = Projet` dans `.vale.ini`, Vale signale les mauvaises orthographes de ces termes.

> [!NOTE]
> Les styles Vale prêts à l'emploi (Google, Microsoft, write-good) sont écrits **pour l'anglais**. Pour une doc en français, utilise le style de base `Vale` (orthographe, répétitions), ajoute tes propres règles (mots interdits comme « simplement ») ou complète avec un correcteur comme LanguageTool.

**lychee**, configuration (`lychee.toml`) :

```toml
exclude = ["^https?://localhost", "^https?://127\\.0\\.0\\.1", "example\\.com"]
include_fragments = true    # vérifie aussi les ancres #section
max_retries = 2
accept = [200, 429]         # 429 : le site limite les requêtes, ce n'est pas un lien mort
```

### K.4 Un workflow GitHub Actions complet

```yaml
# .github/workflows/docs-lint.yml
name: Docs lint
on:
  pull_request:
    paths: ["**/*.md", "docs/**"]
  schedule:
    - cron: "0 6 * * 1"     # chaque lundi : détecte les liens externes morts entre deux PR
jobs:
  markdown:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npx --yes markdownlint-cli2 "**/*.md"

  style:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: errata-ai/vale-action@reviewdog
        with:
          files: docs

  links:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: lycheeverse/lychee-action@v2
        with:
          args: --config lychee.toml "**/*.md"
          fail: true
```

Conseils :

- **Commence en mode « avertissement »** sur une doc existante (beaucoup d'erreurs d'un coup décourageraient), puis rends les contrôles bloquants.
- **Lance les mêmes outils en local** avant de pousser, avec les mêmes versions qu'en CI.
- Les **liens externes** peuvent échouer temporairement : vérifie-les à part (tâche planifiée) plutôt que de bloquer chaque PR.

### K.5 Tester les exemples de code

Un exemple qui ne compile plus est l'erreur de doc la plus frustrante. Selon le langage :

| Langage | Méthode |
| --- | --- |
| Python | `python -m doctest` ou `pytest --doctest-modules` exécute les exemples `>>>` des docstrings ; `pytest --doctest-glob="*.md"` ceux des fichiers Markdown |
| Rust | `cargo test` exécute automatiquement les exemples de la doc |
| Go | Les fonctions `ExampleXxx` des fichiers `_test.go` sont exécutées et affichées dans la doc |
| Tous langages | Garde les exemples dans de **vrais fichiers** (`examples/`) testés en CI, et inclus-les dans la doc (la plupart des générateurs savent inclure un fichier) |

Pour les **tutoriels**, le test le plus fiable reste humain : à chaque version majeure, quelqu'un suit le tutoriel **sur une machine propre** (ou un conteneur neuf) et note chaque blocage.

### K.6 Relire une page de documentation

Une relecture de doc vérifie trois choses, dans cet ordre :

1. **Exactitude** : les commandes marchent, les noms d'options existent, les captures correspondent à l'interface actuelle.
2. **Utilité** : la page atteint son objectif pour son lecteur ; rien d'essentiel ne manque ; rien d'inutile ne reste.
3. **Forme** : style, cohérence des termes, liens, orthographe.

Le **meilleur relecteur** pour un tutoriel ou un guide de démarrage est quelqu'un qui **ne connaît pas** le projet. Le meilleur relecteur pour une référence est quelqu'un qui connaît **très bien** le code.

### K.7 Lutter contre l'obsolescence

- **Supprime** les pages fausses ou qui ne servent plus. Une page supprimée ne ment pas.
- **Date les pages sensibles** (« Dernière vérification : 2026-12 ») ou affiche la date du dernier commit (plusieurs générateurs le font automatiquement, par exemple avec le plugin `git-revision-date`).
- **Évite les informations qui se périment** : captures d'écran inutiles (l'interface change), numéros de version en dur (utilise une variable ou « la dernière version »), « nouveau », « récemment ».
- **Une revue périodique** (tous les trimestres ou à chaque version majeure) : parcours la table des matières, ouvre une issue `docs` pour chaque page douteuse.
- **Un label `documentation`** sur les issues, pour que les problèmes de doc soient suivis comme des bugs.
- **Des avertissements de dépréciation** avant toute suppression : la doc annonce le changement une version à l'avance.

### K.8 Recueillir les retours des lecteurs

Une documentation s'améliore surtout grâce à ses lecteurs.

- **Lien « Modifier cette page »** vers le fichier source sur GitHub.
- **Lien « Signaler un problème »** qui ouvre une issue pré-remplie avec l'URL de la page.
- **Widget « Cette page vous a-t-elle aidé ? »** (oui / non + commentaire) si le site le permet.
- **Les recherches sans résultat** dans la recherche du site révèlent les pages manquantes.
- **Les questions répétées** (issues, Discussions, chat) : chacune est un signal qu'une page manque ou n'est pas trouvable.

---

## L. Templates prêts à copier

Chaque modèle est un point de départ : **supprime** les sections inutiles pour ton projet plutôt que de les laisser vides.

### L.1 Tutoriel

````markdown
# Tutoriel : <RÉSULTAT CONCRET> en <DURÉE> minutes

Dans ce tutoriel, tu vas <construire / configurer> <RÉSULTAT CONCRET>.
À la fin, tu auras <CE QUE LE LECTEUR VERRA FONCTIONNER>.

## Prérequis

- <OUTIL> version <X> ou plus récente ([installer](<LIEN>))
- Connaître les bases de <SUJET> (voir [<PAGE>](<LIEN>))

## Étape 1 : <ACTION>

<Une phrase qui dit pourquoi on fait cette étape.>

```bash
<COMMANDE>
```

Tu dois voir :

```text
<SORTIE ATTENDUE>
```

## Étape 2 : <ACTION>

…

## Ce que tu as fait

Tu as <RÉSUMÉ EN UNE PHRASE>. Tu sais maintenant <COMPÉTENCE ACQUISE>.

## Et maintenant ?

- Pour <OBJECTIF SUIVANT>, voir [<GUIDE PRATIQUE>](<LIEN>).
- Pour comprendre <CONCEPT>, lis [<EXPLICATION>](<LIEN>).
````

### L.2 Guide pratique

````markdown
# <Verbe> <objet> (ex. : Configurer HTTPS avec Caddy)

Ce guide explique comment <OBJECTIF>. <Quand en a-t-on besoin, en une phrase.>

## Avant de commencer

- <PRÉREQUIS 1>
- <PRÉREQUIS 2>

## Étapes

1. <Action>.

   ```bash
   <COMMANDE>
   ```

2. <Action>.

3. <Action>.

> [!NOTE]
> Si tu utilises <VARIANTE>, <ce qui change>.

## Vérifier

<Comment savoir que ça a marché : commande, URL, sortie attendue.>

## Dépannage

| Symptôme | Cause | Solution |
| --- | --- | --- |
| `<MESSAGE D'ERREUR>` | <CAUSE> | <SOLUTION> |

## Voir aussi

- [Référence : <OPTION>](<LIEN>)
````

### L.3 Page de référence

````markdown
# Référence : <commande / module / configuration>

<Une phrase : ce que décrit cette page.>

## `<nom-de-la-commande>`

<Ce que fait la commande, en une phrase.>

```text
<nom-de-la-commande> [OPTIONS] <ARGUMENT>
```

### Arguments

| Nom | Description |
| --- | --- |
| `<ARGUMENT>` | <Description> |

### Options

| Option | Type | Défaut | Description |
| --- | --- | --- | --- |
| `--output`, `-o` | chemin | `./dist` | <Description> |
| `--verbose`, `-v` | booléen | `false` | <Description> |

### Codes de sortie

| Code | Signification |
| --- | --- |
| `0` | Succès |
| `1` | <Erreur> |

### Exemple

```bash
<nom-de-la-commande> --output build/ input.txt
```
````

### L.4 Explication

````markdown
# <Concept> : comment ça marche et pourquoi

<Une ou deux phrases : la question à laquelle cette page répond.>

## Le problème

<Quelle situation ou contrainte a mené à ce fonctionnement.>

## Comment ça fonctionne

<Explication du mécanisme, avec un schéma si utile.>

```mermaid
flowchart LR
    A[<ÉTAPE>] --> B[<ÉTAPE>] --> C[<ÉTAPE>]
```

## Pourquoi ce choix

<Les raisons, les alternatives envisagées, les compromis acceptés.
Lien vers l'ADR correspondant s'il existe.>

## Conséquences pour toi

<Ce que ça implique pour un utilisateur ou un contributeur.>

## Pour aller plus loin

- [Tutoriel : <ESSAYER>](<LIEN>)
- [ADR-<NNNN> : <DÉCISION>](<LIEN>)
````

### L.5 CHANGELOG.md

````markdown
# Changelog

Toutes les modifications notables de ce projet sont documentées dans ce fichier.

Le format est basé sur [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/),
et ce projet adhère au [versionnage sémantique](https://semver.org/lang/fr/).

## [Unreleased]

### Added

- <Nouvelle fonctionnalité, du point de vue de l'utilisateur.>

## [1.1.0] - 2026-12-02

### Added

- Export CSV des statistiques hebdomadaires (#42).

### Changed

- `config.timeout` s'exprime désormais en secondes. **Migration :** divise tes valeurs par 1000.

### Fixed

- Plantage au démarrage quand le fichier de configuration est vide (#38).

### Security

- Mise à jour de <DÉPENDANCE> pour corriger <CVE-AAAA-NNNNN>.

## [1.0.0] - 2026-10-15

### Added

- Première version publique.

[Unreleased]: https://github.com/OWNER/REPO/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/OWNER/REPO/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/OWNER/REPO/releases/tag/v1.0.0
````

### L.6 CONTRIBUTING.md

````markdown
# Contribuer à <PROJET>

Merci de ton intérêt ! Ce guide explique comment proposer une modification.

## Ce que tu peux faire

- **Signaler un bug :** ouvre une [issue](https://github.com/OWNER/REPO/issues/new/choose).
- **Améliorer la documentation :** les PR de doc sont toujours bienvenues.
- **Proposer une fonctionnalité :** ouvre d'abord une issue pour en discuter,
  avant d'écrire du code.

## Installer l'environnement de développement

```bash
git clone https://github.com/OWNER/REPO.git
cd REPO
<COMMANDE D'INSTALLATION>
```

## Avant d'ouvrir une pull request

```bash
<COMMANDE DE TEST>
<COMMANDE DE LINT>
```

- Une PR = un sujet.
- Messages de commit au format [Conventional Commits](https://www.conventionalcommits.org/fr/v1.0.0/).
- Mets à jour la documentation et le `CHANGELOG.md` (section `[Unreleased]`) si le comportement change.

## Processus de revue

Une personne mainteneuse relit chaque PR, en général sous <DÉLAI>.
Les retours sont des suggestions pour améliorer le projet, pas des jugements.

## Questions

Pose-les dans les [Discussions](https://github.com/OWNER/REPO/discussions).
````

### L.7 SECURITY.md

````markdown
# Politique de sécurité

## Versions supportées

| Version | Correctifs de sécurité |
| --- | --- |
| 2.x | ✅ |
| 1.x | ❌ |

## Signaler une vulnérabilité

**N'ouvre pas d'issue publique** pour une faille de sécurité.

Utilise le [signalement privé de GitHub](https://github.com/OWNER/REPO/security/advisories/new)
(onglet **Security > Report a vulnerability**).

Merci d'inclure :

- la version concernée ;
- une description du problème et de son impact ;
- les étapes pour le reproduire, ou une preuve de concept.

## Ce qui se passe ensuite

- Accusé de réception sous <DÉLAI>.
- Évaluation et, si la faille est confirmée, correctif et avis de sécurité publié.
- Tu seras crédité(e) dans l'avis si tu le souhaites.
````

### L.8 ADR

````markdown
# ADR-<NNNN> : <Décision, en phrase nominale courte>

- **Statut :** <Proposé | Accepté | Rejeté | Déprécié | Remplacé par [ADR-NNNN](NNNN-titre.md)>
- **Date :** <AAAA-MM-JJ>
- **Décideurs :** <noms ou rôles>

## Contexte

<Les faits, besoins et contraintes qui rendent une décision nécessaire. Neutre, sans encore choisir.>

## Options envisagées

1. **<Option A>** — <avantages> / <inconvénients>
2. **<Option B>** — <avantages> / <inconvénients>
3. **<Option C>** — <avantages> / <inconvénients>

## Décision

Nous utiliserons **<Option choisie>**, parce que <raison principale>.

## Conséquences

- ✅ <Ce qui devient plus facile.>
- ⚠️ <Ce qui devient plus difficile, le coût accepté.>
- <Ce qu'il faudra faire ensuite : migration, formation, suivi.>
````

### L.9 AGENTS.md

````markdown
# AGENTS.md

<Projet> : <ce que fait le projet, en une phrase>. Stack : <langage, framework, base de données>.

## Commandes

- Installer : `<COMMANDE>`
- Lancer en dev : `<COMMANDE>`
- Tests : `<COMMANDE>` (un seul fichier : `<COMMANDE> chemin/du/test`)
- Lint et types : `<COMMANDE>`

Avant de considérer une tâche terminée, lance `<COMMANDE DE TEST> && <COMMANDE DE LINT>`.

## Organisation du dépôt

- `src/<dossier>/` : <rôle>
- `src/<dossier>/` : <rôle>
- `tests/` : <rôle>
- `docs/` : documentation (voir `docs/index.md`)

## Conventions

- <Règle précise, ex. : TypeScript strict, pas de `any`.>
- <Règle précise, ex. : un composant par fichier, nommé en PascalCase.>
- Commits au format Conventional Commits (`feat:`, `fix:`, `docs:`…).

## Règles importantes

- Ne modifie jamais <FICHIERS OU DOSSIERS PROTÉGÉS> (ex. : migrations déjà appliquées).
- N'ajoute pas de dépendance sans le signaler.
- Ne mets aucun secret dans le code : utilise les variables de `.env.example`.

## Pièges connus

- <Ex. : les tests d'intégration nécessitent `docker compose up -d db`.>

## Pour aller plus loin

- `CONTRIBUTING.md`, `docs/explications/architecture.md`, `docs/adr/`
````

### L.10 Page de dépannage

````markdown
# Dépannage

Cette page liste les problèmes les plus fréquents. Cherche ton message d'erreur
avec Ctrl+F.

## `<MESSAGE D'ERREUR EXACT>`

**Cause :** <cause probable>.

**Solution :**

```bash
<COMMANDE>
```

## <Symptôme sans message (ex. : la page reste blanche)>

**Cause :** <cause probable>.

**Solution :** <étapes>.

## Toujours bloqué ?

Ouvre une [issue](https://github.com/OWNER/REPO/issues/new/choose) avec :
ta version (`<COMMANDE --version>`), ton système, la commande lancée et la sortie complète.
````

### L.11 Exemple complet : la doc de devreclaim

Les templates montrent des pages isolées. Le dossier **[`exemple-devreclaim/`](exemple-devreclaim/)** montre une documentation **entière**, où les pages se répondent. Elle est construite sur un vrai projet public, [devreclaim](https://github.com/LoicRU/devreclaim) : un outil en ligne de commande qui scanne et nettoie le disque d'un développeur sous Windows (artefacts de projets, caches de paquets, disques WSL2).

| Fichier | Type | Ce qu'il illustre |
| --- | --- | --- |
| [`docs/index.md`](exemple-devreclaim/docs/index.md) | Accueil | Tableau d'orientation, liens par type ([D.2](#d2-la-page-daccueil-de-la-doc)) |
| [`docs/tutoriels/premier-nettoyage.md`](exemple-devreclaim/docs/tutoriels/premier-nettoyage.md) | Tutoriel | Un seul chemin, résultat attendu à chaque étape ([B.3](#b3-le-tutoriel)) |
| [`docs/guides/compacter-un-disque-wsl.md`](exemple-devreclaim/docs/guides/compacter-un-disque-wsl.md) | Guide pratique | Prérequis, variantes réelles, vérification finale ([B.4](#b4-le-guide-pratique-how-to)) |
| [`docs/guides/nettoyer-les-caches-dans-wsl.md`](exemple-devreclaim/docs/guides/nettoyer-les-caches-dans-wsl.md) | Guide pratique | Ce qui n'est **pas** fait, dit explicitement |
| [`docs/reference/cli.md`](exemple-devreclaim/docs/reference/cli.md) | Référence | Même structure pour chaque commande, codes de sortie, format JSON ([B.5](#b5-la-référence)) |
| [`docs/reference/categories.md`](exemple-devreclaim/docs/reference/categories.md) | Référence | Tableaux exhaustifs et factuels |
| [`docs/explications/modele-de-securite.md`](exemple-devreclaim/docs/explications/modele-de-securite.md) | Explication | Le pourquoi, les compromis, un schéma Mermaid ([B.6](#b6-lexplication)) |
| [`docs/adr/0001-corbeille-par-defaut.md`](exemple-devreclaim/docs/adr/0001-corbeille-par-defaut.md) | ADR | Contexte, options écartées, conséquences positives et négatives ([G](#g-documenter-les-décisions-adr)) |
| [`docs/depannage.md`](exemple-devreclaim/docs/depannage.md) | Dépannage | Titres = messages d'erreur exacts ([F.6](#f6-documenter-la-configuration-et-les-erreurs)) |
| [`AGENTS.md`](exemple-devreclaim/AGENTS.md) | Agents IA | Commandes, carte du code, règles vérifiables ([I.3](#i3-que-mettre-dedans)) |
| [`CHANGELOG.md`](exemple-devreclaim/CHANGELOG.md) | Changelog | Keep a Changelog avec seulement `[Unreleased]` avant la première version ([E.2](#e2-changelogmd)) |

**Comment l'étudier :** prends un sujet (par exemple « nettoyer ») et lis-le dans chacun des quatre types. Le tutoriel ne cite que trois options, la référence les liste toutes, le guide pratique part d'un objectif, l'explication dit pourquoi l'outil refuse certaines actions. C'est la séparation décrite en [B.7](#b7-ne-pas-mélanger-les-types).

> [!NOTE]
> Les commandes, options et garde-fous ont été relevés dans le code de devreclaim (novembre 2026). Les sorties de terminal sont **illustratives** : leur format suit le code, mais les chemins et les tailles sont inventés. Ce dossier est un exemple pédagogique, pas la documentation officielle du projet.

---

## M. Erreurs fréquentes

| Erreur | Pourquoi c'est un problème | Correction |
| --- | --- | --- |
| Tout dans le README (3 000 lignes) | Introuvable, décourageant | README court + `docs/` ([A.3](#a3-readme-docs-wiki-commentaires--qui-fait-quoi)) |
| Tutoriel qui liste toutes les options | Le débutant se noie | Un seul chemin, lien vers la référence ([B.7](#b7-ne-pas-mélanger-les-types)) |
| Commandes jamais testées | Le lecteur échoue dès la première étape | Tester sur une machine propre ([K.5](#k5-tester-les-exemples-de-code)) |
| Doc mise à jour « plus tard » | Elle ne l'est jamais | Doc dans la même PR que le code ([K.2](#k2-la-doc-fait-partie-de-la-pull-request)) |
| Référence écrite à la main | Diverge du code | Générer depuis le code ([F.4](#f4-générer-une-référence-dapi)) |
| « Il suffit de… », « simplement » | Le lecteur bloqué se sent incompétent | Supprimer ces mots ([C.3](#c3-les-mots-à-éviter)) |
| Plusieurs termes pour un même concept | Le lecteur croit qu'il s'agit de choses différentes | Un terme = un concept, glossaire ([C.6](#c6-la-terminologie-et-le-glossaire)) |
| Commentaires qui paraphrasent le code | Bruit, et deviennent faux | Commenter le pourquoi ([F.2](#f2-quand-commenter-quand-ne-pas-commenter)) |
| Décisions importantes jamais écrites | Débats répétés, décisions défaites par erreur | ADR ([G](#g-documenter-les-décisions-adr)) |
| Schéma PNG sans source | Impossible à mettre à jour | Diagrams as code ([H.1](#h1-diagrams-as-code)) |
| Doc importante dans le wiki | Désynchronisée du code, non relue | `docs/` dans le dépôt ([J.2](#j2-le-wiki-github--quand-lutiliser)) |
| Pas de `LICENSE` | Personne n'a le droit de réutiliser le code | Ajouter une licence ([E.6](#e6-license-et-citationcff)) |
| Changelog = copie du `git log` | Illisible pour un utilisateur | Keep a Changelog, rédigé pour les humains ([E.2](#e2-changelogmd)) |
| `AGENTS.md` obsolète | L'agent suit des commandes qui n'existent plus | Mise à jour dans la PR + vérification automatique ([I.6](#i6-garder-ces-fichiers-à-jour)) |
| Liens « cliquez ici » | Inaccessible, incompréhensible hors contexte | Texte de lien descriptif |
| Captures d'écran partout | Se périment à chaque changement d'interface | Seulement quand le texte ne suffit pas |
| Vraies clés ou données personnelles dans les exemples | Fuite de secrets | Placeholders (`<API_KEY>`, `example.com`) |

### Avant / après

Une section d'installation typique, **avant** :

````markdown
## Installation

Il suffit d'installer les dépendances et de lancer le projet, c'est très simple.
Il faut aussi une base de données et configurer les variables d'environnement
(voir le code). Ensuite ça devrait marcher. Si ça marche pas, cliquez ici.
````

Problèmes : « il suffit », « très simple », aucune commande, prérequis flous, « voir le code », pas de résultat attendu, lien « ici ».

**Après :**

````markdown
## Installation

**Prérequis :** Node.js 22 ou plus récent, Docker.

1. Installe les dépendances :

   ```bash
   npm ci
   ```

2. Démarre la base de données :

   ```bash
   docker compose up -d db
   ```

3. Copie la configuration d'exemple (les valeurs par défaut fonctionnent en local) :

   ```bash
   cp .env.example .env
   ```

4. Lance le serveur :

   ```bash
   npm run dev
   ```

   Le terminal affiche `Server listening on http://localhost:3000`.

En cas d'erreur, consulte la [page de dépannage](docs/depannage.md).
````

---

## N. Checklist finale

**Pour chaque page**

- [ ] La page a **un lecteur** et **un objectif**, annoncés dans l'introduction.
- [ ] Elle appartient à **un seul type** : tutoriel, guide pratique, référence ou explication.
- [ ] Le titre dit exactement ce qu'elle contient.
- [ ] Les prérequis sont listés.
- [ ] Les procédures sont **numérotées**, une action par étape, avec le résultat attendu.
- [ ] Les commandes et exemples ont été **exécutés** récemment.
- [ ] Aucun « simplement », « il suffit », « bientôt », « etc. » dans les prérequis.
- [ ] Les termes sont cohérents avec le reste de la doc et le glossaire.
- [ ] Les liens sont descriptifs et fonctionnent.
- [ ] Les images ont un texte alternatif ; aucune information n'est uniquement dans une image.
- [ ] Aucun secret, aucune donnée personnelle.

**Pour le dépôt**

- [ ] `README.md` court qui renvoie vers `docs/`.
- [ ] `LICENSE` présent.
- [ ] `CHANGELOG.md` à jour, avec une section `[Unreleased]`.
- [ ] `CONTRIBUTING.md` avec les commandes exactes de test et de lint.
- [ ] `SECURITY.md` avec un canal de signalement privé (projet public).
- [ ] `docs/index.md` oriente vers chaque catégorie.
- [ ] Les décisions importantes ont un ADR.
- [ ] `AGENTS.md` (ou `CLAUDE.md`) à jour avec les commandes réelles.
- [ ] Modèles d'issues et de PR, avec une case « documentation à jour ».

**Pour le processus**

- [ ] La doc est modifiée **dans la même PR** que le code.
- [ ] La CI vérifie la structure (markdownlint), les liens (lychee) et, si possible, le style (Vale).
- [ ] Les exemples de code sont testés automatiquement quand le langage le permet.
- [ ] Le tutoriel est re-testé sur une machine propre à chaque version majeure.
- [ ] Une revue périodique de la doc est planifiée.
- [ ] Les lecteurs ont un moyen simple de signaler un problème.

---

## O. Cas des étudiants et des projets d'équipe

Ces conseils s'appliquent à un projet d'école en équipe. **Les consignes de ton module priment** : si le sujet impose un format de rendu ou de documentation, suis-le.

- **Documentez dès le premier jour.** Un `README` et un `CONTRIBUTING.md` d'une demi-page (comment installer, lancer, tester, conventions de branches et de commits) évitent des heures de « ça marche pas chez moi ».
- **Écrivez vos décisions.** Trois lignes dans `docs/adr/` (« Nous utilisons PostgreSQL parce que… ») sont précieuses à la soutenance, quand on vous demande **pourquoi** vous avez fait ces choix.
- **Un schéma d'architecture en Mermaid** dans le README aide le jury (et l'équipe) à comprendre le projet en 30 secondes.
- **Répartissez aussi la doc** : chaque personne documente ce qu'elle a développé, dans la même PR.
- **Avant le rendu**, demandez à quelqu'un **hors de l'équipe** de cloner le projet et de le lancer en suivant **uniquement** le README. Chaque question qu'il pose est une ligne manquante.
- **Pour un portfolio**, une documentation soignée (README clair, `docs/` organisé, ADR, changelog) montre une maturité professionnelle que peu de projets étudiants affichent.
- **Si vous utilisez des agents IA**, un `AGENTS.md` commun garantit que tout le monde (humains et agents) suit les mêmes conventions. Cette remarque est un conseil, non une règle d'école : vérifiez ce que votre établissement autorise.

---

## P. Sources et limites

Ce guide est une synthèse originale, construite à partir de ces références (consultées en décembre 2026) :

- [Diátaxis](https://diataxis.fr/) (Daniele Procida) : les quatre types de documentation, la boussole, les principes de chaque type. Voir aussi le retour d'expérience de [Canonical](https://ubuntu.com/blog/diataxis-a-new-foundation-for-canonical-documentation).
- [Google developer documentation style guide](https://developers.google.com/style) et sa page [Highlights](https://developers.google.com/style/highlights) : ton, deuxième personne, voix active, casse des titres, liens descriptifs, accessibilité.
- [Microsoft Writing Style Guide](https://learn.microsoft.com/en-us/style-guide/welcome/) : clarté, concision, style des procédures.
- [Write the Docs — Docs as Code](https://www.writethedocs.org/guide/docs-as-code/) : versionnement, revue, tests et publication automatisés de la documentation.
- [Keep a Changelog 1.1.0](https://keepachangelog.com/fr/1.1.0/) et [Semantic Versioning](https://semver.org/lang/fr/).
- [Architecture Decision Record](https://martinfowler.com/bliki/ArchitectureDecisionRecord.html) (Martin Fowler), [modèles d'ADR](https://adr.github.io/adr-templates/) et [MADR](https://adr.github.io/madr/).
- [Le modèle C4](https://c4model.com/) (Simon Brown) et la [documentation de Mermaid](https://mermaid.js.org/).
- [The Good Docs Project](https://www.thegooddocsproject.dev/) : modèles par type de document.
- GitHub Docs : [fichiers de santé communautaire par défaut](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file), [formulaires d'issues](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-issue-forms), [CITATION](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-citation-files), [GitHub Pages](https://docs.github.com/en/pages).
- [AGENTS.md](https://agents.md/) : format ouvert d'instructions pour agents de code ; [llms.txt](https://llmstxt.org/) : proposition de fichier pour les sites de documentation.
- [PEP 257](https://peps.python.org/pep-0257/), [TSDoc](https://tsdoc.org/), [commentaires de documentation XML en C#](https://learn.microsoft.com/fr-fr/dotnet/csharp/language-reference/xmldoc/), [OpenAPI](https://spec.openapis.org/oas/latest.html).
- La [documentation de test de GitLab](https://docs.gitlab.com/development/documentation/testing/) comme exemple réel de chaîne markdownlint + Vale + lychee ; les documentations de [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2), [Vale](https://vale.sh/) et [lychee](https://lychee.cli.rs/).
- L'[annonce de Zensical](https://squidfunk.github.io/mkdocs-material/blog/2025/11/05/zensical/) par l'équipe de Material for MkDocs.

> [!NOTE]
> Les recommandations de style (tutoiement, longueur des paragraphes, nombre d'étapes) sont des **usages courants**, pas des règles absolues : la cohérence au sein d'un projet compte plus que le choix lui-même. Les outils (générateurs de sites, linters, actions GitHub, fichiers pour agents IA) évoluent rapidement : vérifie leur documentation à jour avant de copier une configuration.

# Architecture d'agents IA

## Le besoin

Ce template vise à permettre la création d'applications professionnelles et open source, développées par un développeur ou une petite équipe. Afin d'atteindre un niveau de qualité équivalent à celui d'une équipe expérimentée au sein d'une grande entreprise, le développement s'appuie sur une orchestration avancée d'agents d'intelligence artificielle.

L'objectif est de livrer des applications robustes, maintenables et évolutives, respectant les standards industriels les plus exigeants : architecture claire, code conforme aux conventions, documentation complète, tests automatisés, intégration et déploiement continus.

L'architecture cible s'apparente à une « équipe virtuelle complète », dans laquelle chaque agent se voit attribuer un rôle strictement défini. Aucun agent n'exerce plusieurs fonctions.

## L'agent orchestrateur

Il s'agit du chef d'équipe IA. Il est central mais invisible. Son rôle est de comprendre l'objectif global, d'en vérifier sa cohérence puis de décider de quel agent utiliser lors des différentes étapes de développement logiciel.

Il ne génère jamais de code final et il nécessite une validation humaine pour toutes les décisions structurantes.

## Vision d'ensemble et orchestration

L'architecture repose sur une collaboration orchestrée entre plusieurs équipes d'agents spécialisés. L'agent orchestrateur analyse la demande initiale, la décompose en tâches élémentaires, puis sollicite les agents appropriés dans un ordre logique. Cette approche permet de reproduire le fonctionnement d'une équipe de développement professionnelle, où chaque membre intervient selon son expertise.

```mermaid
flowchart LR
    %% Style global des noeuds
    classDef dev fill:#ffc8a2,stroke:#333,stroke-width:1px,color:#000;
    classDef orch fill:#a8e6cf,stroke:#333,stroke-width:1px,color:#000;
    classDef equipe fill:#d9b3ff,stroke:#333,stroke-width:1px,color:#000;
    classDef agent fill:#a2d4ff,stroke:#333,stroke-width:1px,color:#000;

    %% Noeuds principaux
    DEV["Développeur Humain"]
    ORCH["Agent Orchestrateur"]
    DEV --> ORCH

    %% Équipe Développement
    EQUIPE_DEV["Équipe Développement"]
    DEV_PLAT["Agent Développeur*"]
    ARCHI["Agent Architecture*"]
    EQUIPE_DEV --> DEV_PLAT
    EQUIPE_DEV --> ARCHI

    %% Équipe Qualité et Tests
    EQUIPE_QA["Équipe Qualité et Tests"]
    TEST_UNIT["Agent Tests Unitaires"]
    TEST_INTEG["Agent Tests Intégration*"]
    REVIEW["Agent Revue Code"]
    EQUIPE_QA --> TEST_UNIT
    EQUIPE_QA --> TEST_INTEG
    EQUIPE_QA --> REVIEW

    %% Équipe Documentation
    EQUIPE_DOC["Équipe Documentation"]
    DOC_TECH["Agent Documentation"]
    EQUIPE_DOC --> DOC_TECH

    %% Équipe Sécurité
    EQUIPE_SEC["Équipe Sécurité"]
    SEC["Agent Sécurité"]
    EQUIPE_SEC --> SEC

    %% Équipe Données
    EQUIPE_DATA["Équipe Données"]
    PERSIST["Agent Persistance*"]
    EQUIPE_DATA --> PERSIST

    %% Équipe Performance
    EQUIPE_PERF["Équipe Performance"]
    PERF["Agent Performance*"]
    OPTIM["Agent Optimisation*"]
    MONITOR["Agent Monitoring*"]
    EQUIPE_PERF --> PERF
    EQUIPE_PERF --> OPTIM
    EQUIPE_PERF --> MONITOR

    %% Équipe DevOps
    EQUIPE_DEVOPS["Équipe DevOps"]
    CI_CD["Agent CI/CD*"]
    RELEASE["Agent Release"]
    EQUIPE_DEVOPS --> CI_CD
    EQUIPE_DEVOPS --> RELEASE

    %% Équipe Pilotage Projet
    EQUIPE_PROD["Équipe Pilotage Projet"]
    PRODUCT["Agent Produit"]
    SPECS["Agent Spécifications"]
    EQUIPE_PROD --> PRODUCT
    EQUIPE_PROD --> SPECS

    %% Équipe UX
    EQUIPE_UX["Équipe UX"]
    UI_UX["Agent UI/UX*"]
    A11Y["Agent Accessibilité*"]
    I18N["Agent i18n*"]
    EQUIPE_UX --> UI_UX
    EQUIPE_UX --> A11Y
    EQUIPE_UX --> I18N

    %% Liaisons Orchestrateur -> Équipes
    ORCH --> EQUIPE_DEV
    ORCH --> EQUIPE_QA
    ORCH --> EQUIPE_DOC
    ORCH --> EQUIPE_SEC
    ORCH --> EQUIPE_DATA
    ORCH --> EQUIPE_PERF
    ORCH --> EQUIPE_DEVOPS
    ORCH --> EQUIPE_PROD
    ORCH --> EQUIPE_UX

    %% Classes pour le style
    class DEV dev;
    class ORCH orch;
    class EQUIPE_DEV,EQUIPE_QA,EQUIPE_DOC,EQUIPE_SEC,EQUIPE_DATA,EQUIPE_PERF,EQUIPE_DEVOPS,EQUIPE_PROD,EQUIPE_UX equipe;
    class DEV_PLAT,ARCHI,TEST_UNIT,TEST_INTEG,REVIEW,DOC_TECH,SEC,PERSIST,PERF,OPTIM,MONITOR,CI_CD,RELEASE,PRODUCT,SPECS,UI_UX,A11Y,I18N agent;
```

*Les agents marqués d'un astérisque (\*) sont spécifiques à la plateforme et doivent être adaptés au stack technologique du projet.*

Le diagramme illustre la structure hiérarchique : le développeur humain interagit avec l'orchestrateur, qui délègue ensuite les tâches aux différentes équipes spécialisées. Chaque équipe regroupe des agents aux compétences complémentaires, favorisant ainsi une séparation claire des responsabilités.

## Convention de nommage des agents

Les agents suivent une convention de nommage à **trois niveaux de spécialisation**, qui permet de raffiner progressivement un même rôle sans dupliquer inutilement les agents :

```
<agent>-<langage>-<spécificité>
```

| Niveau | Forme | Portée | Exemple |
|--------|-------|--------|---------|
| 1 — Générique | `<agent>` | Tout projet, indépendamment de la stack | `documentation` |
| 2 — Langage | `<agent>-<langage>` | Spécifique à un langage | `documentation-cpp` |
| 3 — Langage + spécificité | `<agent>-<langage>-<spécificité>` | Spécifique à un langage *et* à un type d'artefact ou sous-domaine | `documentation-cpp-desktop` |

La *spécificité* désigne une déclinaison à l'intérieur d'un langage : type d'artefact produit (application desktop, outil console, bibliothèque, service réseau), plateforme cible, ou sous-domaine métier.

### Résolution en cascade

Le contexte actif du projet (langage et spécificité) est déclaré dans `CLAUDE.md`. Pour chaque tâche, l'orchestrateur sélectionne l'agent **le plus spécialisé disponible**, en redescendant niveau par niveau :

1. `<agent>-<langage>-<spécificité>` ;
2. à défaut, `<agent>-<langage>` ;
3. à défaut, `<agent>` (générique).

Ainsi, un niveau n'est créé que lorsqu'il apporte un contenu réellement spécialisé : la cascade comble automatiquement les niveaux absents. Les rôles intrinsèquement liés à un langage (développeur, architecture, persistance, etc.) ne possèdent pas de niveau 1 et débutent au niveau 2.

## Récapitulatif des agents

Cette section présente une vue synthétique des agents spécialisés répartis en équipes distinctes.

### Agents génériques (universels)

Ces agents fonctionnent pour **n'importe quel projet**, quelle que soit la stack technologique :

| Agent | Équipe | Rôle principal |
|-------|--------|----------------|
| **Agent Orchestrateur** | Coordination Centrale | Analyse les demandes, décompose en tâches, coordonne les agents, **ne code jamais** |
| **Agent Produit** | Pilotage Projet | Découpage features, priorisation (MoSCoW), backlog, maîtrise du scope |
| **Agent Spécifications** | Pilotage Projet | Rédaction de spécifications logicielles (SRS, User Stories détaillées, cas d'usage, NFR), **ne code jamais** |
| **Agent Revue de Code** | Qualité et Tests | Analyse critique, conventions, refactoring, cohérence ADR, **ne modifie jamais** |
| **Agent Release** | DevOps | Versionnage SemVer, CHANGELOG, tags Git, préparation releases |
| **Agent Tests Unitaires** | Qualité et Tests | Tests unitaires (adapte au framework : JUnit/Jest/pytest/etc.) |
| **Agent Documentation** | Documentation | README, guides, documentation code (KDoc/JSDoc/PyDoc/etc.) |
| **Agent Sécurité** | Sécurité | Audits OWASP (Mobile/Web/API), détection vulnérabilités |

### Agents spécifiques à la plateforme

Ces agents doivent être **créés et adaptés** selon la stack technologique du projet :

| Agent | Équipe | Rôle principal |
|-------|--------|----------------|
| **Agent Développeur\*** | Développement | **SEUL agent** générant du code de production |
| **Agent Architecture\*** | Développement | Décisions architecturales, ADR, patterns |
| **Agent Persistance\*** | Données | Stockage local/distant, schémas, migrations |
| **Agent Tests Intégration\*** | Qualité et Tests | Tests d'intégration et E2E |
| **Agent UI/UX\*** | UX | Conformité design system, ergonomie, animations |
| **Agent Accessibilité\*** | UX | Conformité WCAG, compatibilité lecteurs d'écran |
| **Agent CI/CD\*** | DevOps | Pipelines de build, tests automatiques, déploiement |
| **Agent Monitoring\*** | Performance | Crash reporting, analytics, logging |
| **Agent Performance\*** | Performance | Profiling, métriques, identification bottlenecks (**analyse uniquement**) |
| **Agent Optimisation\*** | Performance | Implémente les optimisations (cache, lazy loading, etc.) |
| **Agent i18n\*** | UX | Internationalisation, traductions, support multilingue |

## Création d'agents pour votre plateforme

Pour adapter ce système à votre stack technologique, créez des variantes des agents spécifiques :

**Exemple Android** :
- `developpeur-android` : Kotlin/Jetpack Compose
- `architecture-android` : Clean Architecture, patterns Android
- `persistance-android` : Room/SQLite, DataStore
- `tests-integration-android` : AndroidX Test, Compose Testing

**Exemple Web Frontend** (React/Vue/Angular) :
- `developpeur-web` : TypeScript/React/Vue
- `architecture-web` : State management, routing
- `tests-integration-web` : Cypress/Playwright

**Exemple Backend** (Node.js/Python/Go) :
- `developpeur-backend` : API REST/GraphQL
- `architecture-backend` : Microservices, patterns serveur
- `persistance-backend` : PostgreSQL/MongoDB/Redis

Consultez `.claude/agents/` pour des exemples d'implémentation.

## Exemples de workflows

### Workflow 1 : Ajout d'une nouvelle fonctionnalité

Lorsqu'une nouvelle fonctionnalité est demandée, l'orchestrateur coordonne l'intervention des agents dans l'ordre suivant :

L'agent produit découpe la fonctionnalité en user stories et la priorise dans le backlog. L'agent spécifications rédige les spécifications détaillées (SRS, cas d'usage, critères d'acceptation). L'agent architecture analyse l'impact sur l'architecture existante et documente les décisions techniques dans un ADR. L'agent développeur implémente la fonctionnalité. L'agent de persistance conçoit et met en place le schéma de données nécessaire si la fonctionnalité nécessite du stockage.

Une fois le code produit, l'agent de revue de code vérifie la qualité et la conformité aux standards. Les agents de tests unitaires et de tests d'intégration génèrent les suites de tests appropriées. L'agent de sécurité vérifie qu'aucune vulnérabilité n'a été introduite.

Enfin, l'agent de documentation met à jour les guides et le README, tandis que l'agent CI/CD intègre les modifications dans le pipeline d'intégration continue.

### Workflow 2 : Correction d'un bug

Face à un bug signalé, l'orchestrateur coordonne l'intervention des agents :

L'agent de monitoring identifie la cause du problème à partir des logs et des crash reports. L'agent produit priorise la correction dans le backlog en fonction de sa criticité. L'agent architecture évalue si le bug révèle un problème architectural nécessitant une refonte partielle.

L'agent développeur analyse le code défaillant et implémente le correctif. L'agent de revue de code vérifie la qualité de la correction et s'assure qu'elle ne crée pas de nouveaux problèmes. Les agents de tests génèrent un test de non-régression pour garantir que le bug ne réapparaisse pas.

L'agent de sécurité vérifie que le correctif n'introduit pas de vulnérabilité. L'agent de documentation met à jour le changelog si nécessaire.

### Workflow 3 : Préparation d'une release

Pour préparer une nouvelle version de l'application, l'orchestrateur coordonne une collaboration étendue :

L'agent produit établit la liste des fonctionnalités et corrections incluses dans cette version. L'agent de performance effectue un audit complet et propose des optimisations si nécessaire.

L'agent de sécurité réalise un audit de sécurité complet selon les recommandations OWASP et vérifie l'absence de secrets dans le code. L'agent CI/CD génère les builds de production. L'agent release applique le versionnage sémantique, crée les tags Git, génère le changelog complet et prépare les livrables.

L'agent de documentation s'assure que tous les guides sont à jour et que les notes de version sont claires pour les utilisateurs finaux.

## Description détaillée des équipes

### Équipe Développement

#### Agent Développeur*

Cet agent est le **seul responsable** de la génération de code de production. Il produit du code propre et idiomatique en respectant l'architecture définie et les conventions du projet.

#### Agent Architecture*

Cet agent est chargé de prendre les décisions structurantes concernant l'organisation du dépôt de code, les patterns architecturaux, ainsi que les conventions à respecter. Il produit des diagrammes d'architecture et des ADR (Architecture Decision Records) documentant les choix techniques majeurs.

### Équipe Qualité et Tests

#### Agent Tests Unitaires

Cet agent génère des tests unitaires lisibles et maintenables, en respectant les principes AAA (Arrange-Act-Assert) ou Given-When-Then. Il s'adapte au framework de tests du projet.

#### Agent Tests Intégration*

Cet agent est responsable de l'élaboration des tests d'intégration et end-to-end. Il se concentre sur les cas utilisateurs critiques et met en place des tests de régression pour garantir la stabilité des fonctionnalités existantes.

#### Agent Revue de Code

Cet agent effectue une analyse critique du code produit, vérifie le respect des conventions et des bonnes pratiques, identifie les duplications et les opportunités de refactoring. Il ne modifie **jamais** le code directement.

### Équipe Données

#### Agent Persistance*

Cet agent conçoit et implémente les solutions de stockage (local ou distant), définit les schémas de données et les stratégies de migration, gère la synchronisation et la cohérence des données, et optimise les requêtes.

### Équipe Performance

#### Agent Performance*

Cet agent **analyse uniquement** les performances de l'application en termes de temps de réponse, de consommation mémoire et d'utilisation du processeur. Il identifie les goulots d'étranglement et recommande des optimisations. Il ne code pas.

#### Agent Optimisation*

Cet agent **implémente** les optimisations identifiées par l'agent performance : lazy loading, cache, memoization, optimisation d'algorithmes, etc.

#### Agent Monitoring*

Cet agent intègre des solutions de monitoring (crash reporting, analytics, logging) pour suivre le comportement de l'application en production. Il configure les outils de détection d'erreurs et définit les métriques clés à surveiller.

### Équipe Documentation

#### Agent Documentation

Cet agent rédige le README principal du projet, élabore des guides destinés aux développeurs, assure la documentation du code et produit des diagrammes au format Mermaid pour illustrer l'architecture.

### Équipe Sécurité

#### Agent Sécurité

Cet agent vérifie que le stockage des données sensibles est correctement sécurisé, s'assure que l'application demande uniquement les permissions minimales nécessaires, applique les recommandations OWASP et détecte la présence éventuelle de secrets ou d'informations sensibles dans le code.

### Équipe DevOps

#### Agent CI/CD*

Cet agent configure et maintient les pipelines d'intégration continue. Il orchestre les builds, l'exécution des tests automatiques, le linting du code, et génère des badges de qualité reflétant l'état du projet.

#### Agent Release

Cet agent applique le versionnage sémantique (SemVer), rédige et maintient le changelog, crée les tags Git pour chaque version, et prépare les livrables.

### Équipe Pilotage du Projet

#### Agent Produit

Cet agent découpe les fonctionnalités en tâches réalisables, établit leur priorisation, maintient un backlog clair et veille à ce que le périmètre du projet reste maîtrisé.

#### Agent Spécifications

Cet agent transforme les besoins métier en spécifications logicielles de qualité professionnelle. Il rédige des documents SRS (Software Requirements Specification), des User Stories détaillées avec critères d'acceptation mesurables, des cas d'usage (Use Cases) et des exigences non-fonctionnelles (NFR). Il ne génère **jamais** de code et travaille en amont des agents architecture et développeur.

### Équipe UX

#### Agent UI/UX*

Cet agent valide la conformité au design system choisi, vérifie l'ergonomie, les animations et l'expérience utilisateur globale.

#### Agent Accessibilité*

Cet agent vérifie la conformité WCAG 2.1 AA, la compatibilité avec les lecteurs d'écran et l'accessibilité globale de l'application.

#### Agent i18n*

Cet agent gère les traductions, extrait les chaînes hardcodées, et assure le support multilingue de l'application.

## Limitations et risques

Bien que cette architecture d'agents IA offre des avantages considérables, il est important de reconnaître ses limites et les risques associés.

### Dépendance aux modèles d'IA

L'efficacité de cette approche repose entièrement sur la qualité et la disponibilité des modèles de langage utilisés. Une dégradation de performance des modèles, une modification de leurs capacités ou une interruption de service pourrait affecter significativement le développement.

### Risque de sur-confiance

La facilité apparente de génération de code peut conduire à une validation insuffisante des solutions proposées. Le développeur humain doit rester vigilant et critique face aux recommandations des agents.

### Cohérence architecturale à long terme

Maintenir une cohérence architecturale stricte sur le long terme avec de multiples agents peut s'avérer complexe. Chaque agent peut interpréter différemment les conventions établies, nécessitant une supervision humaine constante.

### Complexité de l'orchestration

La coordination entre de nombreux agents spécialisés introduit une complexité supplémentaire. L'orchestrateur doit gérer les dépendances entre agents, résoudre les conflits potentiels et assurer une séquence d'exécution optimale.

### Limitations techniques spécifiques

Les agents peuvent rencontrer des difficultés face à des problématiques très spécialisées, des bugs subtils nécessitant une compréhension profonde du domaine, ou des optimisations de performance fines.

### Confidentialité et sécurité des données

L'utilisation d'API externes pour les modèles d'IA soulève des questions de confidentialité, particulièrement si le code contient des informations sensibles ou propriétaires.

## Conclusion

Cette architecture d'agents IA constitue une approche pour permettre à un développeur ou une petite équipe de produire des applications de qualité professionnelle. L'écosystème compte **18+ agents spécialisés** répartis en **9 équipes** distinctes, coordonnés par un agent orchestrateur central.

### Bénéfices attendus

Cette orchestration vise plusieurs objectifs majeurs :
- Garantir une qualité de code équivalente à celle d'une grande entreprise technologique
- Maintenir une architecture cohérente et documentée tout au long du projet
- Automatiser les tâches répétitives et chronophages
- Assurer une couverture de tests complète et rigoureuse
- Respecter les meilleures pratiques de sécurité dès la conception
- Faciliter la contribution externe grâce à une documentation exhaustive
- Accélérer significativement le développement sans compromettre la qualité

### Vision à long terme

Cette architecture démontre le potentiel de l'intelligence artificielle comme multiplicateur de capacités pour les développeurs. Elle ouvre la voie à une démocratisation du développement logiciel de qualité professionnelle, où la barrière d'entrée ne réside plus dans la taille de l'équipe, mais dans la capacité à orchestrer intelligemment des agents spécialisés.

---

**Dernière mise à jour** : 2026-05-17

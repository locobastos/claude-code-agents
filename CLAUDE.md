# CLAUDE.md - Guide pour les assistants IA

**Type** : Modèle générique d'architecture d'agents IA
**Dernière mise à jour** : 2026-05-17
**Version** : 1.0.0

---

## 📚 À propos de ce modèle

Ce dépôt met en œuvre une **architecture d'agents IA multi-agents** pour le développement logiciel, avec plus de 29 agents IA spécialisés travaillant comme une équipe virtuelle coordonnée. Ce modèle est indépendant de toute plateforme et peut être adapté à n'importe quel projet logiciel.

---

## 🤖 Vue d'ensemble de l'architecture d'agents

### Concepts fondamentaux

Le système d'agents IA se compose de :
- **7 agents génériques** : fonctionnent pour tout projet (orchestrateur, produit, revue de code, etc.)
- **Plus de 11 agents spécifiques à la plateforme** : adaptés à la stack technologique (Android, .NET, C++, Web, Backend, etc.)

### Fonctionnement

1. L'**orchestrateur** analyse les demandes de l'utilisateur
2. Il achemine les tâches vers les agents spécialisés appropriés
3. Les agents collaborent en suivant des workflows définis
4. La qualité est assurée par une validation multi-couches (tests, revue, sécurité, performance)

---

## 🧬 Convention de nommage et résolution des agents

Les agents suivent une **convention de nommage à 3 niveaux** qui permet de spécialiser progressivement un même rôle :

```
<agent>-<langage>-<spécificité>
```

| Niveau | Forme | Portée | Exemple |
|--------|-------|--------|---------|
| **1 — Générique** | `<agent>` | Tout projet, toute stack | `documentation` |
| **2 — Langage** | `<agent>-<langage>` | Spécifique à un langage | `documentation-cpp` |
| **3 — Langage + spécificité** | `<agent>-<langage>-<spécificité>` | Spécifique à un langage *et* à un type d'artefact / sous-domaine | `documentation-cpp-desktop` |

### Résolution en cascade

Le contexte actif du projet (langage + spécificité) est déclaré dans la section **INFORMATIONS SPÉCIFIQUES AU PROJET** de ce fichier. Pour traiter une tâche, l'orchestrateur sélectionne l'**agent le plus spécialisé disponible**, en redescendant niveau par niveau :

1. `<agent>-<langage>-<spécificité>` — utilisé s'il existe
2. sinon `<agent>-<langage>`
3. sinon `<agent>` (générique)

Si aucun niveau n'existe pour un rôle, ce rôle n'est pas disponible pour la tâche.

**Exemple** — un projet C++ Desktop nécessitant de la documentation :
`documentation-cpp-desktop` → sinon `documentation-cpp` → sinon `documentation`.

### Conséquences

- Un niveau n'est créé **que lorsqu'il apporte un contenu réellement spécialisé**. La cascade comble les manques — inutile de tripler chaque agent.
- Les rôles intrinsèquement liés à un langage (`developpeur`, `architecture`, `persistance`, `tests-integration`, `ci-cd`, `monitoring`, `performance`, `optimisation`, `ui-ux`, `accessibilite`, `i18n`) n'ont **pas de niveau 1** ; ils commencent au niveau 2.
- Les agents `*-android` et `*-csharp` existants sont de **niveau 2** et n'ont actuellement pas de niveau 3 : la cascade les résout naturellement.

---

## 📋 Agents disponibles

### Agents génériques (universels)

Ces agents fonctionnent pour **tout projet**, quelle que soit la stack technologique :

| Agent | Rôle | Outils | Responsabilité |
|-------|------|--------|----------------|
| `orchestrateur` | Coordinateur de projet | Read, Glob, Grep | Achemine les tâches, coordonne l'équipe, **ne code jamais** |
| `produit` | Product Manager | Read, Glob, Grep | Backlog, périmètre, priorisation (MoSCoW) |
| `specifications` | Analyste fonctionnel | Read, Edit, Write, Glob, Grep | SRS, User Stories détaillées, cas d'usage, NFR, **ne code jamais** |
| `revue-code` | Relecteur de code | Read, Glob, Grep | Qualité du code, suggère des améliorations, **ne modifie jamais** |
| `release-versioning` | Gestionnaire de versions | Read, Edit, Write, Bash, Glob, Grep | SemVer, CHANGELOG, tags Git |
| `tests-unitaires` | Ingénieur tests unitaires | Read, Edit, Write, Bash, Glob, Grep | Tests unitaires (s'adapte au framework : JUnit/Jest/pytest/etc.) |
| `documentation` | Rédacteur technique | Read, Edit, Write, Glob, Grep | README, guides, documentation du code (KDoc/JSDoc/PyDoc/etc.) |
| `securite` | Spécialiste sécurité | Read, Glob, Grep | Audits OWASP (Mobile/Web/API), détection de vulnérabilités |

### Agents spécifiques à la plateforme

Les agents portant le suffixe `*` s'adaptent à votre stack technologique. Exemples fournis pour **Android** :

#### Stack de développement Android

| Agent | Rôle | Responsabilité |
|-------|------|----------------|
| `developpeur-android` | Développeur Android | **SEUL agent** générant du code de production (Kotlin/Compose) |
| `architecture-android` | Architecte Android | Décisions architecturales, ADR, Clean Architecture |
| `persistance-android` | Persistance des données | Room/SQLite, sérialisation JSON, migrations |
| `tests-integration-android` | Tests d'intégration | AndroidX Test, Compose Testing, E2E |
| `ui-ux-android` | Designer UI/UX | Material Design 3, ergonomie, animations |
| `accessibilite-android` | Accessibilité | WCAG 2.1 AA, compatibilité TalkBack |
| `ci-cd-android` | Ingénieur CI/CD | GitHub Actions, builds Android, pipelines |
| `monitoring-android` | Monitoring | Firebase Crashlytics, Analytics, journalisation Timber |
| `performance-android` | Analyste performance | Profilage, métriques, détection de goulots d'étranglement (**analyse uniquement**) |
| `optimisation-android` | Optimiseur de performance | Implémente les optimisations (cache, chargement différé, mémoïsation) |
| `i18n-android` | Internationalisation | Traductions, externalisation des ressources |

#### Stack de développement C#/.NET

| Agent | Rôle | Responsabilité |
|-------|------|----------------|
| `developpeur-csharp` | Développeur C# | **SEUL agent** générant du code de production (C#/.NET) |
| `architecture-csharp` | Architecte .NET | Décisions architecturales, ADR, conception d'API |
| `persistance-csharp` | Persistance des données | Entity Framework Core, Dapper, migrations |
| `tests-integration-csharp` | Tests d'intégration | xUnit/NUnit/MSTest, tests E2E |
| `ui-ux-csharp` | Designer UI/UX | Patterns WPF/MAUI/Blazor, ergonomie |
| `accessibilite-csharp` | Accessibilité | WCAG 2.1, compatibilité lecteurs d'écran |
| `ci-cd-csharp` | Ingénieur CI/CD | GitHub Actions, Azure DevOps, NuGet |
| `monitoring-csharp` | Monitoring | Serilog, OpenTelemetry, Application Insights |
| `performance-csharp` | Analyste performance | BenchmarkDotNet, profilage (**analyse uniquement**) |
| `optimisation-csharp` | Optimiseur de performance | Span<T>, ArrayPool, optimisations mémoire |
| `i18n-csharp` | Internationalisation | Fichiers .resx, localisation |

#### Stack C++ Desktop (GUI, Qt 6) — niveau 3 `desktop`

| Agent | Rôle | Responsabilité |
|-------|------|----------------|
| `developpeur-cpp-desktop` | Développeur C++ | **SEUL agent** générant du code de production C++ (C++17, RAII, Google Style) |
| `architecture-cpp-desktop` | Architecte C++ | Décisions architecturales, ADR, organisation CMake, décomposition en modules internes |
| `persistance-cpp-desktop` | Persistance des données | SQLite via SQLiteCpp, JSON (nlohmann), migrations de schéma |
| `tests-integration-cpp-desktop` | Tests d'intégration | GoogleTest avec dépendances réelles, QtTest pour l'UI, flux E2E |
| `ui-ux-cpp-desktop` | Designer UI/UX | Patterns Qt 6 Widgets/QML, design Fluent, ergonomie |
| `accessibilite-cpp-desktop` | Accessibilité | WCAG 2.1 AA, QAccessible, compatibilité Narrator/NVDA |
| `ci-cd-cpp-desktop` | Ingénieur CI/CD | GitHub Actions, builds MSVC, cache vcpkg, CPack/WIX |
| `monitoring-cpp-desktop` | Monitoring | spdlog + fmt, crash reporting (Crashpad/Sentry), télémétrie opt-in |
| `performance-cpp-desktop` | Analyste performance | Tracy, Google Benchmark, sanitizers, profilage (**analyse uniquement**) |
| `optimisation-cpp-desktop` | Optimiseur de performance | Move semantics, std::pmr, localité de cache, parallélisation |
| `i18n-cpp-desktop` | Internationalisation | Qt Linguist (.ts/.qm), lupdate/lrelease, pluriels, formats locaux |

**Stack par défaut supposée par les agents C++ Desktop** (modifiable via le CLAUDE.md du projet) :
- C++17, MSVC, Windows desktop GUI
- CMake 3.20+ avec presets, vcpkg en mode manifest
- Qt 6 (Widgets), GoogleTest + GMock, SQLite + SQLiteCpp, spdlog + fmt
- Google C++ Style Guide, clang-tidy + cppcheck + IWYU
- GitHub Actions pour la CI/CD

#### Stack C++ Console (CLI / service / bibliothèque) — niveau 3 `console`

| Agent | Rôle | Responsabilité |
|-------|------|----------------|
| `developpeur-cpp-console` | Développeur C++ | **SEUL agent** générant du code de production C++ (C++17, RAII, Win32, services) |
| `architecture-cpp-console` | Architecte C++ | Décisions architecturales, ADR, stratégie ABI, organisation CMake/bibliothèques |
| `persistance-cpp-console` | Persistance des données | SQLite via SQLiteCpp, JSON (nlohmann), migrations de schéma |
| `tests-integration-cpp-console` | Tests d'intégration | GoogleTest avec dépendances réelles, processus enfants Win32, E2E CLI/service |
| `ci-cd-cpp-console` | Ingénieur CI/CD | GitHub Actions, builds MSVC, cache vcpkg, CPack/WIX |
| `monitoring-cpp-console` | Monitoring | spdlog + fmt, crash reporting (Crashpad/Sentry), télémétrie opt-in |
| `performance-cpp-console` | Analyste performance | Tracy, Google Benchmark, sanitizers, profilage (**analyse uniquement**) |
| `optimisation-cpp-console` | Optimiseur de performance | Move semantics, std::pmr, localité de cache, parallélisation |

**Stack par défaut supposée par les agents C++ Console** (modifiable via le CLAUDE.md du projet) :
- C++17, MSVC, Windows console / service / bibliothèque
- CMake 3.20+ avec presets, vcpkg en mode manifest
- Pas d'UI ; API Win32, GoogleTest + GMock, SQLite + SQLiteCpp, spdlog + fmt
- Google C++ Style Guide, clang-tidy + cppcheck + IWYU
- GitHub Actions pour la CI/CD

#### Stack C++ Serveur (services réseau / backend) — niveau 3 `serveur`

| Agent | Rôle | Responsabilité |
|-------|------|----------------|
| `developpeur-cpp-serveur` | Développeur C++ | **SEUL agent** générant du code de production C++ (C++17/20, I/O asynchrone, Asio) |
| `architecture-cpp-serveur` | Architecte C++ | Décisions architecturales, ADR, conception d'API (gRPC/REST), scalabilité |
| `persistance-cpp-serveur` | Persistance des données | PostgreSQL (libpqxx), cache Redis, pooling de connexions, transactions |
| `tests-integration-cpp-serveur` | Tests d'intégration | GoogleTest avec base/réseau réels, client/serveur in-process, tests de charge |
| `ci-cd-cpp-serveur` | Ingénieur CI/CD | GitHub Actions (MSVC + Linux), images Docker, registre, déploiement |
| `monitoring-cpp-serveur` | Monitoring | Logs structurés spdlog, métriques Prometheus, tracing OpenTelemetry, health checks |
| `performance-cpp-serveur` | Analyste performance | Profilage débit/latence, tests de charge, p99 (**analyse uniquement**) |
| `optimisation-cpp-serveur` | Optimiseur de performance | Réduction d'allocations, zero-copy, lock-free, batching, réglage des pools |

**Stack par défaut supposée par les agents C++ Serveur** (modifiable via le CLAUDE.md du projet) :
- C++17 (C++20 optionnel), MSVC + Linux (GCC/Clang) — les serveurs sont souvent multiplateformes
- CMake 3.20+ avec presets, vcpkg en mode manifest
- Boost.Asio, gRPC + Protobuf, GoogleTest + GMock, spdlog + fmt
- PostgreSQL (libpqxx), Redis, SQLite pour les déploiements mono-nœud
- Google C++ Style Guide, clang-tidy + cppcheck + IWYU
- Docker, GitHub Actions pour la CI/CD

#### Agents C++ partagés — niveau 2 (`-cpp`)

Agents C++ génériques, partagés par toutes les spécificités C++ via la cascade (utilisés lorsqu'aucun agent de niveau 3 n'existe pour le rôle) :

| Agent | Rôle | Responsabilité |
|-------|------|----------------|
| `documentation-cpp` | Rédacteur technique | README, CONTRIBUTING, Doxygen, index des ADR, diagrammes Mermaid |
| `tests-unitaires-cpp` | Ingénieur tests unitaires | Tests unitaires GoogleTest/GMock, fixtures, couverture |
| `securite-cpp` | Spécialiste sécurité | Audit de sécurité C++/Windows (mémoire, validation d'entrées, durcissement MSVC) |

#### Créer des agents pour d'autres plateformes

Pour adapter ce système au **Web**, au **Backend** ou à d'autres plateformes, créez des variantes :

**Frontend Web** (React/Vue/Angular) :
- `developpeur-web` : implémentation TypeScript/React
- `architecture-web` : architecture frontend, gestion d'état
- `tests-integration-web` : tests E2E Cypress/Playwright
- `ui-ux-web` : design responsive, accessibilité (WCAG)
- `ci-cd-web` : builds Webpack/Vite, déploiement Vercel/Netlify

**Backend** (Node.js/Python/Go) :
- `developpeur-backend` : implémentation d'API
- `architecture-backend` : microservices, REST/GraphQL
- `persistance-backend` : PostgreSQL/MongoDB/Redis
- `ci-cd-backend` : Docker, Kubernetes, déploiement cloud

**Note** : les agents Android, C#/.NET et C++ sont déjà disponibles. Copiez les agents existants depuis `.claude/agents/` et adaptez leur contenu à votre stack.

---

## 🏗️ Structure du projet

```
/
├── .claude/
│   └── agents/              # Définitions des agents IA (60 agents)
│       ├── orchestrateur.md
│       ├── produit.md
│       ├── revue-code.md
│       ├── release-versioning.md
│       ├── tests-unitaires.md
│       ├── documentation.md
│       ├── securite.md
│       ├── developpeur-android.md  # Stack Android
│       ├── architecture-android.md
│       ├── developpeur-csharp.md   # Stack C#/.NET
│       ├── architecture-csharp.md
│       └── ...
├── docs/
│   ├── specifications/             # Spécifications fonctionnelles (le cas échéant)
│   └── architecture/               # Documentation d'architecture, ADR
├── src/                            # Code source de l'application
├── CLAUDE.md                       # Ce fichier - guide des agents IA
└── README.md                       # README du projet

```

---

## 🚀 Comment utiliser ce modèle pour votre projet

### Étape 1 : définir votre projet

Mettez à jour les sections ci-dessous avec les informations spécifiques à votre projet.

### Étape 2 : sélectionner/adapter les agents

1. **Conservez les agents génériques** tels quels (ils fonctionnent pour tout projet)
2. **Créez les agents spécifiques à la plateforme** :
   - Copiez les agents Android existants depuis `.claude/agents/`
   - Renommez-les (p. ex. `developpeur-web.md`, `persistance-postgres.md`)
   - Adaptez le contenu à votre stack technique
3. **Mettez à jour l'agent orchestrateur** pour lister vos agents dans `orchestrateur.md`

### Étape 3 : documenter vos workflows

Définissez comment les agents collaborent pour votre projet spécifique (voir « Workflows des agents » ci-dessous).

---

## 📝 INFORMATIONS SPÉCIFIQUES AU PROJET

> **👇 Remplissez les sections ci-dessous pour votre projet**

### Présentation du projet

**Nom du projet** : [Nom de votre projet]

**Description** : [Brève description de ce que fait votre projet]

**Stack technologique** :
- **Langage** : [p. ex. Kotlin, TypeScript, Python, Go]
- **Framework** : [p. ex. Jetpack Compose, React, Django, Gin]
- **Plateforme** : [p. ex. Android, Web, iOS, Desktop, API Backend]
- **Base de données** : [p. ex. Room/SQLite, PostgreSQL, MongoDB]
- **Architecture** : [p. ex. Clean Architecture, MVC, microservices]

### Structure du dépôt

```
[Décrivez ici votre structure de dossiers spécifique]
```

### Vision et périmètre

**Vision** : [Quel problème ce projet résout-il ?]

**Dans le périmètre** :
- [Fonctionnalité 1]
- [Fonctionnalité 2]
- [Fonctionnalité 3]

**Hors périmètre** :
- [Ce que vous ne construirez pas]
- [Fonctionnalités futures]

### Spécifications

**Document principal** : [Chemin vers vos spécifications, p. ex. `docs/specifications/main.md`]

**Sections clés** :
- [Section 1 : ...]
- [Section 2 : ...]

### Standards et conventions

**Style de code** : [p. ex. conventions Kotlin, Airbnb JavaScript Style Guide]

**Tests** : [p. ex. JUnit 5 + Mockk, Jest, pytest]

**Documentation** : [p. ex. KDoc, JSDoc, PyDoc]

**Format des commits** : [p. ex. Conventional Commits 1.0.0]

**Versionnage** : [p. ex. SemVer 2.0.0]

---

## 🔄 Workflows des agents

### Workflow 1 : nouvelle fonctionnalité

```
Demande utilisateur
    ↓
orchestrateur (analyse et achemine)
    ↓
produit (valide le périmètre, crée la user story)
    ↓
specifications (rédige le SRS / les spécifications détaillées)
    ↓
architecture-* (conçoit la solution, rédige l'ADR)
    ↓
developpeur-* (implémente le code)
    ↓
tests-unitaires + tests-integration-* (rédigent les tests)
    ↓
revue-code (relit, suggère des améliorations)
    ↓
ui-ux-* + accessibilite-* (valident l'UX/accessibilité)
    ↓
securite (audit de sécurité)
    ↓
Terminé ✅
```

### Workflow 2 : correction de bug

```
Rapport de bug
    ↓
orchestrateur
    ↓
developpeur-* (corrige le bug)
    ↓
tests-unitaires (ajoute un test de non-régression)
    ↓
revue-code (valide le correctif)
    ↓
Terminé ✅
```

### Workflow 3 : optimisation des performances

```
Problème de performance
    ↓
orchestrateur
    ↓
performance-* (analyse, mesure, identifie les goulots d'étranglement)
    ↓
optimisation-* (implémente les optimisations)
    ↓
performance-* (valide les améliorations)
    ↓
revue-code (contrôle de la qualité du code)
    ↓
Terminé ✅
```

### Workflow 4 : release

```
Demande de release
    ↓
orchestrateur
    ↓
release-versioning (détermine la version, met à jour le CHANGELOG)
    ↓
ci-cd-* (construit les artefacts, exécute les tests)
    ↓
securite (contrôle de sécurité final)
    ↓
release-versioning (crée le tag Git)
    ↓
ci-cd-* (déploie en production/sur le store)
    ↓
monitoring-* (surveille la santé de la release)
    ↓
Terminé ✅
```

---

## 🎯 Principes de coordination des agents

### 1. Responsabilité unique

Chaque agent a **UN rôle précis** :
- ✅ `developpeur-*` : écrit le code de production
- ✅ `tests-*` : écrit les tests
- ✅ `revue-code` : relit le code (ne modifie jamais)
- ❌ Aucun chevauchement entre les agents

### 2. Points de contrôle qualité

Chaque modification passe par plusieurs couches de validation :
1. **Implémentation** (`developpeur-*`)
2. **Tests** (`tests-unitaires`, `tests-integration-*`)
3. **Revue de code** (`revue-code`)
4. **UX/Accessibilité** (`ui-ux-*`, `accessibilite-*`)
5. **Sécurité** (`securite`)
6. **Performance** (`performance-*`, `optimisation-*`)

### 3. L'orchestrateur ne code jamais

L'agent `orchestrateur` :
- ✅ Analyse les demandes
- ✅ Achemine vers les agents appropriés
- ✅ Coordonne les workflows
- ❌ Ne génère **JAMAIS** de code directement

### 4. Binômes (agents appariés)

Certains agents travaillent en binôme :
- **performance-\*** + **optimisation-\*** : analyse → implémentation
- **architecture-\*** + **developpeur-\*** : conception → code
- **developpeur-\*** + **tests-\*** : code → tests

---

## 📖 Documents clés

### Pour les assistants IA

- **CLAUDE.md** (ce fichier) : guide principal des agents IA
- **.claude/agents/*.md** : définitions individuelles des agents

### Pour les développeurs

- **README.md** : présentation du projet pour les humains
- **CONTRIBUTING.md** : comment contribuer
- **docs/specifications/** : spécifications fonctionnelles
- **docs/architecture/** : documentation d'architecture et ADR

---

## 🔧 Maintenance

### Ajouter un nouvel agent

1. Créez `.claude/agents/nom-de-votre-agent.md`
2. Suivez la structure standard (voir les agents existants)
3. Mettez à jour `orchestrateur.md` pour y inclure le nouvel agent
4. Mettez à jour les règles de routage dans `orchestrateur.md`
5. Mettez à jour ce fichier CLAUDE.md pour documenter le nouvel agent

### Mettre à jour les workflows des agents

Lorsque vous modifiez la façon dont les agents collaborent :
1. Mettez à jour les diagrammes de workflow dans ce fichier
2. Mettez à jour les règles de routage dans `orchestrateur.md`
3. Communiquez les changements à tous les agents concernés

---

## 📚 Références

### Ressources externes

- **OWASP Top 10** (Web/Mobile/API) : https://owasp.org/
- **SemVer 2.0.0** : https://semver.org/
- **Conventional Commits** : https://www.conventionalcommits.org/
- **Keep a Changelog** : https://keepachangelog.com/

### Références internes

- Conception de l'architecture d'agents : [docs/architecture/agents-architecture.md] (si présent)

---

## 🤝 Contribuer à ce modèle

Si vous améliorez cette architecture d'agents IA, envisagez de partager vos améliorations :
1. Documentez les nouveaux types d'agents que vous avez créés
2. Partagez les patterns de workflow efficaces que vous avez découverts
3. Reversez les améliorations apportées aux agents génériques

---

**Historique des versions** :
- **1.0.0** (2026-01-23) : modèle générique initial

---

**Fin de CLAUDE.md**

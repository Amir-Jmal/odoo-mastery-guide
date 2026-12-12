# Odoo Mastery Guide — Formation technique Odoo 19.0 Community

> **Comprehensive Odoo Developer Learning Guide** — Architecture, Python ORM, XML Views, Security, Advanced Development, Testing and Interview Preparation.

![Odoo](https://img.shields.io/badge/Odoo-19.0%20Community-714B67) ![Python](https://img.shields.io/badge/Python-%E2%89%A5%203.10-3776AB) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-%E2%89%A5%2013-336791) ![Langue](https://img.shields.io/badge/langue-fran%C3%A7ais-blue)

## Présentation

Formation intensive orientée **développeur / consultant technique Odoo**, conçue pour être étudiée en **2 à 3 jours** avant un entretien. Tout le code cible **Odoo 19.0** ; les syntaxes obsolètes (≤ 18) sont signalées comme telles.

Le guide est construit autour d'un **module fil rouge**, `library_mgmt` (gestion de bibliothèque : livres, membres, prêts), développé progressivement de chapitre en chapitre, puis complété par 15 exercices pratiques et une préparation complète à l'entretien technique.

## Objectifs pédagogiques

À l'issue de ce parcours, vous serez capable de :

- expliquer **l'architecture interne d'Odoo** (serveur, workers, PostgreSQL, transactions, cycle de vie d'une requête, chargement des modules) ;
- maîtriser **l'ORM** : modèles, champs, relations, recordsets, décorateurs, champs calculés, contraintes, domaines, cache et prefetch ;
- écrire des **vues XML** (form, list, search, kanban…), des actions, des menus et les **hériter proprement avec XPath** ;
- mettre en place une **sécurité complète** : groupes, ACL, record rules, multi-société, et éviter les failles classiques (injection SQL, XSS, `sudo()` abusif) ;
- développer des fonctionnalités **avancées** : héritage des modèles standards, wizards, séquences, crons, rapports QWeb, controllers, `mail.thread`, API JSON-2, scripts de migration ;
- **tester et optimiser** un module (TransactionCase, HttpCase, `Form`, N+1, profiling) ;
- répondre avec assurance aux **questions d'entretien** techniques, corriger du code défectueux et concevoir un module de bout en bout.

## Public cible

- Développeurs Python souhaitant se spécialiser sur Odoo.
- Développeurs Odoo (versions 16 à 18) qui veulent se mettre à jour sur **Odoo 19**.
- Consultants techniques / fonctionnels-techniques préparant un **entretien technique Odoo**.

## Prérequis

- Vous connaissez **Python** (classes, héritage, décorateurs) et les **bases d'Odoo** (utilisation de l'interface, notion de module).
- Notions de **SQL / PostgreSQL** et de **XML**.
- Pour pratiquer : installez **Odoo 19 Community** (Python ≥ 3.10, PostgreSQL ≥ 13), lancez `odoo-bin shell` pour tester l'ORM, et réalisez les exercices du chapitre 07.

## Table des matières

| # | Chapitre | Contenu |
|---|---|---|
| 01 | [Architecture](docs/01-architecture.md) | Architecture multicouche, serveur `odoo-bin` et workers, PostgreSQL et transactions, modules et `addons_path`, manifest et `__init__.py`, installation/mise à jour, dépendances, Community vs Enterprise, cycle de vie d'une requête, **tableau des changements 17 → 19** |
| 02 | [Python & ORM](docs/02-python-orm.md) | Types de modèles, `_name`/`_inherit`/`_inherits`/`_rec_name`, champs et attributs, relations et `Command`, recordsets et Environment, CRUD, `filtered`/`mapped`/`sorted`, décorateurs (`depends`, `onchange`, `constrains`, `ondelete`, `private`), champs calculés/stockés/related, défauts, contraintes `models.Constraint`, domaines et classe `Domain`, cache/prefetch, transactions et exceptions |
| 03 | [Vues XML](docs/03-views-xml.md) | Records XML, vues form/list/search/kanban/calendar/graph/pivot, actions, menus, domains/contexts, `invisible`/`readonly`/`required`, boutons, widgets, héritage et XPath |
| 04 | [Sécurité](docs/04-security.md) | Groupes (privilèges Odoo 19), ACL, CRUD, record rules et leur combinaison, champs, multi-société, `sudo()`, `check_access`, méthodes publiques, controllers, injection SQL, XSS |
| 05 | [Développement avancé](docs/05-advanced-development.md) | Héritage des modèles standards, extension de `res.partner` et des vues, `super()`, modularité, wizards, `ir.sequence`, `ir.cron` (`_commit_progress`), server actions, rapports QWeb, controllers (`jsonrpc`), `mail.thread`, dépendances, import/export, API JSON-2, scripts de migration |
| 06 | [Tests & performance](docs/06-testing-performance.md) | TransactionCase/HttpCase (et la disparition de SavepointCase), tests complets, `Form`, lancement des tests, logging, debugging, exceptions, optimisation ORM, N+1, sécurité des méthodes publiques, bonnes pratiques |
| 07 | [Exercices pratiques](docs/07-practical-exercises.md) | **15 exercices progressifs** avec solutions expliquées |
| 08 | [Préparation à l'entretien](docs/08-interview-preparation.md) | **60 questions** + **20 avancées** + **10 corrections de code** + **5 conceptions de module** + **10 bonnes pratiques**, plan de révision et questions à poser |
| — | [Glossaire](GLOSSARY.md) | Glossaire des termes techniques avec renvois aux chapitres |

## Parcours d'apprentissage recommandé

Lisez les chapitres **dans l'ordre** : chacun s'appuie sur le module fil rouge `library_mgmt`. Testez chaque exemple au fur et à mesure.

| Étape | Lecture | Pratique |
|---|---|---|
| **Jour 1 — Fondations** | [01 Architecture](docs/01-architecture.md) → [02 Python & ORM](docs/02-python-orm.md) | Installer Odoo 19 + PostgreSQL, tester l'ORM dans `odoo-bin shell`, exercices 1 à 5 |
| **Jour 2 — Interface, sécurité, avancé** | [03 Vues XML](docs/03-views-xml.md) → [04 Sécurité](docs/04-security.md) → [05 Développement avancé](docs/05-advanced-development.md) | Exercices 6 à 12 (tester la sécurité avec un utilisateur non admin) |
| **Jour 3 — Qualité et simulation d'entretien** | [06 Tests & performance](docs/06-testing-performance.md) → [08 Préparation à l'entretien](docs/08-interview-preparation.md) | Exercices 13 à 15, questions à voix haute, corrections de code chronométrées |

Le plan de révision détaillé, créneau par créneau, est dans [08-interview-preparation.md §F](docs/08-interview-preparation.md#f-plan-de-révision-sur-3-jours). Gardez le [glossaire](GLOSSARY.md) ouvert pendant la lecture.

## Architecture du module fil rouge

```
library_mgmt  (depends: base, mail)
├── library.book          livres : titre, ISBN, exemplaires, tags, auteurs, état
├── library.tag           étiquettes
├── library.loan          prêts : référence (séquence), livre, membre, dates, état, pénalité, chatter
├── res.partner (ext.)    membres : carte, prêts, smart button
├── library.loan.return.wizard   retour groupé
├── sécurité              groupes User/Administrator (privilège 19), ACL, record rules
├── automatisations       cron de relance + template mail, rapport PDF
├── controllers           catalogue public, route JSON
└── tests                 TransactionCase, Form, droits

library_sale  (depends: library_mgmt, sale ; auto_install)   module pont
```

## Version cible et différences entre versions

> [!IMPORTANT]
> **Version cible : Odoo 19.0 Community.** Une grande partie du code ne fonctionne pas tel quel sur Odoo ≤ 18, et inversement : de nombreuses API ont changé (contraintes SQL, groupes, routes JSON, API externe, domaines…). Les syntaxes obsolètes sont signalées dans le texte.

### Les changements Odoo 19 à connaître absolument

| Sujet | Odoo 19 |
|---|---|
| Contraintes SQL | `models.Constraint(...)`, `models.Index(...)` — `_sql_constraints` ignoré |
| Groupes | `res.groups.privilege` / `privilege_id`, `user_ids`, `res.users.group_ids` |
| Routes JSON | `type='jsonrpc'` |
| API externe | JSON-2 (`/json/2/<model>/<method>`) ; XML-RPC/JSON-RPC dépréciés |
| Méthodes RPC | `@api.private` |
| Domaines | `odoo.fields.Domain` ; `odoo.osv` déprécié |
| Environnement | `self.env.cr/context/uid` ; `self._cr/_context/_uid` dépréciés |
| Agrégation | `_read_group` / `formatted_read_group` ; `read_group` déprécié |
| Crons | `_commit_progress()` ; plus de `numbercall`/`doall` |
| Démo | non chargée par défaut (`--with-demo`) |
| Prérequis | Python ≥ 3.10, PostgreSQL ≥ 13 |
| Hérités de 17/18 | `invisible="expr"` (plus d'`attrs`), `<list>`, `<chatter/>`, kanban `card`, `check_access`, `aggregator`, `_compute_display_name` |

> [!WARNING]
> Le site de documentation publie aussi des versions SaaS (`saas-19.x`) et une 20.0 : certaines nouveautés (ex. `ir.access`, Python 3.12 minimum) ne concernent **pas** 19.0. Vérifiez toujours que l'URL de la doc contient `/19.0/`.

Certains détails de bas niveau (signature exacte de `ir.cron._commit_progress`, helpers de `HttpCase`, noms d'éléments dans les vues standard ciblées par XPath) évoluent entre versions mineures : ils sont signalés dans le texte, à vérifier dans le code source de votre installation (`odoo/addons/base/...`, `odoo/tests/common.py`).

## Documentation officielle Odoo (sources utilisées)

- Documentation Odoo 19.0 (développeur) : https://www.odoo.com/documentation/19.0/developer.html
- ORM API : https://www.odoo.com/documentation/19.0/developer/reference/backend/orm.html
- Changelog ORM : https://www.odoo.com/documentation/19.0/developer/reference/backend/orm/changelog.html
- Security : https://www.odoo.com/documentation/19.0/developer/reference/backend/security.html
- Actions : https://www.odoo.com/documentation/19.0/developer/reference/backend/actions.html
- Data files : https://www.odoo.com/documentation/19.0/developer/reference/backend/data.html
- Module manifests : https://www.odoo.com/documentation/19.0/developer/reference/backend/module.html
- View architectures : https://www.odoo.com/documentation/19.0/developer/reference/user_interface/view_architectures.html
- View records : https://www.odoo.com/documentation/19.0/developer/reference/user_interface/view_records.html
- QWeb reports : https://www.odoo.com/documentation/19.0/developer/reference/backend/reports.html
- Web controllers : https://www.odoo.com/documentation/19.0/developer/reference/backend/http.html
- Mixins : https://www.odoo.com/documentation/19.0/developer/reference/backend/mixins.html
- Testing : https://www.odoo.com/documentation/19.0/developer/reference/backend/testing.html
- Performance : https://www.odoo.com/documentation/19.0/developer/reference/backend/performance.html
- External JSON-2 API : https://www.odoo.com/documentation/19.0/developer/reference/external_api.html
- CLI : https://www.odoo.com/documentation/19.0/developer/reference/cli.html
- Installation (prérequis) : https://www.odoo.com/documentation/19.0/administration/on_premise/source.html
- Coding guidelines : https://www.odoo.com/documentation/19.0/contributing/development/coding_guidelines.html
- Tutoriel Server Framework 101 : https://www.odoo.com/documentation/19.0/developer/tutorials/server_framework_101.html

## Structure du repository

```
odoo-mastery-guide/
├── README.md          ce fichier
├── GLOSSARY.md        glossaire technique
├── docs/              les 8 chapitres
└── assets/            images et schémas
```

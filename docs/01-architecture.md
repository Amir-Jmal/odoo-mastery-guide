# 01 — Architecture d'Odoo 19

> **Objectif** : comprendre ce qui se passe *réellement* entre un clic dans le navigateur et une ligne écrite dans PostgreSQL, et savoir expliquer comment un module est trouvé, chargé, installé et mis à jour.

## Table des matières

1. [Vue d'ensemble : architecture multicouche](#1-vue-densemble--architecture-multicouche)
2. [Le serveur Odoo (`odoo-bin`)](#2-le-serveur-odoo-odoo-bin)
3. [PostgreSQL et interactions avec le serveur](#3-postgresql-et-interactions-avec-le-serveur)
4. [Modules, addons et `addons_path`](#4-modules-addons-et-addons_path)
5. [Le manifest et les fichiers `__init__.py`](#5-le-manifest-et-les-fichiers-__init__py)
6. [Chargement et installation d'un module](#6-chargement-et-installation-dun-module)
7. [Dépendances entre modules](#7-dépendances-entre-modules)
8. [Community vs Enterprise](#8-community-vs-enterprise)
9. [Cycle de vie d'une requête utilisateur](#9-cycle-de-vie-dune-requête-utilisateur)
10. [Ce qui a changé récemment (17 → 19)](#10-ce-qui-a-changé-récemment-17--19)
11. [Questions d'entretien](#11-questions-dentretien)

---

## 1. Vue d'ensemble : architecture multicouche

Odoo est une application **web 3 tiers** écrite en Python (serveur) et JavaScript (client, framework **OWL**), avec **PostgreSQL** comme unique SGBD supporté.

```
┌──────────────────────────────────────────────────────────────────────┐
│  COUCHE PRÉSENTATION (navigateur)                                    │
│  Web client OWL 2 : actions, vues (form/list/kanban…), services JS   │
│  Site web / portail : pages QWeb rendues côté serveur                │
└───────────────▲───────────────────────────────┬──────────────────────┘
                │ HTML / JSON-RPC (/web/dataset/call_kw…)│
┌───────────────┴───────────────────────────────▼──────────────────────┐
│  COUCHE HTTP  (odoo/http.py, Werkzeug)                               │
│  Application WSGI → Request → session → Dispatcher (http | jsonrpc)  │
│  Controllers (@http.route)                                           │
├──────────────────────────────────────────────────────────────────────┤
│  COUCHE MÉTIER  (modèles Python des addons)                          │
│  Classes models.Model : champs, méthodes métier, @api.depends…       │
├──────────────────────────────────────────────────────────────────────┤
│  ORM  (odoo/orm, odoo/models.py, odoo/fields.py)                     │
│  Registry, Environment, recordsets, cache, prefetch, sécurité        │
│  (ACL + record rules), génération SQL (objet SQL), flush/invalidate  │
└───────────────▲───────────────────────────────┬──────────────────────┘
                │ psycopg2 (pool de connexions) │
┌───────────────┴───────────────────────────────▼──────────────────────┐
│  COUCHE DONNÉES : PostgreSQL ≥ 13 (Odoo 19)                          │
│  Une base = une instance Odoo (tables métier + tables ir_* / res_*)  │
└──────────────────────────────────────────────────────────────────────┘
```

### Points clés à savoir dire en entretien

| Couche | Rôle | Technologies |
|---|---|---|
| Client web | Affiche les vues décrites en XML, appelle les méthodes du serveur | OWL 2, QWeb (côté client), services JS, assets bundles |
| HTTP | Routage, sessions, CSRF, authentification, sérialisation | Werkzeug, `odoo.http` |
| Métier | Règles de gestion propres à chaque module | Python, décorateurs `odoo.api` |
| ORM | Mapping objet ↔ relationnel, sécurité, cache | `odoo.models`, `odoo.fields` |
| Données | Persistance, transactions, contraintes | PostgreSQL |

**Le point le plus important** : en Odoo, **la vue n'est pas du code client écrit à la main**. Elle est une *description* (architecture XML stockée dans `ir.ui.view`) que le client web interprète. Le développeur back-end écrit donc surtout : des modèles Python, des vues XML, des règles de sécurité (CSV/XML) et des données.

### La « métadonnée » est stockée en base

Odoo est *autodescriptif* : les modèles, champs, vues, menus, actions, droits… sont **eux-mêmes des enregistrements** :

| Concept | Modèle technique | Table |
|---|---|---|
| Modèles | `ir.model` | `ir_model` |
| Champs | `ir.model.fields` | `ir_model_fields` |
| Vues | `ir.ui.view` | `ir_ui_view` |
| Menus | `ir.ui.menu` | `ir_ui_menu` |
| Actions fenêtre | `ir.actions.act_window` | `ir_act_window` |
| Droits d'accès | `ir.model.access` | `ir_model_access` |
| Règles d'enregistrement | `ir.rule` | `ir_rule` |
| Identifiants externes | `ir.model.data` | `ir_model_data` |
| Modules | `ir.module.module` | `ir_module_module` |

C'est pour cela qu'on peut voir et modifier tout cela en **mode développeur** (`?debug=1`) dans *Paramètres → Technique*.

---

## 2. Le serveur Odoo (`odoo-bin`)

### 2.1 Démarrage

```bash
# Lancement minimal en développement
./odoo-bin -c ~/odoo.conf -d ma_base --dev=all

# Installer un module puis s'arrêter (CI, scripts)
./odoo-bin -c ~/odoo.conf -d ma_base -i library_mgmt --stop-after-init

# Mettre à jour un module (recharge Python + XML/CSV)
./odoo-bin -c ~/odoo.conf -d ma_base -u library_mgmt

# Créer une base avec données de démo (Odoo 19 : plus chargées par défaut)
./odoo-bin -c ~/odoo.conf -d demo_db -i base --with-demo --stop-after-init

# Shell interactif avec un env prêt à l'emploi
./odoo-bin shell -c ~/odoo.conf -d ma_base
```

> **Changement important (18.3 → 19.0)** : les **données de démonstration ne sont plus chargées par défaut** à la création d'une base. Il faut l'option `--with-demo` (ou cocher la case dans le gestionnaire de bases). Source : changelog ORM officiel.

### 2.2 Fichier de configuration (`odoo.conf`)

```ini
[options]
addons_path = /opt/odoo/odoo/addons,/opt/odoo/addons,/opt/custom-addons
db_host = localhost
db_port = 5432
db_user = odoo
db_password = odoo
admin_passwd = un_mot_de_passe_maitre_fort   ; protège le gestionnaire de bases
dbfilter = ^%d$                             ; base choisie selon le sous-domaine
list_db = False                             ; cache la liste des bases en prod
proxy_mode = True                           ; derrière Nginx (X-Forwarded-*)
workers = 4                                 ; >0 = mode multi-process
max_cron_threads = 2
limit_time_cpu = 60
limit_time_real = 120
limit_memory_soft = 2147483648
limit_memory_hard = 2684354560
gevent_port = 8072                          ; websocket / bus (temps réel)
log_level = info
```

### 2.3 Modes d'exécution

| Mode | Activation | Fonctionnement | Usage |
|---|---|---|---|
| **Threaded** | `workers = 0` (défaut) | Un seul process, un thread par requête | Développement |
| **Prefork (multi-process)** | `workers > 0` | Un process maître + N workers HTTP + workers cron + un process **gevent** pour le websocket/bus | Production |
| **Gevent** | lancé automatiquement en prefork sur `gevent_port` | Connexions longues (bus, notifications temps réel, chat) | Temps réel |

En mode prefork, chaque worker est **recyclé** s'il dépasse `limit_memory_soft`, ou **tué** s'il dépasse `limit_time_cpu`/`limit_time_real` — c'est une protection contre les fuites mémoire et les requêtes infinies.

Règle de dimensionnement souvent citée dans la doc de déploiement : *workers ≈ (nb CPU × 2) + 1*, puis ajuster selon la RAM (≈ 1 worker pour 6 utilisateurs simultanés comme ordre de grandeur).

### 2.4 Le Registry

À la première requête sur une base, Odoo construit le **Registry** de cette base (`odoo.modules.registry.Registry`) :

1. lit `ir_module_module` pour connaître les modules **installés** ;
2. importe leur code Python ;
3. **assemble les classes** : pour chaque `_name`, Odoo empile toutes les classes qui le définissent ou en héritent (via `_inherit`) et construit une classe finale par MRO Python ;
4. stocke `registry['res.partner']` → classe finale.

```
Registry (une par base)
 ├── 'res.partner'   → classe finale = base.ResPartner + mail.ResPartner + mon_module.ResPartner …
 ├── 'library.book'  → classe finale
 └── …
```

Conséquence : **l'ordre de chargement des modules (dépendances) détermine l'ordre de l'héritage**, donc l'ordre des appels `super()`.

---

## 3. PostgreSQL et interactions avec le serveur

### 3.1 Versions

- **Odoo 19 : PostgreSQL 13 minimum** (était 12 en Odoo 18).
- **Odoo 19 : Python 3.10 minimum**.

### 3.2 Mapping modèle → table

| Élément Odoo | PostgreSQL |
|---|---|
| `_name = 'library.book'` | table `library_book` (points → underscores) |
| `fields.Char()` | `varchar` |
| `fields.Text()`, `fields.Html()` | `text` |
| `fields.Integer()` | `int4` |
| `fields.Float()` | `numeric` ou `float8` selon `digits` |
| `fields.Monetary()` | `numeric` |
| `fields.Boolean()` | `bool` |
| `fields.Date()` / `Datetime()` | `date` / `timestamp` (UTC, sans fuseau) |
| `fields.Selection()` | `varchar` |
| `fields.Many2one()` | `int4` + **FOREIGN KEY** (`ondelete`) |
| `fields.One2many()` | **aucune colonne** (inverse d'un Many2one) |
| `fields.Many2many()` | **table de relation** `model1_model2_rel` |
| `fields.Char(translate=True)` | `jsonb` (`{"en_US": "...", "fr_FR": "..."}`) depuis Odoo 16 |
| `company_dependent=True` | `jsonb` (clé = id société) depuis Odoo 18 |
| `fields.Json()`, `fields.Properties()` | `jsonb` |
| Champ calculé non stocké | **aucune colonne** |

Colonnes automatiques (« magic fields ») : `id` (serial), `create_uid`, `create_date`, `write_uid`, `write_date`. `display_name` est un champ calculé non stocké.

### 3.3 Connexions et transactions

- Odoo maintient un **pool** de connexions psycopg2 (`db_maxconn`).
- **Une requête HTTP = un curseur = une transaction**. Si la méthode lève une exception, la transaction est **rollback** ; sinon elle est **commit** à la fin de la requête.
- Niveau d'isolation : **REPEATABLE READ**. En cas de conflit de sérialisation (deux transactions modifient la même ligne), PostgreSQL renvoie une erreur `SerializationFailure` et Odoo **rejoue automatiquement la requête** (jusqu'à quelques fois) — c'est pour cela qu'on ne doit jamais avoir d'effets de bord non transactionnels (envoi d'un e-mail SMTP direct, appel API externe) au milieu d'un traitement sans précaution.
- Le code accède au curseur via `self.env.cr` (et non plus `self._cr`, **déprécié en 19.0**).

```python
# Requête SQL brute — à n'utiliser que si l'ORM ne suffit pas
from odoo.tools import SQL

self.env.cr.execute(SQL(
    "SELECT id FROM library_book WHERE state = %s AND copies > %s",
    'available', 0,
))
ids = [row[0] for row in self.env.cr.fetchall()]
```

L'objet `SQL` (introduit en 17.0) compose les requêtes de façon sûre (paramètres échappés, identifiants via `SQL.identifier`). **Jamais** de concaténation de chaînes ou de f-string avec des valeurs utilisateur → injection SQL.

> ⚠️ Avant un `cr.execute` en lecture sur des données que l'ORM vient de modifier, il faut **flusher** : `self.env.flush_all()` (ou `self.env['library.book'].flush_model(['state'])`). Après un `UPDATE` SQL, il faut **invalider** le cache : `self.env['library.book'].invalidate_model(['state'])`.

---

## 4. Modules, addons et `addons_path`

### 4.1 Définitions

- **Module** (ou *addon*) : un dossier Python contenant un `__manifest__.py`. C'est l'unité d'installation/désinstallation.
- **`addons_path`** : liste ordonnée de répertoires où Odoo cherche les modules. Le **premier** dossier contenant un module d'un nom donné gagne.
- **Application** : un module avec `'application': True` (il apparaît dans le filtre *Applications*).

### 4.2 Arborescence type d'un module

```
library_mgmt/
├── __init__.py
├── __manifest__.py
├── models/
│   ├── __init__.py
│   ├── library_book.py
│   ├── library_loan.py
│   └── res_partner.py          # extension d'un modèle standard
├── wizard/
│   ├── __init__.py
│   └── loan_return_wizard.py
├── controllers/
│   ├── __init__.py
│   └── main.py
├── views/
│   ├── library_book_views.xml
│   ├── library_loan_views.xml
│   ├── res_partner_views.xml
│   └── library_menus.xml
├── wizard/loan_return_wizard_views.xml
├── security/
│   ├── library_security.xml    # groupes, privilèges, record rules
│   └── ir.model.access.csv     # ACL
├── data/
│   ├── ir_sequence_data.xml
│   └── ir_cron_data.xml
├── demo/
│   └── library_demo.xml
├── report/
│   ├── library_loan_report.xml
│   └── library_loan_templates.xml
├── static/
│   ├── description/icon.png
│   └── src/ (js, xml OWL, scss)
├── i18n/
│   └── fr.po
└── tests/
    ├── __init__.py
    └── test_library_loan.py
```

Conventions officielles (*Coding guidelines*) : un fichier par modèle principal, fichiers de vues nommés `<model>_views.xml`, menus dans un fichier dédié, identifiants XML `<model>_view_form`, `<model>_action`, `<module>_menu_root`…

---

## 5. Le manifest et les fichiers `__init__.py`

### 5.1 `__manifest__.py` complet commenté

```python
{
    'name': 'Library Management',             # Nom affiché dans Applications
    'version': '19.0.1.0.0',                  # <version Odoo>.<x>.<y>.<z> : sert aux scripts de migration
    'summary': 'Gestion des livres et des prêts',
    'description': """Module de démonstration pour la formation.""",
    'author': 'Amir J.',
    'website': 'https://example.com',
    'category': 'Services/Library',           # Catégorie dans la liste des apps
    'license': 'LGPL-3',                      # Obligatoire en pratique (sinon warning) ; OEEL-1 pour Enterprise
    'depends': ['base', 'mail'],              # Modules requis — chargés AVANT celui-ci
    'data': [                                 # Chargés à l'install ET à chaque update, DANS CET ORDRE
        'security/library_security.xml',      # 1. groupes (référencés par le CSV)
        'security/ir.model.access.csv',       # 2. ACL
        'data/ir_sequence_data.xml',
        'data/ir_cron_data.xml',
        'views/library_book_views.xml',       # 3. vues + actions
        'views/library_loan_views.xml',
        'views/res_partner_views.xml',
        'wizard/loan_return_wizard_views.xml',
        'report/library_loan_report.xml',
        'report/library_loan_templates.xml',
        'views/library_menus.xml',            # 4. menus en dernier (référencent les actions)
    ],
    'demo': ['demo/library_demo.xml'],        # Uniquement si la base a les données de démo
    'assets': {                               # Bundles JS/CSS (le web client OWL)
        'web.assets_backend': [
            'library_mgmt/static/src/**/*',
        ],
    },
    'external_dependencies': {'python': []},  # Bibliothèques pip requises
    'installable': True,
    'application': True,
    'auto_install': False,                    # True = s'installe seul si toutes les dépendances sont installées
    'post_init_hook': 'post_init_hook',       # Fonction appelée après l'installation
}
```

**Pourquoi l'ordre de `data` est critique** : chaque fichier est chargé séquentiellement. Si une vue référence une action (`%(action_id)d`) ou un groupe (`ref="group_x"`) défini dans un fichier *plus loin*, l'installation échoue avec `External ID not found`.

### 5.2 Les `__init__.py`

```python
# library_mgmt/__init__.py
from . import models
from . import wizard
from . import controllers


def post_init_hook(env):
    """Depuis Odoo 17, les hooks reçoivent directement un Environment."""
    env['library.book'].search([])._compute_something_initial()
```

```python
# library_mgmt/models/__init__.py
from . import library_book
from . import library_loan
from . import res_partner
```

Si un fichier Python n'est pas importé dans un `__init__.py`, **son modèle n'existe pas** : pas de table, et les vues qui le référencent provoquent une erreur à l'installation (« Model not found »). C'est l'erreur n°1 des débutants.

> Note Odoo 19 : le paquet `odoo` utilise désormais les *native namespaces* PEP 420 (changelog 18.2). Cela concerne le paquet `odoo.addons` lui-même ; **chaque module doit toujours avoir son `__init__.py`**.

---

## 6. Chargement et installation d'un module

### 6.1 Ce qui se passe lors d'un `-i library_mgmt`

```
1. Mise à jour de la liste des modules (scan de addons_path, lecture des manifests)
2. Résolution du graphe de dépendances (tri topologique)
3. Pour chaque module, dans l'ordre :
   a. pre_init_hook(env)                       (si défini)
   b. import Python  → classes ajoutées au Registry
   c. Construction du modèle final, puis _auto_init() :
        CREATE TABLE / ALTER TABLE ADD COLUMN, contraintes, index
   d. Insertion dans ir_model / ir_model_fields
   e. Chargement des fichiers 'data' (XML/CSV) dans l'ordre du manifest
        → chaque <record id="x"> crée une ligne + une entrée ir_model_data
          (module.x → model, res_id)
   f. Chargement des fichiers 'demo' si la base a la démo
   g. Mise à jour ir_module_module.state = 'installed'
   h. post_init_hook(env)                      (si défini)
4. Exécution des tests si --test-enable
5. Commit
```

### 6.2 Mise à jour (`-u`) : ce qui change et ce qui ne change pas

| Élément | À l'update (`-u module`) |
|---|---|
| Code Python | Rechargé **seulement au redémarrage du serveur** (le `-u` implique un redémarrage du registry) |
| Nouveaux champs stockés | Colonne ajoutée automatiquement |
| Champ supprimé du code | La colonne **reste** en base (données conservées) ; la ligne `ir_model_fields` est supprimée |
| Records XML normaux | **Réécrits** avec les valeurs du fichier (écrase les modifs utilisateur) |
| Records dans `<data noupdate="1">` | **Non réécrits** (créés seulement s'ils n'existent pas) |
| Records retirés du XML | **Supprimés** à la fin de l'update (si plus référencés par aucun fichier du module) |

**Règle** : séquences, crons, paramètres modifiables par le client, record rules personnalisables → `noupdate="1"`.

### 6.3 Les External IDs (`ir.model.data`)

Chaque record créé par XML/CSV reçoit un **identifiant externe** `module.identifiant` :

```python
book_categ = self.env.ref('library_mgmt.category_novel')          # lève ValueError si absent
partner = self.env.ref('base.main_partner', raise_if_not_found=False)
```

C'est ce mécanisme qui permet à Odoo de savoir, à la mise à jour, quel record mettre à jour au lieu d'en créer un nouveau.

### 6.4 Désinstallation

La désinstallation supprime les records créés par le module (via `ir.model.data`), les champs, les **tables** des modèles du module, et appelle `uninstall_hook(env)`. Les champs ajoutés à des modèles d'autres modules sont supprimés (colonnes droppées). Les données métier sont donc **perdues**.

---

## 7. Dépendances entre modules

### 7.1 Règles

- `depends` garantit que le module dépendant est installé **et chargé avant**.
- Si on utilise **n'importe quoi** d'un module (modèle, champ, vue héritée, external ID, groupe, mixin comme `mail.thread`), il faut le mettre dans `depends`.
- Installer un module installe automatiquement ses dépendances ; désinstaller un module désinstalle **tous les modules qui en dépendent**.
- Un module avec `auto_install: True` s'installe automatiquement quand **toutes** ses dépendances sont installées → c'est le mécanisme des **modules « pont »** (ex. `sale_stock` = `sale` + `stock`).
- `auto_install` peut aussi être une **liste** : le module s'installe dès que ces dépendances-là sont installées.

### 7.2 Exemple de module pont

```python
# library_sale/__manifest__.py
{
    'name': 'Library ↔ Sales bridge',
    'version': '19.0.1.0.0',
    'depends': ['library_mgmt', 'sale'],
    'auto_install': True,          # s'installe dès que library_mgmt ET sale sont présents
    'data': ['views/sale_order_views.xml'],
    'license': 'LGPL-3',
}
```

### 7.3 Dépendances circulaires

Interdites : Odoo ne peut pas trier le graphe. Solution : extraire le code commun dans un **troisième module de base** dont les deux dépendent, ou créer un module pont.

---

## 8. Community vs Enterprise

| Aspect | Community | Enterprise |
|---|---|---|
| Licence | **LGPL-3** (open source) | **OEEL-1** (propriétaire, abonnement) |
| Code source | dépôt public `odoo/odoo` | dépôt privé `odoo/enterprise` (en plus de Community) |
| Installation | `addons_path` Community | Community + dossier Enterprise **ajouté en tête** de `addons_path` |
| Framework ORM | identique | identique (Enterprise = modules supplémentaires) |
| UI | client web standard | `web_enterprise` : thème, responsive mobile avancé |
| Vues spécifiques | form, list, kanban, calendar, pivot, graph, activity, search | + **gantt, map, cohort, grid** (vues Enterprise) |
| Outils | — | **Studio**, Sign, Documents, Knowledge, Spreadsheet avancé, Approvals, Planning, Field Service, Helpdesk, MRP PLM/Quality, IoT… |
| Comptabilité | Facturation + comptabilité de base | Comptabilité complète (rapports, rapprochement avancé, localisations complètes) |
| Hébergement | on-premise / Odoo.sh possible | Odoo Online (SaaS), Odoo.sh, on-premise |
| Mises à jour de version | à la charge de l'intégrateur (scripts, OpenUpgrade OCA) | Service d'upgrade Odoo inclus |
| API externe JSON-2 | disponible | disponible (sur Odoo Online, réservée à certains plans) |

**À retenir** : un module Community **ne doit pas dépendre** d'un module Enterprise si on veut qu'il reste utilisable en Community. Quand on développe pour un client Enterprise, on peut hériter des vues Gantt/Map, etc.

> Remarque : la doc mentionne aussi des versions SaaS intermédiaires (`saas-19.1` … `19.4`) déployées sur Odoo Online. Certaines nouveautés (ex. le modèle `ir.access` qui fusionne ACL et record rules en saas-19.4) **ne sont pas dans 19.0 Community**. Dans ce document, on s'en tient à **19.0**.

---

## 9. Cycle de vie d'une requête utilisateur

Scénario : l'utilisateur clique sur le bouton **« Confirmer le prêt »** (`type="object" name="action_confirm"`) dans le formulaire d'un prêt.

```mermaid
sequenceDiagram
    participant B as Navigateur (OWL)
    participant H as odoo.http (WSGI)
    participant C as Controller /web/dataset/call_button
    participant M as library.loan.action_confirm
    participant O as ORM (cache + sécurité)
    participant P as PostgreSQL

    B->>B: Sauvegarde du formulaire si modifié (web_save)
    B->>H: POST /web/dataset/call_button/library.loan/action_confirm (JSON-RPC)
    H->>H: Session → base, uid ; ouverture curseur (transaction)
    H->>H: Construction Registry + Environment(cr, uid, context)
    H->>C: dispatch (type='jsonrpc', auth='user')
    C->>M: call_kw → model.browse(ids).action_confirm()
    Note over C,M: méthode publique (pas de _ ni @api.private)
    M->>O: self.write({'state': 'confirmed'})
    O->>O: check_access('write') : ACL + record rules
    O->>O: mise à jour du cache, marquage "to flush", recompute des champs dépendants
    M->>O: self.env['ir.sequence'].next_by_code(...)
    O->>P: flush : UPDATE library_loan SET state=... (SQL généré)
    P-->>O: OK
    M-->>C: return True (ou dict d'action)
    C-->>H: résultat
    H->>P: COMMIT
    H-->>B: réponse JSON
    B->>B: rechargement du record (web_read) et re-rendu de la vue
```

Étapes détaillées :

1. **Client** : le web client OWL sérialise l'appel. Pour le CRUD standard, il utilise `/web/dataset/call_kw/<model>/<method>` (ex. `web_search_read`, `web_read`, `web_save`) ; pour les boutons, `/web/dataset/call_button`.
2. **HTTP** : `odoo.http.Application` (WSGI) reçoit la requête, retrouve la **session** (cookie `session_id`), détermine la base (`dbfilter`), ouvre un **curseur**.
3. **Dispatch** : la route est trouvée ; le dispatcher `jsonrpc` décode le corps JSON.
4. **Environment** : `request.env` = `Environment(cr, uid, context)`, contexte contenant `lang`, `tz`, `allowed_company_ids`…
5. **Appel de méthode** : `call_kw` vérifie que la méthode est **publique** (ne commence pas par `_`, n'est pas `@api.private`), puis l'appelle sur le recordset.
6. **ORM** : contrôle d'accès, cache, recompute, puis **flush** SQL.
7. **Fin de requête** : `COMMIT` si succès ; `ROLLBACK` et réponse d'erreur (affichée en dialog) si exception.
8. **Client** : si la méthode retourne un **dict d'action**, le client l'exécute (ouvrir un wizard, recharger…) ; sinon il recharge l'enregistrement.

### Requête de lecture d'une liste

```
Clic menu "Livres"
 → action ir.actions.act_window chargée (/web/action/load)
 → vues récupérées (get_views : arch combinée après héritage)
 → web_search_read(domain, specification={...}, limit=80, order=...)
     → search() : SQL avec record rules ajoutées au WHERE
     → fetch des champs demandés uniquement
 → rendu de la List view
```

---

## 10. Ce qui a changé récemment (17 → 19)

Tableau à connaître pour **ne jamais présenter du code obsolète** :

| Ancien (≤ 16/17/18) | Odoo 19 | Depuis |
|---|---|---|
| `attrs="{'invisible': [...]}"`, `states="draft"` | `invisible="state != 'draft'"` (expressions Python) | 17.0 |
| `name_get()` | `_compute_display_name()` | 17.0 |
| `<tree>` / `view_mode="tree,form"` | `<list>` / `view_mode="list,form"` | 18.0 |
| `group_operator=` | `aggregator=` | 18.0 |
| `check_access_rights()` + `check_access_rule()` | `check_access(op)`, `has_access(op)`, `_filtered_access(op)` | 18.0 |
| `_name_search()` | `_search_display_name()` | 18.0 |
| `<div class="oe_chatter">…</div>` | `<chatter/>` | 18.0 |
| Kanban `t-name="kanban-box"` | `t-name="card"` | 18.0 |
| `read_group()` | `_read_group()` (back-end) / `formatted_read_group()` (API publique) | 18.2 |
| `_sql_constraints = [...]` | `models.Constraint(...)`, `models.Index(...)`, `models.UniqueIndex(...)` — **`_sql_constraints` est ignoré en 19** | 18.1 |
| `@http.route(type='json')` | `type='jsonrpc'` | 18.1 |
| `odoo.osv.expression` | `odoo.fields.Domain` / `odoo.Domain` | 18.1 (osv déprécié en 19) |
| `self._cr`, `self._context`, `self._uid` | `self.env.cr`, `self.env.context`, `self.env.uid` | déprécié 19.0 |
| `res.users.groups_id` | `res.users.group_ids` | 19.0 |
| `res.groups.users` | `res.groups.user_ids` | 19.0 |
| `res.groups.category_id` | `res.groups.privilege_id` (nouveau modèle `res.groups.privilege`) | 19.0 |
| Cron : `numbercall`, `doall` | supprimés ; progression via `ir.cron._commit_progress()` | 18.x |
| XML-RPC / JSON-RPC externes (`/xmlrpc/2`, `/jsonrpc`) | **API externe JSON-2** `/json/2/<model>/<method>` ; anciens endpoints dépréciés | 19.0 |
| Méthodes publiques toutes appelables en RPC | `@api.private` pour interdire l'appel RPC | 18.2 |
| `SavepointCase` | `TransactionCase` (chaque test dans un savepoint) | 15.0 |
| Démo chargée par défaut | `--with-demo` requis | 18.3 |

---

## 11. Questions d'entretien

**Q1. Décrivez l'architecture d'Odoo.**
Application 3 tiers : client web OWL (JavaScript) qui interprète des vues XML ; serveur Python composé d'une couche HTTP (Werkzeug, controllers), d'une couche métier (modèles des addons) et d'un ORM qui gère mapping, cache, sécurité et transactions ; PostgreSQL comme base unique. Tout est modulaire : chaque fonctionnalité est un addon qui ajoute ou étend des modèles, vues, données et droits.

**Q2. Qu'est-ce que le Registry ?**
Un objet par base de données qui contient la classe finale de chaque modèle, construite en combinant toutes les classes qui définissent ou héritent de ce `_name`, dans l'ordre des dépendances des modules installés. Il est reconstruit à chaque installation/mise à jour de module.

**Q3. Différence entre `-i` et `-u` ?**
`-i` installe (crée tables, charge data et demo). `-u` met à jour un module installé : redéploie le schéma (nouvelles colonnes), recharge les fichiers `data` (sauf records `noupdate`), supprime les records disparus du XML. Le code Python n'est rechargé qu'au redémarrage.

**Q4. À quoi sert `noupdate="1"` ?**
À ne créer les records qu'à l'installation ; les mises à jour ne les écrasent pas. Pour les données que l'utilisateur peut modifier : séquences, crons, paramètres, templates de mail.

**Q5. Pourquoi l'ordre des fichiers dans `data` est-il important ?**
Ils sont chargés séquentiellement et les références (`ref`, `%(xml_id)d`) doivent exister au moment du chargement : groupes avant CSV d'ACL, actions avant menus.

**Q6. Comment Odoo gère-t-il les transactions ?**
Une transaction par requête HTTP, en REPEATABLE READ ; commit en fin de requête, rollback si exception ; rejeu automatique en cas de conflit de sérialisation. Les crons ont leur propre transaction.

**Q7. Qu'est-ce qu'un module `auto_install` ?**
Un module qui s'installe automatiquement dès que toutes ses dépendances (ou la liste fournie) sont installées. Sert aux modules pont entre deux applications.

**Q8. Quelle différence entre Community et Enterprise côté développeur ?**
Le framework est identique ; Enterprise ajoute un dépôt de modules propriétaires (OEEL-1) placés en tête de `addons_path` : Studio, vues Gantt/Map/Cohort/Grid, comptabilité complète, etc. Un module destiné à Community ne doit pas dépendre d'Enterprise.

**Q9. Que se passe-t-il si on oublie d'importer un fichier dans `models/__init__.py` ?**
Le modèle n'est pas enregistré ; à l'installation, le chargement des vues/ACL qui le référencent échoue (`model not found` / `No matching record found for external id 'model_...'`).

**Q10. Quel est le cycle de vie d'un clic sur un bouton ?**
Le client sauvegarde le record, appelle `/web/dataset/call_button` en JSON-RPC ; le serveur ouvre la session et le curseur, construit l'environnement, vérifie que la méthode est publique, l'exécute (avec contrôles ACL/record rules à chaque opération ORM), flush, commit, renvoie le résultat ; le client exécute l'action retournée ou recharge le record.

**Q11. Quelle est la version minimale de PostgreSQL et Python pour Odoo 19 ?**
PostgreSQL 13, Python 3.10.

**Q12. Comment passer d'un client XML-RPC à Odoo 19 ?**
Les endpoints `/xmlrpc`, `/xmlrpc/2`, `/jsonrpc` sont dépréciés en 19.0 ; il faut utiliser l'API **JSON-2** : `POST /json/2/<model>/<method>` avec un header `Authorization: bearer <API_KEY>` (et `X-Odoo-Database` si plusieurs bases), corps JSON contenant `ids`, `context` et les arguments nommés.

```python
import requests

BASE = "https://odoo.example.com"
headers = {
    "Authorization": "bearer MA_CLE_API",
    "X-Odoo-Database": "prod",
}
r = requests.post(
    f"{BASE}/json/2/res.partner/search_read",
    headers=headers,
    json={"domain": [["is_company", "=", True]], "fields": ["name", "email"], "limit": 5},
)
r.raise_for_status()
print(r.json())
```

---

### Références officielles

- Architecture / tutoriel Server Framework 101 : https://www.odoo.com/documentation/19.0/developer/tutorials/server_framework_101.html
- Module manifests : https://www.odoo.com/documentation/19.0/developer/reference/backend/module.html
- Installation (Python 3.10+, PostgreSQL 13+) : https://www.odoo.com/documentation/19.0/administration/on_premise/source.html
- Déploiement (workers, proxy) : https://www.odoo.com/documentation/19.0/administration/on_premise/deploy.html
- CLI `odoo-bin` : https://www.odoo.com/documentation/19.0/developer/reference/cli.html
- Changelog ORM : https://www.odoo.com/documentation/19.0/developer/reference/backend/orm/changelog.html
- API externe JSON-2 : https://www.odoo.com/documentation/19.0/developer/reference/external_api.html
- Coding guidelines : https://www.odoo.com/documentation/19.0/contributing/development/coding_guidelines.html

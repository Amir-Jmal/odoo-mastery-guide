# 06 — Qualité, tests et performance (Odoo 19)

> **Objectif** : savoir écrire et lancer des tests Odoo, déboguer efficacement, mesurer et corriger les problèmes de performance (N+1, champs stockés, requêtes), et sécuriser les méthodes publiques.

## Table des matières

1. [Le framework de test Odoo](#1-le-framework-de-test-odoo)
2. [TransactionCase (et le sort de SavepointCase)](#2-transactioncase-et-savepointcase)
3. [Écrire des tests Python complets](#3-tests-python-complets)
4. [Tester l'UI côté serveur : `Form`](#4-tester-lui-côté-serveur--form)
5. [HttpCase et tours](#5-httpcase-et-tours)
6. [Lancer les tests](#6-lancer-les-tests)
7. [Logging](#7-logging)
8. [Debugging](#8-debugging)
9. [Gestion des exceptions](#9-gestion-des-exceptions)
10. [Optimisation des requêtes ORM](#10-optimisation-des-requêtes-orm)
11. [Prévention des accès N+1](#11-prévention-des-accès-n1)
12. [Sécurité des méthodes publiques](#12-sécurité-des-méthodes-publiques)
13. [Bonnes pratiques de développement](#13-bonnes-pratiques)
14. [Questions d'entretien](#14-questions-dentretien)

---

## 1. Le framework de test Odoo

Basé sur `unittest`. Les tests sont dans `<module>/tests/`, importés dans `tests/__init__.py` (le dossier `tests` n'est **pas** importé dans le `__init__.py` du module : Odoo le découvre lui-même).

```
library_mgmt/tests/
├── __init__.py              # from . import test_library_loan, test_security
├── common.py                # données partagées
├── test_library_loan.py
└── test_security.py
```

| Classe | Transaction | Usage |
|---|---|---|
| `TransactionCase` | Une transaction pour la classe (rollback à la fin) ; **chaque test dans un savepoint** (rollback après chaque test) | Tests unitaires de modèles (95 % des cas) |
| `HttpCase` | Comme TransactionCase + serveur HTTP + navigateur headless (Chrome) | Controllers, tours JS |
| `SingleTransactionCase` | Une seule transaction pour tous les tests de la classe, sans rollback entre tests | Rare (tests dépendants entre eux) |

---

## 2. TransactionCase et SavepointCase

- **`SavepointCase` n'existe plus** : depuis Odoo 15, son comportement (données créées une fois dans `setUpClass`, savepoint par test) a été intégré à `TransactionCase`, et l'alias a été retiré ensuite. **En Odoo 19, utiliser uniquement `TransactionCase`.**
- Les données créées dans `setUpClass` sont partagées par tous les tests de la classe (créées une fois → rapide) ; chaque test est rollbacké jusqu'au savepoint.

```
setUpClass  ──► création des données communes (1 fois)
   test_a   ──► SAVEPOINT … ROLLBACK TO SAVEPOINT
   test_b   ──► SAVEPOINT … ROLLBACK TO SAVEPOINT
tearDownClass ─► ROLLBACK de toute la transaction
```

---

## 3. Tests Python complets

```python
# library_mgmt/tests/common.py
from odoo.tests import TransactionCase


class LibraryCommon(TransactionCase):

    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        # Désactiver le tracking pour accélérer et éviter le bruit du chatter
        cls.env = cls.env(context=dict(cls.env.context, tracking_disable=True))

        cls.member = cls.env['res.partner'].create({
            'name': 'Test Member',
            'email': 'member@example.com',
            'is_library_member': True,
            'library_card_number': 'CARD-TEST-1',
        })
        cls.book = cls.env['library.book'].create({
            'name': 'Dune',
            'isbn': '9780441013593',
            'copies': 1,
        })
        cls.librarian = cls.env['res.users'].create({
            'name': 'Librarian',
            'login': 'librarian_test',
            'email': 'librarian@example.com',
            # Odoo 19 : group_ids (et plus groups_id)
            'group_ids': [(6, 0, [cls.env.ref('library_mgmt.group_library_user').id])],
        })
```

```python
# library_mgmt/tests/test_library_loan.py
from datetime import timedelta

from odoo import fields
from odoo.exceptions import UserError, ValidationError
from odoo.tests import tagged

from .common import LibraryCommon


@tagged('post_install', '-at_install', 'library')
class TestLibraryLoan(LibraryCommon):

    def _create_loan(self, **kw):
        vals = {'book_id': self.book.id, 'member_id': self.member.id}
        vals.update(kw)
        return self.env['library.loan'].create(vals)

    def test_reference_sequence(self):
        loan = self._create_loan()
        self.assertTrue(loan.reference.startswith('LOAN/'), "La séquence doit être appliquée")

    def test_due_date_computed(self):
        start = fields.Date.from_string('2026-01-01')
        loan = self._create_loan(date_start=start)
        self.assertEqual(loan.date_due, start + timedelta(days=14))

    def test_confirm_marks_book_borrowed(self):
        loan = self._create_loan()
        loan.action_confirm()
        self.assertEqual(loan.state, 'ongoing')
        self.assertEqual(self.book.state, 'borrowed')

    def test_cannot_confirm_twice(self):
        loan = self._create_loan()
        loan.action_confirm()
        with self.assertRaises(UserError):
            loan.action_confirm()

    def test_no_more_loans_than_copies(self):
        self._create_loan().action_confirm()
        other_member = self.member.copy({'library_card_number': 'CARD-TEST-2'})
        loan2 = self._create_loan(member_id=other_member.id)
        with self.assertRaises(ValidationError):
            loan2.action_confirm()

    def test_penalty_when_late(self):
        loan = self._create_loan(date_start=fields.Date.from_string('2026-01-01'))
        loan.action_confirm()
        loan.write({'state': 'returned',
                    'date_returned': loan.date_due + timedelta(days=4)})
        self.assertAlmostEqual(loan.penalty_amount, 2.0)

    def test_cannot_delete_ongoing_loan(self):
        loan = self._create_loan()
        loan.action_confirm()
        with self.assertRaises(UserError):
            loan.unlink()

    def test_is_late_search(self):
        loan = self._create_loan(date_start=fields.Date.today() - timedelta(days=30))
        loan.action_confirm()
        late = self.env['library.loan'].search([('is_late', '=', True)])
        self.assertIn(loan, late)
```

```python
# library_mgmt/tests/test_security.py
from odoo.exceptions import AccessError
from odoo.tests import tagged

from .common import LibraryCommon


@tagged('post_install', '-at_install', 'library')
class TestLibrarySecurity(LibraryCommon):

    def test_user_cannot_create_book(self):
        with self.assertRaises(AccessError):
            self.env['library.book'].with_user(self.librarian).create({'name': 'Forbidden'})

    def test_user_can_read_book(self):
        book = self.book.with_user(self.librarian)
        self.assertEqual(book.name, 'Dune')       # pas d'exception

    def test_record_rule_own_loans(self):
        loan = self.env['library.loan'].create({
            'book_id': self.book.id, 'member_id': self.member.id,
            'user_id': self.env.ref('base.user_admin').id,
        })
        visible = self.env['library.loan'].with_user(self.librarian).search([])
        self.assertNotIn(loan, visible)
```

### Assertions utiles

| Méthode | Usage |
|---|---|
| `assertEqual`, `assertTrue`, `assertIn`, `assertAlmostEqual` | unittest |
| `assertRaises(Exc)` | Context manager ; **chaque `assertRaises` crée un savepoint** dans Odoo pour pouvoir continuer le test |
| `assertRecordValues(records, [{'f': v}, …])` | Compare plusieurs champs de plusieurs records (spécifique Odoo) |
| `assertQueryCount(n)` / `assertQueryCount(admin=n)` | Vérifie le nombre de requêtes SQL (anti-régression perf) |

```python
def test_loans_values(self):
    loans = self._create_loan() | self._create_loan(member_id=self.member.copy({'library_card_number': 'C3'}).id)
    self.assertRecordValues(loans, [
        {'state': 'draft', 'book_id': self.book.id},
        {'state': 'draft', 'book_id': self.book.id},
    ])
```

### Tags

- `at_install` (défaut) : exécuté juste après l'installation du module, **avant** les modules suivants.
- `post_install` : exécuté après l'installation de **tous** les modules (recommandé dès qu'on a des dépendances ou des vues héritées).
- `@tagged('post_install', '-at_install')` : forme standard. On peut ajouter des tags personnalisés (`'library'`).

---

## 4. Tester l'UI côté serveur : `Form`

`Form` simule un formulaire : il applique **defaults, onchange, compute, invisible/readonly/required** comme le ferait le client web.

```python
from odoo.tests import Form

def test_form_due_date(self):
    with Form(self.env['library.loan']) as loan_form:
        loan_form.book_id = self.book
        loan_form.member_id = self.member
        loan_form.date_start = fields.Date.from_string('2026-03-01')
        # Le compute (readonly=False) est appliqué comme dans l'UI
        self.assertEqual(loan_form.date_due, fields.Date.from_string('2026-03-15'))
    loan = loan_form.record          # le bloc with a sauvegardé le formulaire à la sortie
    self.assertEqual(loan.state, 'draft')

def test_wizard_return(self):
    loan = self._create_loan()
    loan.action_confirm()
    ctx = {'active_model': 'library.loan', 'active_ids': loan.ids}
    wizard_form = Form(self.env['library.loan.return.wizard'].with_context(ctx))
    wizard_form.condition = 'damaged'
    wizard = wizard_form.save()
    wizard.action_apply()
    self.assertEqual(loan.state, 'returned')
```

Le `with Form(...) as f:` sauvegarde automatiquement à la sortie du bloc ; `f.record` donne l'enregistrement. Les One2many s'éditent avec `with f.loan_ids.new() as line: ...`.

---

## 5. HttpCase et tours

```python
from odoo.tests import HttpCase, tagged

@tagged('post_install', '-at_install')
class TestLibraryHttp(HttpCase):

    def test_public_catalog(self):
        response = self.url_open('/library/books')
        self.assertEqual(response.status_code, 200)

    def test_json_route(self):
        self.authenticate('admin', 'admin')
        result = self.make_jsonrpc_request('/library/book/availability',
                                           {'book_id': self.env['library.book'].search([], limit=1).id})
        self.assertIn('available', result)

    def test_tour(self):
        # Tour JS défini dans static/tests/tours/*.js
        self.start_tour('/odoo', 'library_loan_tour', login='admin')
```

> Vérifiez les helpers disponibles dans `odoo/tests/common.py` de votre version (`url_open`, `make_jsonrpc_request`, `authenticate`, `start_tour`). Les tours nécessitent Chrome/Chromium installé.

---

## 6. Lancer les tests

```bash
# Installer le module et lancer ses tests
./odoo-bin -c odoo.conf -d test_library -i library_mgmt --test-enable --stop-after-init

# Uniquement certains tests (sans réinstaller : -u)
./odoo-bin -c odoo.conf -d test_library -u library_mgmt --test-tags /library_mgmt --stop-after-init

# Une classe ou une méthode précise
./odoo-bin ... --test-tags /library_mgmt:TestLibraryLoan
./odoo-bin ... --test-tags /library_mgmt:TestLibraryLoan.test_penalty_when_late

# Par tag personnalisé, en excluant les tests lents
./odoo-bin ... --test-tags 'library,-slow'
```

Syntaxe d'un filtre : `[-][tag][/module][:class][.method]`. `--test-tags` implique `--test-enable`.

**Base dédiée** aux tests (jamais la production) ; en CI, base créée puis détruite à chaque exécution.

---

## 7. Logging

```python
import logging

_logger = logging.getLogger(__name__)      # nom = odoo.addons.library_mgmt.models.library_loan

_logger.debug("Computing penalty for %s", loan.reference)     # %s + arguments : formatage paresseux
_logger.info("%d reminders sent", count)
_logger.warning("Loan %s has no due date", loan.reference)
_logger.error("SMTP failure for %s", loan.reference)
_logger.exception("Unexpected error")      # dans un except : ajoute la traceback
```

- Ne pas formater avec f-string dans les logs (`_logger.info(f"...")`) : le formatage est fait même si le niveau est filtré.
- Niveaux par composant :

```bash
./odoo-bin ... --log-level=info --log-handler=odoo.addons.library_mgmt:DEBUG
./odoo-bin ... --log-handler=odoo.sql_db:DEBUG       # affiche toutes les requêtes SQL
./odoo-bin ... --logfile=/var/log/odoo/odoo.log
```

- `--log-db=<db>` permet de stocker les logs dans `ir.logging` (consultables dans l'UI). Les crons et server actions loggent aussi via `log(...)`.

---

## 8. Debugging

| Outil | Usage |
|---|---|
| **Mode développeur** (`?debug=1`, `?debug=assets`) | Voir champs techniques, vues, métadonnées (`model`, `id`, external ID), éditer les vues, voir l'action |
| `--dev=all` | Rechargement auto du code Python (`reload`), relecture des XML depuis les fichiers (`xml`), assets non minifiés, `pdb` en cas d'exception (`--dev=pdb`) |
| `breakpoint()` / `import pdb; pdb.set_trace()` | Point d'arrêt (serveur lancé en `workers=0` dans un terminal) |
| `odoo-bin shell` | Console Python avec `env` : tester une méthode, explorer les données |
| Debugger IDE (VS Code / PyCharm) | Lancer `odoo-bin` en configuration de debug |
| `--log-handler=odoo.sql_db:DEBUG` | Voir le SQL généré |
| Profiler intégré | Mode debug → *Profiling* : enregistre requêtes SQL et temps Python par requête |
| `pg_stat_statements`, `EXPLAIN ANALYZE` | Côté PostgreSQL |

```bash
./odoo-bin shell -c odoo.conf -d ma_base
>>> loans = env['library.loan'].search([('state', '=', 'ongoing')])
>>> loans.mapped('reference')
>>> loans[0].action_return()
>>> env.cr.commit()        # dans le shell, rien n'est commité sans commit explicite
```

Méthode de diagnostic d'un bug :

1. Reproduire avec l'utilisateur concerné (droits !).
2. Lire la traceback complète dans les logs serveur (pas seulement le message UI).
3. Identifier le module responsable (mode debug → vue/action ; traceback → fichier).
4. Isoler dans `odoo-bin shell` ou un test unitaire.
5. Corriger + écrire le test de non-régression.

---

## 9. Gestion des exceptions

### Principes

| Situation | Exception |
|---|---|
| Règle métier non respectée, message pour l'utilisateur | `UserError` |
| Contrainte de données (`@api.constrains`) | `ValidationError` |
| Droits | `AccessError` |
| Record supprimé | `MissingError` |
| Configuration manquante, avec redirection | `RedirectWarning` |

```python
from odoo.exceptions import RedirectWarning, UserError

def action_send_reminder(self):
    if not self.env.company.email:
        action = self.env.ref('base.action_res_company_form')
        raise RedirectWarning(
            self.env._("Configure your company e-mail first."),
            action.id,
            self.env._("Go to company settings"),
        )
```

### À éviter

```python
# ❌ Avale toutes les erreurs, y compris les erreurs de concurrence que l'ORM doit rejouer,
#    et laisse le curseur dans un état "transaction aborted"
try:
    loan.action_confirm()
except Exception:
    pass

# ✅ Attraper précisément, dans un savepoint si on continue à utiliser le curseur
for loan in loans:
    try:
        with self.env.cr.savepoint():
            loan.action_confirm()
    except UserError as e:
        _logger.info("Loan %s skipped: %s", loan.reference, e)
```

- Messages d'erreur **traduisibles** : `self.env._("...")` (ou `_()`), avec paramètres nommés ou positionnels, jamais de concaténation (la traduction serait impossible).
- Ne pas lever `Exception` générique : l'utilisateur verrait une « Erreur serveur » avec traceback.

---

## 10. Optimisation des requêtes ORM

### 10.1 Mesurer d'abord

```python
def test_loan_count_queries(self):
    partners = self.env['res.partner'].search([], limit=50)
    partners.invalidate_recordset()
    with self.assertQueryCount(admin=3):     # seuil à calibrer
        partners.mapped('loan_count')
```

### 10.2 Règles

| Problème | Solution |
|---|---|
| `search` répétés dans une boucle | Une seule `search` avec `in`, puis regroupement en Python (`grouped`) |
| Comptage par boucle | `_read_group` ou `search_count` |
| `create` / `write` dans une boucle | `create(vals_list)`, `write` sur le recordset |
| Lecture de beaucoup de champs inutiles | `search_fetch(domain, ['f1', 'f2'])` |
| Champ filtré/trié souvent | `index=True` (ou `'btree_not_null'`, `'trigram'` pour `ilike`) |
| Champ calculé stocké avec dépendances larges (`partner_id.country_id`…) | Réévaluer : non stocké + `search=`, ou related stocké indexé |
| Gros import | `tracking_disable`, lots, `_commit_progress` en cron |
| `sudo().search([])` sur tout un modèle | Domaine + `limit` |
| `ilike '%x%'` sur grosse table | Index `trigram` (`index='trigram'`) |
| `order` sur champ non indexé | Index ou tri plus simple |
| `flush` forcé dans une boucle | Laisser l'ORM regrouper les écritures et recalculs au flush ; ne flusher explicitement qu'avant du SQL brut |

### 10.3 `_read_group` en pratique

```python
# ❌ N requêtes
for book in books:
    book.loan_count = self.env['library.loan'].search_count([('book_id', '=', book.id)])

# ✅ 1 requête
counts = dict(self.env['library.loan']._read_group(
    [('book_id', 'in', books.ids)], ['book_id'], ['__count']))
for book in books:
    book.loan_count = counts.get(book, 0)
```

(`_read_group` renvoie `[(book_record, count), ...]` ; les clés du dict sont des records, d'où `counts.get(book, 0)`.)

---

## 11. Prévention des accès N+1

Le N+1 = 1 requête pour la liste + N requêtes (une par élément) pour les données liées.

### Causes typiques dans Odoo

1. **Recordsets de taille 1** créés dans une boucle (`browse(id)` dans un `for`) → le prefetch ne marche pas.
2. `search` / `search_count` à l'intérieur d'une boucle ou d'un compute.
3. Accès à un champ **non prefetchable** (calculé non stocké, coûteux) dans une boucle.
4. `with_context()` / `with_user()` / `sudo()` **dans la boucle** : chaque appel crée un nouvel environnement → nouveau cache, prefetch cassé.
5. Calcul de champ qui lit des relations sur chaque record individuellement au lieu de groupes.

```python
# ❌ Prefetch cassé par sudo() dans la boucle
for loan in loans:
    name = loan.sudo().member_id.name

# ✅
for loan in loans.sudo():
    name = loan.member_id.name
```

```python
# ❌ N+1 sur ids venant d'ailleurs
for loan_id in ids:
    loan = self.env['library.loan'].browse(loan_id)
    total += loan.penalty_amount

# ✅
total = sum(self.env['library.loan'].browse(ids).mapped('penalty_amount'))
```

### Détection

- `--log-handler=odoo.sql_db:DEBUG` : repérer des requêtes identiques répétées.
- Profiler du mode debug.
- `assertQueryCount` dans les tests pour figer le nombre de requêtes.

---

## 12. Sécurité des méthodes publiques

Checklist pour toute méthode sans `_` :

1. **Peut-elle être appelée par n'importe quel utilisateur ayant accès au modèle ?** Oui → est-ce acceptable ?
2. **Vérifie-t-elle l'état** des records (`state`) avant d'agir ?
3. **Vérifie-t-elle les droits** si elle fait plus que ce que les ACL contrôlent (`has_group`, `check_access`) ?
4. **Valide-t-elle ses arguments** (types, ids existants via `exists()`, champs autorisés dans `vals`) ?
5. **Utilise-t-elle `sudo()`** ? Si oui, sur un périmètre minimal, après contrôle.
6. Si elle est utilitaire : la renommer en `_methode` ou la décorer `@api.private`.

```python
# ❌ Toute personne ayant accès aux prêts peut s'attribuer n'importe quel champ en sudo
def update_loan(self, vals):
    self.sudo().write(vals)

# ✅
ALLOWED_FIELDS = {'note'}

def update_loan_note(self, note):
    self.check_access('write')
    if any(loan.state == 'returned' for loan in self):
        raise UserError(self.env._("Returned loans are locked."))
    self.write({'note': note})
```

---

## 13. Bonnes pratiques

### Code

- Respecter les **coding guidelines** Odoo : nommage (`library.loan` → classe `LibraryLoan`, méthodes `_compute_x`, `_onchange_x`, `_check_x`, `action_x`, `_inverse_x`, `_search_x`), ordre des éléments dans la classe (attributs privés, champs, contraintes, compute/onchange, CRUD, actions, méthodes métier).
- Champs relationnels suffixés `_id` / `_ids`.
- Pas de logique métier dans les onchange ni dans les vues.
- Méthodes courtes avec points d'extension (`_prepare_*`).
- Toujours `super()`.
- Pas de `cr.commit()` hors crons (et en 19, préférer `_commit_progress`).
- Traductions : `self.env._("Text %s", value)`.
- Linting : `pylint-odoo` (OCA), `ruff`/`flake8`, `pre-commit`.

### Module

- Manifest complet (`license`, `version` `19.0.x.y.z`), dépendances exactes.
- ACL pour tous les modèles ; record rules testées.
- Données modifiables par le client en `noupdate`.
- Tests unitaires pour chaque règle métier + droits.
- Scripts de migration lors des changements de schéma.

### Performance

- Mesurer avant d'optimiser (profiler, requêtes).
- Opérations ensemblistes, `_read_group`, index sur les champs filtrés.
- Champs stockés uniquement si nécessaires.

---

## 14. Questions d'entretien

1. **Quelle classe de test utiliser en Odoo 19 ?** `TransactionCase` (SavepointCase n'existe plus) ; `HttpCase` pour les routes et tours.
2. **Différence `at_install` / `post_install` ?** at_install s'exécute juste après l'installation du module (avant les suivants) ; post_install après l'installation de tous les modules (état final du registry).
3. **Comment tester les droits d'un utilisateur ?** Créer un utilisateur de test avec les groupes voulus (`group_ids` en 19), puis `with_user(user)` et `assertRaises(AccessError)`.
4. **À quoi sert `Form` dans les tests ?** Simuler le formulaire : defaults, onchange, champs calculés et modificateurs de vue, comme dans l'UI.
5. **Comment lancer un seul test ?** `--test-tags /module:Classe.methode`.
6. **Comment voir les requêtes SQL générées ?** `--log-handler=odoo.sql_db:DEBUG` ou le profiler du mode debug.
7. **Qu'est-ce qu'un problème N+1 et comment l'éviter dans Odoo ?** Une requête par élément d'une boucle ; l'éviter en travaillant sur des recordsets (prefetch), en sortant `search`/`with_context`/`sudo` des boucles, et en agrégeant avec `_read_group`.
8. **Pourquoi `try/except Exception: pass` est dangereux ?** Il masque les erreurs, peut laisser la transaction PostgreSQL dans un état abandonné, et empêche le rejeu des conflits de concurrence ; attraper des exceptions précises dans un `savepoint`.
9. **Comment empêcher une régression de performance ?** `assertQueryCount` dans les tests.
10. **Comment déboguer un problème qui n'arrive qu'en production ?** Logs serveur (niveau ajusté par `--log-handler`), reproduction sur une copie de la base (anonymisée), `odoo-bin shell`, profiler, utilisateur et société identiques.

---

### Références officielles

- Testing Odoo : https://www.odoo.com/documentation/19.0/developer/reference/backend/testing.html
- Performance : https://www.odoo.com/documentation/19.0/developer/reference/backend/performance.html
- CLI (test-tags, log-handler, dev) : https://www.odoo.com/documentation/19.0/developer/reference/cli.html
- Coding guidelines : https://www.odoo.com/documentation/19.0/contributing/development/coding_guidelines.html
- Tutoriel « Safeguard your code with unit tests » : https://www.odoo.com/documentation/19.0/developer/tutorials/unit_tests.html

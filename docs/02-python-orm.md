# 02 — Python et l'ORM Odoo 19

> **Objectif** : maîtriser l'ORM comme un développeur qui code tous les jours avec : savoir ce que fait chaque méthode, ce qu'elle coûte en SQL, et quelles erreurs éviter.

Chaque notion suit le format : **1. Définition — 2. Fonctionnement interne — 3. Exemple — 4. Cas réel — 5. Erreurs fréquentes — 6. Questions d'entretien**.

Le fil rouge est un module `library_mgmt` (gestion de bibliothèque : livres, prêts, membres).

## Table des matières

1. [Les trois types de modèles](#1-modelsmodel-transientmodel-abstractmodel)
2. [Attributs de classe : `_name`, `_inherit`, `_description`, `_rec_name`…](#2-attributs-de-modèle)
3. [`_inherit` vs `_inherits`](#3-_inherit-vs-_inherits)
4. [Types de champs et attributs](#4-types-de-champs-et-attributs)
5. [Many2one, One2many, Many2many](#5-champs-relationnels)
6. [Recordsets et Environment](#6-recordsets-et-environment)
7. [`self.env`, `env.user`, `env.company`, `env.context`](#7-selfenv-envuser-envcompany-envcontext)
8. [CRUD : create, write, unlink, search, browse, read](#8-crud)
9. [filtered, mapped, sorted](#9-filtered-mapped-sorted)
10. [Décorateurs : depends, onchange, constrains (+ ondelete, model_create_multi, private)](#10-décorateurs-api)
11. [Champs calculés, stockés, related](#11-champs-calculés-stockés-et-related)
12. [Valeurs par défaut](#12-valeurs-par-défaut)
13. [Contraintes SQL et Python](#13-contraintes-sql-et-python)
14. [Domaines (et la classe `Domain`)](#14-domaines)
15. [Cache ORM, prefetching et performance](#15-cache-orm-prefetching-et-performance)
16. [Transactions et gestion des erreurs](#16-transactions-et-gestion-des-erreurs)
17. [Modèle complet de référence](#17-modèle-complet-de-référence)

---

## 1. `models.Model`, `TransientModel`, `AbstractModel`

### 1.1 Définition

| Classe | Table en base ? | Durée de vie des données | Usage |
|---|---|---|---|
| `models.Model` | Oui | Permanente | Objets métier (livres, commandes, factures) |
| `models.TransientModel` | Oui | **Temporaire** (nettoyée automatiquement) | **Wizards** (assistants), écrans de saisie ponctuels |
| `models.AbstractModel` | **Non** | — | **Mixins** réutilisables (`mail.thread`, `portal.mixin`), modèles de rapport (`report.<module>.<template>`) |

### 1.2 Fonctionnement interne

- `BaseModel` est la classe mère commune ; `_auto` (création de la table) vaut `True` pour `Model` et `TransientModel`, `False` pour `AbstractModel`.
- `TransientModel` : le cron système `base.autovacuum_job` supprime périodiquement les enregistrements anciens (`_transient_max_hours`, `_transient_max_count`). Les droits d'accès sont **simplifiés** : chaque utilisateur ne voit que ses propres enregistrements transitoires, mais **depuis Odoo 14 il faut quand même déclarer une ACL** dans `ir.model.access.csv`.
- `AbstractModel` : ses champs et méthodes sont **copiés** dans les modèles qui en héritent via `_inherit`.

### 1.3 Exemple

```python
from odoo import api, fields, models


class LibraryBook(models.Model):              # Table library_book
    _name = 'library.book'
    _description = 'Library Book'

    name = fields.Char(required=True)


class LibraryAvailabilityMixin(models.AbstractModel):   # Pas de table
    _name = 'library.availability.mixin'
    _description = 'Availability Mixin'

    available = fields.Boolean(default=True)

    def action_toggle_available(self):
        for record in self:
            record.available = not record.available


class LibraryRoom(models.Model):
    _name = 'library.room'
    _description = 'Reading Room'
    _inherit = ['library.availability.mixin']  # Récupère 'available' + la méthode

    name = fields.Char(required=True)


class LoanReturnWizard(models.TransientModel): # Table, mais purgée
    _name = 'library.loan.return.wizard'
    _description = 'Return Loans Wizard'

    return_date = fields.Date(default=fields.Date.context_today)
```

### 1.4 Cas réel

- `mail.thread` (AbstractModel) donne à n'importe quel modèle le chatter, le suivi des modifications et l'envoi de messages.
- Un wizard « Annuler les prêts sélectionnés avec un motif » est un `TransientModel`.

### 1.5 Erreurs fréquentes

- Stocker des données métier dans un `TransientModel` → elles disparaissent.
- Oublier l'ACL d'un wizard → `AccessError` à l'ouverture.
- Mettre un `Many2one` depuis un `Model` vers un `TransientModel` → interdit (l'inverse est autorisé).

### 1.6 Questions d'entretien

- **Q : Un TransientModel a-t-il une table ?** Oui, mais ses enregistrements sont supprimés automatiquement par l'autovacuum.
- **Q : À quoi sert un AbstractModel ?** À factoriser champs et méthodes dans un mixin sans créer de table, ou à définir des modèles sans stockage (ex. `report.module.template` avec `_get_report_values`).
- **Q : Peut-on faire un Many2one d'un Model vers un TransientModel ?** Non : un enregistrement permanent ne peut pas pointer vers une donnée temporaire.

---

## 2. Attributs de modèle

### 2.1 Définition

| Attribut | Rôle |
|---|---|
| `_name` | Identifiant technique du modèle (`library.book`). Obligatoire pour un nouveau modèle |
| `_description` | Libellé lisible. Fortement recommandé (warning sinon) |
| `_inherit` | Héritage (extension ou prototype), chaîne ou liste |
| `_inherits` | Délégation : `{'modele.parent': 'champ_m2o'}` |
| `_rec_name` | Champ utilisé pour `display_name` (défaut : `name`, sinon `id`) |
| `_rec_names_search` | Liste des champs utilisés pour la recherche par nom (`['name', 'isbn']`) |
| `_order` | Tri par défaut (`'date_due desc, id'`) |
| `_table` | Nom de table personnalisé (rare) |
| `_check_company_auto` | Active la vérification de cohérence multi-société des Many2one `check_company=True` |
| `_parent_name` / `_parent_store` | Hiérarchies (champ `parent_path` indexé pour `child_of` performant) |
| `_log_access` | `False` = pas de `create_uid/create_date/write_uid/write_date` |
| `_auto` | `False` = pas de création de table (vue SQL gérée à la main via `init()`) |

### 2.2 Fonctionnement interne

`display_name` est calculé par `_compute_display_name()`, qui utilise `_rec_name`. Depuis **Odoo 17**, `name_get()` a disparu : on surcharge `_compute_display_name`. Depuis **Odoo 18**, la recherche par nom passe par `_search_display_name` (et `_rec_names_search`), plus par `_name_search`.

### 2.3 Exemple

```python
class LibraryLoan(models.Model):
    _name = 'library.loan'
    _description = 'Book Loan'
    _order = 'date_start desc, id desc'
    _rec_name = 'reference'
    _rec_names_search = ['reference', 'member_id.name', 'book_id.name']

    reference = fields.Char(readonly=True, copy=False, default='New')
    book_id = fields.Many2one('library.book', required=True)
    member_id = fields.Many2one('res.partner', required=True)
    date_start = fields.Date(default=fields.Date.context_today)

    @api.depends('reference', 'book_id.name')
    def _compute_display_name(self):
        for loan in self:
            loan.display_name = f"{loan.reference} – {loan.book_id.name or ''}"
```

### 2.4 Cas réel

Dans un Many2one vers `library.loan`, l'utilisateur tape « Dupont » : grâce à `_rec_names_search`, les prêts du membre Dupont sont proposés.

### 2.5 Erreurs fréquentes

- Surcharger `name_get()` (code ≤ 16) : **ignoré** en 17+.
- `_rec_name` sur un champ inexistant → `display_name` vide.
- Oublier `_description` → warning au chargement.

### 2.6 Questions d'entretien

- **Q : Comment personnaliser l'affichage d'un record dans un Many2one en Odoo 19 ?** Surcharger `_compute_display_name` avec `@api.depends`, ou définir `_rec_name`.
- **Q : Comment chercher un record par plusieurs champs dans un Many2one ?** `_rec_names_search = ['name', 'code']`.

---

## 3. `_inherit` vs `_inherits`

### 3.1 Définition — les 3 formes d'héritage

| Forme | Syntaxe | Nouvelle table ? | Effet |
|---|---|---|---|
| **Extension** (classique) | `_inherit = 'res.partner'` **sans** `_name` (ou `_name` identique) | Non | On **modifie** le modèle existant : ajout de champs, surcharge de méthodes. Tous les utilisateurs du modèle voient les changements |
| **Prototype** | `_name = 'nouveau'` + `_inherit = 'existant'` | **Oui** | On **copie** les champs/méthodes dans un nouveau modèle indépendant |
| **Délégation** | `_inherits = {'res.partner': 'partner_id'}` | Oui (seulement les nouveaux champs) | Le nouveau modèle **contient** un record parent ; les champs du parent sont accessibles de façon transparente |

```
EXTENSION                       PROTOTYPE                        DÉLÉGATION (_inherits)
res.partner (table)             mail.thread (abstract)           library.member
  + champs ajoutés                 │ copie                         ├─ partner_id ──► res.partner
  + méthodes surchargées           ▼                               │  (name, email… lus/écrits
                                library.book (table propre)        │   dans res_partner)
                                                                   └─ card_number (dans library_member)
```

### 3.2 Fonctionnement interne

- **Extension** : la classe est ajoutée dans la chaîne MRO du modèle ; `super()` appelle la version du module précédent.
- **Délégation** : Odoo crée des champs *related* implicites pour tous les champs du parent ; à la création d'un enfant, un parent est créé automatiquement si `partner_id` n'est pas fourni. Le Many2one doit être `required=True, ondelete='cascade'`. Les **méthodes** du parent **ne sont pas** héritées (seulement les champs).

### 3.3 Exemple

```python
# 1. Extension : ajouter un champ à res.partner
class ResPartner(models.Model):
    _inherit = 'res.partner'

    is_library_member = fields.Boolean()
    loan_ids = fields.One2many('library.loan', 'member_id')


# 2. Prototype : nouveau modèle avec les fonctionnalités de mail.thread
class LibraryBook(models.Model):
    _name = 'library.book'
    _description = 'Library Book'
    _inherit = ['mail.thread', 'mail.activity.mixin']


# 3. Délégation : un membre "est" un partenaire
class LibraryMember(models.Model):
    _name = 'library.member'
    _description = 'Library Member'
    _inherits = {'res.partner': 'partner_id'}

    partner_id = fields.Many2one('res.partner', required=True, ondelete='cascade')
    card_number = fields.Char()
```

```python
member = env['library.member'].create({'name': 'Sara', 'card_number': 'C-001'})
member.name            # 'Sara' — lu depuis res_partner
member.partner_id.name # idem
```

### 3.4 Cas réel

- `res.users` utilise `_inherits = {'res.partner': 'partner_id'}` : un utilisateur **a** un partenaire.
- `product.product` (variante) délègue à `product.template`.

### 3.5 Erreurs fréquentes

- Mettre `_name = 'res.partner'` **et** `_inherit = 'res.partner'` : fonctionne (extension) mais inutile.
- Mettre un `_name` différent en croyant étendre → on crée un nouveau modèle, l'original n'est pas modifié.
- Oublier `'mail'` dans `depends` quand on hérite de `mail.thread`.

### 3.6 Questions d'entretien

- **Q : Différence entre `_inherit` et `_inherits` ?** `_inherit` = héritage de classe (extension in-place ou copie dans un nouveau modèle) ; `_inherits` = composition : le modèle enfant possède un Many2one obligatoire vers le parent et expose ses champs, les données du parent restant dans la table du parent.
- **Q : Peut-on hériter de plusieurs modèles ?** Oui, `_inherit` accepte une liste (mixins).
- **Q : Pourquoi `res.users` utilise-t-il `_inherits` ?** Pour qu'un utilisateur soit aussi un contact (nom, email, adresse) sans dupliquer les données.

---

## 4. Types de champs et attributs

### 4.1 Définition — types

| Type | Python | Remarques |
|---|---|---|
| `Char` | `str` | `size`, `trim`, `translate` |
| `Text` | `str` | Multiligne |
| `Html` | `str` | `sanitize=True` par défaut (nettoyage XSS) |
| `Integer` | `int` | |
| `Float` | `float` | `digits=(16, 2)` ou `digits='Product Price'` (précision décimale nommée) |
| `Monetary` | `float` | Nécessite un champ `currency_id` (ou `currency_field=`) |
| `Boolean` | `bool` | |
| `Date` / `Datetime` | `date` / `datetime` | Datetime stocké en **UTC** ; affiché dans le fuseau de l'utilisateur |
| `Selection` | `str` | `selection=[('draft', 'Draft'), …]` ou nom de méthode ; `selection_add` pour étendre |
| `Binary` / `Image` | bytes/base64 | `attachment=True` par défaut (stocké dans `ir.attachment`) ; `Image` redimensionne (`max_width`) |
| `Many2one`, `One2many`, `Many2many` | recordset | voir §5 |
| `Reference` | `'model,id'` | Lien vers n'importe quel modèle |
| `Json` | dict/list | Stocké en jsonb |
| `Properties` / `PropertiesDefinition` | dict | Champs dynamiques définis par l'utilisateur |

### 4.2 Attributs communs

| Attribut | Effet |
|---|---|
| `string` | Libellé (défaut : nom du champ capitalisé) |
| `required` | NOT NULL en base + obligatoire dans l'UI |
| `readonly` | Lecture seule dans l'UI (le code peut écrire) |
| `default` | Valeur par défaut (valeur ou callable) |
| `help` | Infobulle |
| `index` | `True`/`'btree'`, `'btree_not_null'`, `'trigram'` (recherche `ilike`) |
| `copy` | Copié par `copy()` ? (défaut True sauf o2m et champs calculés) |
| `groups` | Champ visible/accessible seulement à ces groupes (`'base.group_system'`) |
| `tracking` | Suivi des modifications dans le chatter (nécessite `mail.thread`) |
| `translate` | Traduisible |
| `compute`, `inverse`, `search`, `store`, `precompute` | Champs calculés |
| `related` | Champ lié |
| `company_dependent` | Valeur différente par société (jsonb) |
| `aggregator` | Agrégation en vue groupée : `'sum'`, `'avg'`, `'max'`, `'min'`, `'count'`, `'count_distinct'`, `'bool_and'`, `'bool_or'`, `'array_agg'` (anciennement `group_operator`) |
| `ondelete` (m2o) | `'set null'` (défaut), `'restrict'`, `'cascade'` |
| `domain`, `context` (relationnels) | Filtre et contexte lors de la sélection |
| `check_company` (m2o) | Vérifie la cohérence société |

### 4.3 Exemple

```python
class LibraryBook(models.Model):
    _name = 'library.book'
    _description = 'Library Book'

    name = fields.Char(string='Title', required=True, translate=True, index='trigram')
    isbn = fields.Char(string='ISBN', copy=False, index=True)
    summary = fields.Html(sanitize=True)
    pages = fields.Integer()
    price = fields.Monetary(currency_field='currency_id', aggregator='sum')
    currency_id = fields.Many2one(
        'res.currency', default=lambda self: self.env.company.currency_id, required=True)
    state = fields.Selection(
        [('available', 'Available'), ('borrowed', 'Borrowed'), ('lost', 'Lost')],
        default='available', required=True, tracking=True)
    cover = fields.Image(max_width=512, max_height=512)
    purchase_date = fields.Date()
    internal_note = fields.Text(groups='library_mgmt.group_library_manager')
    active = fields.Boolean(default=True)   # champ spécial : archivage
    company_id = fields.Many2one('res.company', default=lambda self: self.env.company)
```

Champs **spéciaux** reconnus par l'ORM : `active` (archivage : les records `active=False` sont exclus des `search` par défaut), `company_id` (règles multi-société), `sequence` (tri par drag & drop avec `widget="handle"`), `state` (statusbar), `parent_id` (hiérarchie), `currency_id` (Monetary).

### 4.4 Erreurs fréquentes

- `fields.Monetary` sans `currency_id` → erreur au chargement.
- `default=fields.Date.today()` (avec parenthèses) → valeur figée au **démarrage du serveur**. Utiliser `default=fields.Date.context_today` (callable).
- Comparer un `Datetime` à une date locale sans conversion de fuseau.
- `required=True` ajouté sur un modèle existant qui contient des NULL → l'ajout de la contrainte NOT NULL échoue (warning) : prévoir une valeur par défaut ou un script de migration.

### 4.5 Questions d'entretien

- **Q : Différence entre `readonly` et `groups` sur un champ ?** `readonly` n'agit que sur l'UI ; `groups` restreint l'accès au champ lui-même (lecture/écriture refusées côté serveur et champ retiré des vues pour les autres utilisateurs).
- **Q : Comment Odoo stocke-t-il un champ traduisible ?** Depuis 16.0, dans une colonne `jsonb` par langue.
- **Q : Qu'est-ce que `aggregator` ?** La fonction d'agrégation utilisée dans les vues groupées (liste groupée, pivot) ; remplace `group_operator` depuis 18.0.

---

## 5. Champs relationnels

### 5.1 Définition

| Champ | Cardinalité | Stockage | Paramètres essentiels |
|---|---|---|---|
| `Many2one('comodel')` | N → 1 | Colonne `int4` FK | `ondelete`, `domain`, `check_company`, `auto_join` |
| `One2many('comodel', 'inverse_m2o')` | 1 → N | **Aucun** (inverse d'un Many2one existant sur le comodel) | `inverse_name` obligatoire |
| `Many2many('comodel', relation, column1, column2)` | N ↔ N | Table de relation | Noms de table optionnels si un seul m2m entre les 2 modèles |

### 5.2 Fonctionnement interne

- Accéder à `loan.book_id` retourne un **recordset** (vide si non renseigné, jamais `None`).
- Le One2many est calculé à partir du Many2one inverse : `book.loan_ids` ⇔ `search([('book_id', '=', book.id)])`.
- Le Many2many génère une table `library_book_library_tag_rel(library_book_id, library_tag_id)` si on ne précise pas de nom. Si **deux** Many2many relient les mêmes modèles, il **faut** nommer les tables, sinon collision.

### 5.3 Exemple

```python
class LibraryBook(models.Model):
    _inherit = 'library.book'

    author_ids = fields.Many2many(
        'res.partner',
        relation='library_book_author_rel',   # nom explicite (bonne pratique)
        column1='book_id',
        column2='partner_id',
        string='Authors',
    )
    tag_ids = fields.Many2many('library.tag')
    loan_ids = fields.One2many('library.loan', 'book_id', string='Loans')
    publisher_id = fields.Many2one(
        'res.partner', ondelete='restrict',
        domain="[('is_company', '=', True)]")
```

### 5.4 Écrire des relations : les `Command`

```python
from odoo.fields import Command

book.write({
    'tag_ids': [
        Command.link(tag.id),             # (4, id)     ajoute un lien existant
        Command.unlink(old_tag.id),       # (3, id)     retire le lien (ne supprime pas le record)
    ],
    'loan_ids': [
        Command.create({'member_id': partner.id}),   # (0, 0, vals) crée et lie
        Command.update(loan.id, {'note': 'x'}),      # (1, id, vals) met à jour
        Command.delete(old_loan.id),                 # (2, id)       supprime le record
    ],
})
book.write({'tag_ids': [Command.set(tags.ids)]})     # (6, 0, ids) remplace tout
book.write({'tag_ids': [Command.clear()]})           # (5,)        vide
```

| Command | Tuple | Effet |
|---|---|---|
| `create(vals)` | `(0, 0, vals)` | Crée un record et le lie |
| `update(id, vals)` | `(1, id, vals)` | Met à jour un record lié |
| `delete(id)` | `(2, id, 0)` | Supprime le record de la base |
| `unlink(id)` | `(3, id, 0)` | Retire le lien (m2m) ; pour o2m, dépend de `ondelete` de l'inverse |
| `link(id)` | `(4, id, 0)` | Ajoute un lien |
| `clear()` | `(5, 0, 0)` | Retire tous les liens |
| `set(ids)` | `(6, 0, ids)` | Remplace les liens |

### 5.5 Cas réel

Une ligne de commande (`sale.order.line`) a un Many2one `order_id` vers `sale.order` (`ondelete='cascade'`), et `sale.order` a un One2many `order_line`. Les taxes sont un Many2many.

### 5.6 Erreurs fréquentes

- One2many sans Many2one inverse → erreur au chargement.
- `ondelete='cascade'` sur un Many2one vers un modèle de référence (ex. partenaire) → supprimer le partenaire supprime l'historique.
- `ondelete='restrict'` oublié sur un lien comptable critique.
- Écrire `book.tag_ids = [tag.id]` en pensant ajouter : en affectation directe d'une liste d'ids, on **remplace**. Utiliser `Command.link` pour ajouter.

### 5.7 Questions d'entretien

- **Q : Un One2many crée-t-il une colonne ?** Non, il s'appuie sur le Many2one inverse.
- **Q : Différence entre `Command.unlink` et `Command.delete` ?** `unlink` retire le lien ; `delete` supprime le record cible.
- **Q : Valeurs possibles de `ondelete` ?** `set null` (défaut, interdit si `required`), `restrict`, `cascade`.

---

## 6. Recordsets et Environment

### 6.1 Définition

Un **recordset** est une collection **ordonnée** d'enregistrements d'un même modèle. **Toute** méthode de modèle s'exécute sur un recordset `self` (éventuellement vide ou d'un seul élément). Un *record* est simplement un recordset de taille 1.

L'**Environment** (`self.env`) regroupe : le curseur (`cr`), l'utilisateur (`uid`), le contexte (`context`), le mode superutilisateur (`su`), et donne accès au registry : `self.env['library.book']`.

### 6.2 Fonctionnement interne

```
recordset = (env, _ids: tuple, _prefetch_ids)
              │
              ├── env.cr       → curseur psycopg2 (transaction)
              ├── env.uid      → id utilisateur
              ├── env.context  → frozendict (lang, tz, allowed_company_ids, …)
              ├── env.su       → True si sudo()
              └── env.cache    → cache partagé par tous les recordsets de la transaction
```

- Un recordset **ne contient que des ids** ; les valeurs vivent dans le **cache** de l'environnement.
- Les recordsets sont **immuables** côté ids : les opérations ensemblistes renvoient de nouveaux recordsets.

### 6.3 Exemple

```python
books = self.env['library.book'].search([('state', '=', 'available')])

len(books)                 # nombre
bool(books)                # False si vide
books[0]                   # premier record
books[:5]                  # 5 premiers
books.ids                  # [3, 7, 9]

for book in books:         # itération record par record
    print(book.name)

a | b                      # union (sans doublons, ordre conservé)
a & b                      # intersection
a - b                      # différence
book in books              # appartenance
books.ensure_one()         # lève ValueError si len != 1

# Accès à un champ sur un recordset multiple : interdit sauf si un seul record
books.name                 # ValueError: Expected singleton
books.mapped('name')       # correct → liste
```

### 6.4 Cas réel

Une méthode bouton appelée depuis une vue liste sur 50 lignes sélectionnées reçoit `self` = 50 records : il **faut** boucler.

```python
def action_mark_lost(self):
    for book in self:
        if book.state == 'borrowed':
            raise UserError(self.env._("Book %s is currently borrowed.", book.name))
    self.write({'state': 'lost'})      # un seul UPDATE pour tout le recordset
```

### 6.5 Erreurs fréquentes

- `Expected singleton` : accès à un champ sur plusieurs records. Corriger avec une boucle ou `ensure_one()`.
- Tester `if record.partner_id is None` : un m2o vide est un recordset vide, utiliser `if not record.partner_id`.

### 6.6 Questions d'entretien

- **Q : Qu'est-ce qu'un recordset ?** Une collection ordonnée d'ids d'un modèle liée à un environnement ; les valeurs sont dans le cache de l'environnement.
- **Q : Que vaut `self` dans une méthode `@api.model` ?** Un recordset vide du modèle (on n'utilise que le modèle, pas les records).

---

## 7. `self.env`, `env.user`, `env.company`, `env.context`

### 7.1 Définition et tableau

| Attribut | Type | Contenu |
|---|---|---|
| `self.env.cr` | Cursor | Transaction en cours |
| `self.env.uid` | int | Id utilisateur |
| `self.env.user` | `res.users` (record) | Utilisateur courant (même en sudo, c'est l'utilisateur réel) |
| `self.env.company` | `res.company` | Société **active** (première de `allowed_company_ids`) |
| `self.env.companies` | `res.company` | Toutes les sociétés cochées dans le sélecteur |
| `self.env.context` | frozendict | Contexte (immuable) |
| `self.env.lang` | str | Langue courante |
| `self.env.su` | bool | Mode superutilisateur |
| `self.env.ref(xmlid)` | record | Record par external ID |
| `self.env._(msg, *args)` | str | Traduction (Odoo 18+) |
| `self.env.is_admin()`, `is_system()`, `is_superuser()` | bool | Tests de privilèges |

### 7.2 Modifier l'environnement

```python
# Nouveau contexte (fusionné)
books = self.env['library.book'].with_context(active_test=False).search([])  # inclut archivés

# Remplacer tout le contexte
records.with_context({'lang': 'fr_FR'})

# Autre utilisateur
self.env['library.loan'].with_user(self.env.ref('base.user_demo'))

# Autre société
self.with_company(company_b).create({...})

# Superutilisateur (ignore ACL et record rules)
self.env['library.book'].sudo().search_count([])
```

Clés de contexte courantes :

| Clé | Effet |
|---|---|
| `active_test=False` | Inclut les records archivés dans `search` |
| `lang`, `tz` | Langue / fuseau |
| `default_<champ>` | Valeur par défaut à la création (ex. `default_member_id`) |
| `active_id`, `active_ids`, `active_model` | Records sélectionnés (actions, wizards) |
| `tracking_disable=True` | Désactive le tracking mail (imports massifs) |
| `mail_create_nolog`, `mail_notrack` | Contrôle des messages du chatter |
| `allowed_company_ids` | Sociétés actives |
| `search_default_<filtre>` | Filtre actif par défaut dans la vue de recherche |
| `group_by` | Regroupement par défaut |

### 7.3 Erreurs fréquentes

- `self.env.context['x'] = 1` → **impossible** (frozendict). Utiliser `with_context`.
- Utiliser `self._context` / `self._uid` / `self._cr` → **dépréciés en 19.0**.
- Passer des `default_*` dans le contexte d'une action qui ouvre un formulaire, puis créer d'autres modèles dans la même méthode : les `default_` **s'appliquent aussi** à ces créations si le champ existe. Nettoyer le contexte si besoin.

### 7.4 Questions d'entretien

- **Q : Différence entre `env.company` et `env.companies` ?** Société active (unique) vs ensemble des sociétés sélectionnées dans le switcher.
- **Q : Comment inclure les records archivés dans une recherche ?** `with_context(active_test=False)` ou un domaine sur `active` explicite (`('active', 'in', [True, False])`).
- **Q : `env.user` en sudo ?** C'est toujours l'utilisateur réel ; `sudo()` change seulement `env.su`.

---

## 8. CRUD

### 8.1 Tableau de référence

| Méthode | Signature | Retour | SQL |
|---|---|---|---|
| `create` | `create(vals_list)` | recordset | INSERT (batch) |
| `write` | `records.write(vals)` | `True` | UPDATE (au flush) |
| `unlink` | `records.unlink()` | `True` | DELETE |
| `search` | `search(domain, offset=0, limit=None, order=None)` | recordset | SELECT id |
| `search_count` | `search_count(domain, limit=None)` | int | SELECT count |
| `search_fetch` | `search_fetch(domain, field_names, …)` | recordset avec cache rempli | 1 SELECT |
| `browse` | `browse(ids)` | recordset | **aucun** (lazy) |
| `read` | `records.read(fields)` | liste de dicts | SELECT |
| `search_read` | `search_read(domain, fields, …)` | liste de dicts | SELECT |
| `fetch` | `records.fetch(field_names)` | None (remplit le cache) | SELECT |
| `copy` | `record.copy(default=None)` | nouveau record | INSERT |
| `exists` | `records.exists()` | records encore en base | SELECT |
| `_read_group` | `_read_group(domain, groupby, aggregates)` | liste de tuples | SELECT … GROUP BY |

### 8.2 `create`

```python
class LibraryLoan(models.Model):
    _inherit = 'library.loan'

    @api.model_create_multi                  # create reçoit TOUJOURS une liste de dicts
    def create(self, vals_list):
        for vals in vals_list:
            if vals.get('reference', 'New') == 'New':
                vals['reference'] = self.env['ir.sequence'].next_by_code('library.loan') or 'New'
        loans = super().create(vals_list)    # un seul INSERT multi-lignes si possible
        loans.book_id.write({'state': 'borrowed'})
        return loans
```

- `@api.model_create_multi` est la **norme** : on peut toujours appeler `create({...})` avec un dict, l'ORM le convertit en liste.
- Ne jamais oublier le `return`.

### 8.3 `write`

```python
def write(self, vals):
    if 'state' in vals and vals['state'] == 'returned':
        vals.setdefault('date_returned', fields.Date.context_today(self))
    res = super().write(vals)
    if 'book_id' in vals:
        self._check_book_availability()
    return res
```

- `write` s'applique à **tout** le recordset avec les **mêmes** valeurs.
- L'affectation `record.field = value` appelle `write` en interne (mais une par champ et par record) : en boucle, préférer un `write` groupé.

### 8.4 `unlink` et `@api.ondelete`

```python
@api.ondelete(at_uninstall=False)
def _unlink_except_active_loan(self):
    if any(loan.state == 'ongoing' for loan in self):
        raise UserError(self.env._("You cannot delete an ongoing loan."))
```

Bonne pratique (depuis 15.0) : **ne pas surcharger `unlink`** pour bloquer une suppression, mais utiliser `@api.ondelete(at_uninstall=False)` : ainsi la désinstallation du module n'est pas bloquée par la règle.

### 8.5 `search`, `search_count`, `browse`

```python
Book = self.env['library.book']

Book.search([('state', '=', 'available')], order='name', limit=10)
Book.search_count([('state', '=', 'borrowed')])
Book.search([], limit=1, order='create_date desc')

books = Book.browse([1, 2, 3])        # pas de SQL ; si un id n'existe pas → MissingError à la lecture
books = books.exists()                # ne garde que les ids existants
```

`browse` ne vérifie **rien** ; c'est l'accès aux champs qui déclenche la lecture (et les contrôles d'accès).

### 8.6 `read`, `search_read`

```python
data = books.read(['name', 'state', 'author_ids'])
# [{'id': 1, 'name': 'Dune', 'state': 'available', 'author_ids': [5, 6]}, ...]
# Many2one → (id, display_name)

Book.search_read([('state', '=', 'available')], ['name'], limit=5)
```

`read` sert surtout aux **API** (RPC, JSON). Dans le code Python métier, on préfère **accéder aux champs du recordset** (cache + prefetch).

### 8.7 `_read_group` (agrégations)

```python
# Nombre de prêts et total des pénalités par membre
groups = self.env['library.loan']._read_group(
    domain=[('state', '=', 'returned')],
    groupby=['member_id'],
    aggregates=['__count', 'penalty_amount:sum'],
)
for member, count, penalty in groups:
    print(member.name, count, penalty)       # member est un recordset !
```

`_read_group` (17+) renvoie des **tuples** avec des recordsets pour les groupby relationnels. `read_group` est **déprécié** (18.2) au profit de `_read_group` (back-end) et `formatted_read_group` (API publique utilisée par le client web).

### 8.8 Erreurs fréquentes

- Surcharger `create` sans `@api.model_create_multi` → warning et comportement incorrect sur les créations en lot.
- Faire `search` dans une boucle (N requêtes) au lieu d'une seule recherche avec `in`.
- Utiliser `search([])` puis `len()` au lieu de `search_count`.
- Oublier `return super().write(vals)`.

### 8.9 Questions d'entretien

- **Q : Différence entre `browse` et `search` ?** `browse` construit un recordset à partir d'ids sans requête ; `search` exécute un SELECT avec le domaine **et les record rules**.
- **Q : Différence entre `read` et l'accès direct aux champs ?** `read` renvoie des dicts sérialisables (API) ; l'accès direct utilise le cache/prefetch et retourne des recordsets pour les relations.
- **Q : Pourquoi `@api.model_create_multi` ?** Pour créer plusieurs records en une fois (INSERT batch) ; c'est la signature standard de `create`.
- **Q : Comment empêcher la suppression d'un record selon son état ?** Méthode `@api.ondelete(at_uninstall=False)` qui lève `UserError`.

---

## 9. `filtered`, `mapped`, `sorted`

### 9.1 Définition

| Méthode | Entrée | Sortie | SQL ? |
|---|---|---|---|
| `filtered(func)` | lambda ou nom de champ (`'active'`) | recordset filtré | Non (en mémoire) |
| `filtered_domain(domain)` | domaine | recordset filtré | Non |
| `mapped(func_or_path)` | `'field'`, `'rel.field'`, lambda | liste **ou** recordset (si champ relationnel, dédoublonné) | Lecture éventuelle |
| `sorted(key=None, reverse=False)` | lambda ou nom de champ ; sans clé = `_order` | recordset trié | Non |
| `grouped(key)` | champ ou fonction | dict `{clé: recordset}` | Non |

### 9.2 Exemple

```python
loans = self.env['library.loan'].search([])

late = loans.filtered(lambda l: l.date_due and l.date_due < fields.Date.today() and l.state == 'ongoing')
returned = loans.filtered_domain([('state', '=', 'returned')])

members = loans.mapped('member_id')            # recordset res.partner, sans doublons
emails = loans.mapped('member_id.email')       # liste de str
names = loans.mapped(lambda l: l.book_id.name.upper())

by_date = loans.sorted('date_start', reverse=True)
by_late = loans.sorted(key=lambda l: (l.member_id.name, l.date_due))

by_member = loans.grouped('member_id')         # {partner: loans}
```

### 9.3 Cas réel

Dans un cron de relance : `late_loans.mapped('member_id')` donne la liste unique des membres à notifier.

### 9.4 Erreurs fréquentes

- Utiliser `filtered` sur un très grand recordset alors qu'un `search` avec domaine serait exécuté en SQL (beaucoup plus rapide).
- `mapped('field')` sur un champ non relationnel renvoie une **liste** (avec doublons), pas un recordset.

### 9.5 Questions d'entretien

- **Q : Quand préférer `search` à `filtered` ?** Quand on part de toute la table ou d'un gros volume : le filtrage SQL est indexé et ne charge pas les données. `filtered` est adapté à un recordset déjà chargé.
- **Q : Que renvoie `mapped('partner_id')` ?** Un recordset `res.partner` dédoublonné.

---

## 10. Décorateurs `api`

### 10.1 Vue d'ensemble

| Décorateur | Rôle |
|---|---|
| `@api.depends(*fields)` | Dépendances d'un champ calculé (déclenche le recalcul) |
| `@api.depends_context(*keys)` | Le calcul dépend de clés de contexte (ex. `'company'`) |
| `@api.onchange(*fields)` | Logique **UI** dans le formulaire (avant sauvegarde) |
| `@api.constrains(*fields)` | Validation Python après create/write |
| `@api.model` | Méthode de niveau modèle (self = recordset vide) |
| `@api.model_create_multi` | Signature de `create(vals_list)` |
| `@api.ondelete(at_uninstall=False)` | Vérification avant suppression |
| `@api.returns` | Type de retour (rare, compat) |
| `@api.autovacuum` | Méthode appelée par le cron de nettoyage quotidien |
| `@api.private` | **Odoo 18.2+/19** : méthode Python publique **non appelable par RPC** |

### 10.2 `@api.depends`

**Fonctionnement interne** : à la construction du registry, Odoo bâtit un **graphe de dépendances** champ → champs dépendants. Quand un champ est modifié (`write`), l'ORM marque les champs dépendants des records concernés « à recalculer » (et, pour les champs non stockés, les invalide du cache). Les champs stockés sont recalculés au plus tard au **flush** ; les champs non stockés à la prochaine lecture.

```python
total_loans = fields.Integer(compute='_compute_total_loans', store=True)

@api.depends('loan_ids', 'loan_ids.state')     # chemins pointés autorisés
def _compute_total_loans(self):
    for book in self:                           # TOUJOURS boucler
        book.total_loans = len(book.loan_ids.filtered(lambda l: l.state != 'cancelled'))
```

### 10.3 `@api.onchange`

**Fonctionnement interne** : le client appelle `onchange()` sur le serveur avec les valeurs du formulaire ; le serveur crée un **record en mémoire (NewId)**, applique la méthode, et renvoie les valeurs modifiées + éventuels warnings. **Rien n'est écrit en base**. Les onchange ne s'exécutent **que dans l'UI** (pas lors d'un `create` en Python, ni en import).

```python
@api.onchange('book_id')
def _onchange_book_id(self):
    if self.book_id and self.book_id.state != 'available':
        return {
            'warning': {
                'title': self.env._("Book unavailable"),
                'message': self.env._("This book is currently %s.", self.book_id.state),
            }
        }
```

> **Bonne pratique moderne** : pour calculer une valeur à partir d'une autre, préférer un **champ calculé stocké avec `readonly=False`** (`compute` + `store=True` + `readonly=False`) plutôt qu'un onchange. Le calcul s'applique alors **aussi** en Python, en import et en RPC, et reste modifiable par l'utilisateur. Garder `@api.onchange` pour les **avertissements** UI.

```python
date_due = fields.Date(compute='_compute_date_due', store=True, readonly=False, precompute=True)

@api.depends('date_start')
def _compute_date_due(self):
    for loan in self:
        loan.date_due = loan.date_start and fields.Date.add(loan.date_start, days=14)
```

### 10.4 `@api.constrains`

```python
from odoo.exceptions import ValidationError

@api.constrains('date_start', 'date_due')
def _check_dates(self):
    for loan in self:
        if loan.date_due and loan.date_start and loan.date_due < loan.date_start:
            raise ValidationError(self.env._("Due date must be after start date."))
```

- Déclenché après `create`/`write` si **un des champs listés** est dans les valeurs écrites.
- **Ne supporte pas les chemins pointés** (`'partner_id.email'` est ignoré).
- Si le champ n'est pas présent dans les vals (ex. non modifié), la contrainte n'est pas vérifiée.

### 10.5 `@api.private` (Odoo 19)

```python
from odoo import api

@api.private
def compute_fines(self):
    """Méthode réutilisable par d'autres modules (pas de _), mais
    interdite aux appels RPC (web client, JSON-2)."""
    ...
```

Historiquement, seule la convention « nom commençant par `_` » empêchait l'appel RPC. `@api.private` permet d'avoir une méthode **publique en Python** mais **privée en RPC**.

### 10.6 Erreurs fréquentes

- `@api.depends` incomplet → valeur stockée **périmée** (bug classique en production).
- Méthode compute qui ne fixe pas la valeur pour **chaque** record (branche `if` sans `else`) → `ValueError: Compute method failed to assign`.
- Logique métier critique dans `@api.onchange` → non appliquée en import/API.
- `@api.constrains('partner_id.email')` → ignoré silencieusement.
- `@api.depends('id')` sur un champ stocké → interdit/inutile.

### 10.7 Questions d'entretien

- **Q : Différence entre `@api.onchange` et `@api.depends` ?** onchange = UI uniquement, record virtuel, pas d'écriture ; depends = déclare les dépendances d'un champ calculé, recalcul automatique côté serveur dans tous les contextes.
- **Q : Différence entre `@api.constrains` et contrainte SQL ?** La contrainte SQL est vérifiée par PostgreSQL (plus fiable et rapide, même en SQL direct), mais limitée à ce que SQL exprime ; `@api.constrains` permet une logique Python arbitraire mais n'est vérifiée que via l'ORM et seulement si les champs listés sont modifiés.
- **Q : À quoi sert `@api.private` ?** À empêcher l'appel d'une méthode publique via RPC (Odoo 18.2+/19).

---

## 11. Champs calculés, stockés et related

### 11.1 Définition

| Type | Déclaration | Stockage | Recherche/tri/groupby |
|---|---|---|---|
| Calculé non stocké | `compute='_compute_x'` | Non | Non (sauf méthode `search=`) |
| Calculé stocké | `compute=..., store=True` | Oui | Oui |
| Calculé modifiable | `compute=..., store=True, readonly=False` | Oui | Oui ; l'utilisateur peut écraser la valeur |
| Avec inverse | `compute=..., inverse='_inverse_x'` | selon `store` | Permet l'écriture |
| Related | `related='book_id.isbn'` | Non par défaut (`store=True` possible) | Oui si stocké |

### 11.2 Fonctionnement interne

- Non stocké : calculé à la **lecture**, mis en cache pour la transaction, invalidé quand une dépendance change.
- Stocké : calculé lors du create/write (au flush), écrit en base. **Coûteux** si les dépendances changent souvent ou concernent beaucoup de records (ex. un champ dépendant de `partner_id.country_id` sur 1 million de lignes : changer le pays d'un partenaire recalcule tous ses records).
- `precompute=True` : calculé **avant** l'INSERT (évite un UPDATE supplémentaire), utile pour les champs stockés de modèles volumineux.
- `related` : sucre syntaxique pour un compute (+ inverse si on le rend modifiable). Selon la doc ORM, un related est par défaut **non stocké, non copié, en lecture seule, et calculé en mode superutilisateur**. Si on le déclare `readonly=False`, écrire dessus **modifie le record cible** (ex. changer `book_isbn` sur un prêt modifie l'ISBN du livre) — à faire en connaissance de cause. Comme il est calculé en sudo, un related peut exposer une valeur que l'utilisateur n'aurait pas le droit de lire directement : attention aux données sensibles.

### 11.3 Exemple complet

```python
class LibraryLoan(models.Model):
    _inherit = 'library.loan'

    # Related (non stocké) : affichage de l'ISBN du livre
    book_isbn = fields.Char(related='book_id.isbn', string='ISBN')

    # Related stocké : permet de grouper les prêts par auteur principal
    member_country_id = fields.Many2one(related='member_id.country_id', store=True)

    # Calculé non stocké, avec recherche personnalisée
    is_late = fields.Boolean(compute='_compute_is_late', search='_search_is_late')

    # Calculé stocké avec inverse
    duration_days = fields.Integer(
        compute='_compute_duration', inverse='_inverse_duration', store=True)

    @api.depends('date_due', 'state')
    def _compute_is_late(self):
        today = fields.Date.context_today(self)
        for loan in self:
            loan.is_late = bool(loan.state == 'ongoing' and loan.date_due and loan.date_due < today)

    def _search_is_late(self, operator, value):
        if operator not in ('=', '!='):
            return NotImplemented          # Odoo 19 : signaler l'opérateur non supporté
        today = fields.Date.context_today(self)
        domain = [('state', '=', 'ongoing'), ('date_due', '<', today)]
        positive = (operator == '=') == bool(value)
        return domain if positive else ['!', '&'] + domain

    @api.depends('date_start', 'date_due')
    def _compute_duration(self):
        for loan in self:
            if loan.date_start and loan.date_due:
                loan.duration_days = (loan.date_due - loan.date_start).days
            else:
                loan.duration_days = 0

    def _inverse_duration(self):
        for loan in self:
            if loan.date_start:
                loan.date_due = fields.Date.add(loan.date_start, days=loan.duration_days)
```

> Note : le domaine négatif `['!', '&', A, B]` = NOT(A AND B). On pourrait aussi l'écrire avec la classe `Domain` (§14) : `~Domain(domain)`.

### 11.4 Cas réel

- `amount_total` d'une facture : calculé stocké (doit être trié/groupé/sommé).
- `is_late` : non stocké (dépend de la date du jour, valeur instable) + méthode `search` pour pouvoir filtrer.

### 11.5 Erreurs fréquentes

- Stocker un champ qui dépend de `today` → valeur jamais mise à jour (la date change sans `write`). Ne pas stocker, ou recalculer par cron.
- Champ calculé non stocké utilisé dans un filtre de vue sans `search=` → erreur « non-stored field ».
- Related déclaré `readonly=False` et affiché dans une vue : l'utilisateur écrase la donnée source par accident.

### 11.6 Questions d'entretien

- **Q : Quand stocker un champ calculé ?** Quand on doit le rechercher, trier, grouper ou l'agréger, ou quand il est coûteux à calculer et lu souvent, à condition qu'il ne dépende que de champs (pas du temps ni de l'utilisateur).
- **Q : Comment rendre un champ calculé modifiable ?** `readonly=False` + `store=True` (valeur écrasable) ou une méthode `inverse`.
- **Q : Comment filtrer sur un champ calculé non stocké ?** En définissant `search='_search_x'` qui renvoie un domaine.

---

## 12. Valeurs par défaut

### 12.1 Mécanismes (par ordre de priorité décroissante)

1. Valeur fournie explicitement dans `create(vals)`.
2. Clé de contexte `default_<champ>` (ex. depuis une action ou un bouton).
3. Défaut utilisateur (`ir.default`, « Définir par défaut » dans le mode debug).
4. Attribut `default=` du champ.
5. Surcharge de `default_get(fields_list)`.

> Les champs calculés stockés `readonly=False` agissent aussi comme des « défauts dynamiques ».

### 12.2 Exemple

```python
date_start = fields.Date(default=fields.Date.context_today)    # callable : évalué à chaque création
user_id = fields.Many2one('res.users', default=lambda self: self.env.user)
company_id = fields.Many2one('res.company', default=lambda self: self.env.company)
state = fields.Selection([...], default='draft')

def _default_max_loans(self):
    return int(self.env['ir.config_parameter'].sudo().get_param('library.max_loans', 3))

max_loans = fields.Integer(default=_default_max_loans)

@api.model
def default_get(self, fields_list):
    res = super().default_get(fields_list)
    if 'book_id' in fields_list and self.env.context.get('active_model') == 'library.book':
        res['book_id'] = self.env.context.get('active_id')
    return res
```

### 12.3 Erreurs fréquentes

- `default=fields.Datetime.now()` (appel immédiat) → date figée au démarrage.
- `default=self.env.user` (pas de lambda) → `self` n'existe pas au niveau classe → erreur.
- Défaut qui fait un `search` coûteux → exécuté à **chaque** ouverture de formulaire.

### 12.4 Questions d'entretien

- **Q : Comment préremplir un champ à partir d'un bouton ?** Retourner une action avec `context={'default_book_id': self.id}`.
- **Q : Pourquoi passer une fonction plutôt qu'une valeur ?** Pour évaluer la valeur à chaque création (date du jour, utilisateur courant).

---

## 13. Contraintes SQL et Python

### 13.1 Contraintes SQL en Odoo 19 : `models.Constraint`

**Changement majeur** : depuis 18.1 / **19.0**, les contraintes et index se déclarent comme **attributs du modèle**. L'ancien `_sql_constraints = [...]` est **ignoré** en 19 (le registry logue un avertissement « no longer supported »).

```python
class LibraryBook(models.Model):
    _name = 'library.book'
    _description = 'Library Book'

    name = fields.Char(required=True)
    isbn = fields.Char()
    copies = fields.Integer(default=1)
    company_id = fields.Many2one('res.company')

    # Contrainte UNIQUE — nom PostgreSQL généré : library_book_isbn_uniq
    _isbn_uniq = models.Constraint(
        'UNIQUE(isbn, company_id)',
        'An ISBN must be unique per company.',
    )
    # Contrainte CHECK
    _copies_positive = models.Constraint(
        'CHECK(copies >= 0)',
        'The number of copies cannot be negative.',
    )
    # Index simple (multi-colonnes)
    _name_company_idx = models.Index('(company_id, name)')
```

| Ancien (≤ 18.0) | Odoo 19 |
|---|---|
| `_sql_constraints = [('isbn_uniq', 'unique(isbn)', 'msg')]` | `_isbn_uniq = models.Constraint('UNIQUE(isbn)', 'msg')` |
| Index via `init()` + `cr.execute(CREATE INDEX…)` | `_my_idx = models.Index('(col1, col2)')` ou `models.UniqueIndex(...)` |

Nom de la contrainte en base : `<table>_<nom de l'attribut sans le _ initial>`.

### 13.2 Contraintes Python

```python
@api.constrains('copies', 'loan_ids')
def _check_copies_vs_loans(self):
    for book in self:
        ongoing = len(book.loan_ids.filtered(lambda l: l.state == 'ongoing'))
        if ongoing > book.copies:
            raise ValidationError(self.env._(
                "Book %(book)s has %(n)s ongoing loans but only %(c)s copies.",
                book=book.name, n=ongoing, c=book.copies))
```

### 13.3 Comparatif

| Critère | SQL (`models.Constraint`) | Python (`@api.constrains`) |
|---|---|---|
| Vérifiée par | PostgreSQL | ORM après create/write |
| Contourne-t-on en SQL direct ? | Non | Oui |
| Expressivité | UNIQUE, CHECK, EXCLUDE (SQL) | Toute logique Python, relations |
| Performance | Excellente | Une boucle Python |
| Moment de l'erreur | Au flush (IntegrityError traduite en message) | Au create/write |
| Ajout sur données existantes | Échoue si données invalides (warning au chargement) | Pas de vérification rétroactive |

### 13.4 Erreurs fréquentes

- Utiliser `_sql_constraints` en Odoo 19 → **contrainte silencieusement absente**.
- UNIQUE sur une colonne pouvant être NULL : en PostgreSQL, plusieurs NULL sont autorisés (sauf `NULLS NOT DISTINCT`, PG15+).
- `@api.constrains` sans boucle sur `self`.

### 13.5 Questions d'entretien

- **Q : Comment déclare-t-on une contrainte d'unicité en Odoo 19 ?** Avec un attribut `models.Constraint('UNIQUE(champ)', 'message')`.
- **Q : Laquelle privilégier ?** SQL quand c'est exprimable (garantie forte, performance), Python pour les règles complexes.

---

## 14. Domaines

### 14.1 Syntaxe

Un domaine est une **liste de conditions** `(champ, opérateur, valeur)` combinées en notation **préfixée** (polonaise) :

```python
[('state', '=', 'ongoing'), ('date_due', '<', today)]           # AND implicite
['|', ('state', '=', 'draft'), ('state', '=', 'ongoing')]        # OR
['!', ('active', '=', True)]                                     # NOT
['&', ('a', '=', 1), '|', ('b', '=', 2), ('c', '=', 3)]           # a=1 AND (b=2 OR c=3)
```

| Opérateur | Sens |
|---|---|
| `=`, `!=`, `>`, `>=`, `<`, `<=` | Comparaison |
| `in`, `not in` | Appartenance à une liste |
| `like`, `ilike`, `not like`, `not ilike` | Contient (ilike = insensible à la casse) |
| `=like`, `=ilike` | Motif SQL avec `%` / `_` |
| `child_of`, `parent_of` | Hiérarchie |
| `any`, `not any` | Au moins un record lié vérifie un sous-domaine (17+) |

```python
# Prêts dont le livre a un tag "Rare"
[('book_id.tag_ids', 'any', [('name', '=', 'Rare')])]
# Équivalent "chemin pointé"
[('book_id.tag_ids.name', '=', 'Rare')]
```

### 14.2 La classe `Domain` (Odoo 19)

Le module `odoo.osv.expression` (`AND`, `OR`, `normalize_domain`) est **déprécié en 19.0**. On utilise `Domain` :

```python
from odoo.fields import Domain

d1 = Domain('state', '=', 'ongoing')
d2 = Domain('date_due', '<', fields.Date.today())
late = d1 & d2                         # AND
either = d1 | Domain('state', '=', 'draft')   # OR
not_late = ~late                       # NOT
combined = Domain.AND([d1, d2, Domain([('member_id', '!=', False)])])

loans = self.env['library.loan'].search(late)    # search accepte un Domain ou une liste
```

### 14.3 Questions d'entretien

- **Q : Comment écrire A OR B OR C ?** `['|', '|', A, B, C]` (n−1 opérateurs `|`).
- **Q : Comment combiner proprement des domaines en Odoo 19 ?** Avec `Domain` et les opérateurs `&`, `|`, `~`, ou `Domain.AND/OR`.

---

## 15. Cache ORM, prefetching et performance

### 15.1 Le cache

- Chaque environnement partage un **cache** par transaction : `(champ, id) → valeur`.
- Lire `book.name` deux fois = une seule requête.
- Les écritures sont d'abord appliquées **dans le cache** et marquées « dirty » ; elles sont envoyées en SQL au **flush** (avant un `search`, un `cr.execute` via ORM, un `_read_group`, à la fin de la requête, ou explicitement).

```python
self.env.flush_all()                                  # flush de tous les modèles
self.env['library.loan'].flush_model(['state'])       # flush d'un modèle/champs
records.flush_recordset(['state'])                    # flush d'un recordset
self.env['library.loan'].invalidate_model(['state'])  # vide le cache (après SQL direct)
self.env.invalidate_all()
```

### 15.2 Le prefetching

Quand on lit un champ sur **un** record d'un recordset, l'ORM lit ce champ (et les autres champs « prefetchables » de la même table : stockés, non binaires) **pour tous les records du recordset d'origine** (`_prefetch_ids`), par lots de 1000.

```python
loans = self.env['library.loan'].search([])      # 1 requête : SELECT id
for loan in loans:
    print(loan.reference)                        # 1 requête pour TOUS les loans (prefetch)
    print(loan.member_id.name)                   # 1 requête pour TOUS les partenaires concernés
# Total ≈ 3 requêtes, quel que soit le nombre de prêts
```

Contre-exemple (N+1) :

```python
for loan_id in loan_ids:
    loan = self.env['library.loan'].browse(loan_id)   # recordset de 1 → prefetch limité à 1
    print(loan.member_id.name)                         # 2 requêtes par itération
```

Correction : `self.env['library.loan'].browse(loan_ids)` puis boucle.

### 15.3 Lecture ciblée : `search_fetch` / `fetch`

```python
loans = self.env['library.loan'].search_fetch(
    [('state', '=', 'ongoing')], ['reference', 'member_id', 'date_due'])
# 1 seule requête : SELECT id, reference, member_id, date_due …
```

### 15.4 Règles de performance

| À faire | À éviter |
|---|---|
| `search` avec domaine, `search_count` | `search([])` puis `filtered` sur des milliers de records |
| `write` sur un recordset entier | `record.field = x` dans une boucle sur 10 000 records |
| `create(vals_list)` | `create` dans une boucle |
| `_read_group` pour agréger | boucles Python pour sommer |
| `index=True` sur les champs filtrés souvent | champs calculés stockés dépendant de relations très partagées |
| `with_context(tracking_disable=True)` en import massif | tracking sur des millions de lignes |
| `exists()` avant de traiter des ids externes | `browse` d'ids supprimés → `MissingError` |

### 15.5 Questions d'entretien

- **Q : Qu'est-ce que le prefetching ?** Lors de la lecture d'un champ sur un record, l'ORM charge ce champ pour tous les records du même recordset d'origine en une seule requête.
- **Q : Quand faut-il appeler `flush` ?** Avant d'exécuter du SQL brut qui lit des données modifiées via l'ORM dans la même transaction.
- **Q : Quand faut-il invalider le cache ?** Après un `UPDATE`/`DELETE` SQL direct, pour que l'ORM ne serve pas d'anciennes valeurs.

---

## 16. Transactions et gestion des erreurs

### 16.1 Exceptions Odoo (`odoo.exceptions`)

| Exception | Usage | Effet |
|---|---|---|
| `UserError` | Erreur métier affichée à l'utilisateur | Rollback + dialog |
| `ValidationError` | Contrainte non respectée (sous-classe de UserError) | idem |
| `AccessError` | Droits insuffisants | idem |
| `MissingError` | Record supprimé | idem |
| `AccessDenied` | Authentification refusée | Login échoué |
| `RedirectWarning(msg, action_id, button_text)` | Erreur avec bouton redirigeant vers une action (ex. config) | Dialog avec bouton |
| `CacheMiss` | Interne | — |

### 16.2 Savepoints

```python
from psycopg2 import IntegrityError   # ou via odoo.tools / errors selon le cas

for vals in rows:
    try:
        with self.env.cr.savepoint():           # SAVEPOINT … RELEASE/ROLLBACK TO
            self.env['library.book'].create(vals)
    except (ValidationError, IntegrityError) as e:
        _logger.warning("Ligne ignorée %s : %s", vals, e)
```

Un `savepoint()` permet d'annuler **une partie** de la transaction sans tout perdre (le curseur reste utilisable).

### 16.3 Commit manuel : quasi interdit

- **Ne jamais** appeler `self.env.cr.commit()` dans du code métier : cela casse l'atomicité, les tests (qui rollbackent), et peut laisser des données incohérentes.
- Exception contrôlée : les **crons** de traitement par lots — et en 19 on utilise `self.env['ir.cron']._commit_progress(...)` qui commit et suit la progression (voir 05-advanced-development).

### 16.4 Effets de bord et `postcommit`

Pour un effet externe (appel API, fichier), l'exécuter **après** le commit :

```python
self.env.cr.postcommit.add(lambda: requests.post(url, json=payload, timeout=10))
```

(`cr.precommit` / `cr.postcommit` sont des files de callbacks du curseur.)

### 16.5 Questions d'entretien

- **Q : Que se passe-t-il si une méthode lève une UserError après plusieurs `write` ?** Toute la transaction est annulée : aucun `write` n'est conservé.
- **Q : Différence UserError / ValidationError ?** ValidationError est sémantiquement réservée aux contraintes (`@api.constrains`), UserError aux erreurs métier ; les deux annulent la transaction et affichent un message.
- **Q : Pourquoi éviter `cr.commit()` ?** Il rompt l'atomicité de la requête, empêche le rollback en cas d'erreur ultérieure, et casse les tests et le rejeu automatique en cas de conflit de concurrence.

---

## 17. Modèle complet de référence

Code complet du modèle `library.loan` réutilisé dans tout le cours :

```python
# library_mgmt/models/library_loan.py
import logging
from datetime import timedelta

from odoo import api, fields, models
from odoo.exceptions import UserError, ValidationError

_logger = logging.getLogger(__name__)


class LibraryLoan(models.Model):
    _name = 'library.loan'
    _description = 'Book Loan'
    _inherit = ['mail.thread', 'mail.activity.mixin']
    _order = 'date_start desc, id desc'
    _rec_name = 'reference'
    _rec_names_search = ['reference', 'member_id.name', 'book_id.name']

    reference = fields.Char(readonly=True, copy=False, default='New', index=True)
    book_id = fields.Many2one('library.book', required=True, tracking=True,
                              domain="[('state', '=', 'available')]")
    member_id = fields.Many2one('res.partner', required=True, tracking=True,
                                domain="[('is_library_member', '=', True)]")
    user_id = fields.Many2one('res.users', default=lambda self: self.env.user,
                              string='Librarian')
    company_id = fields.Many2one('res.company', default=lambda self: self.env.company,
                                 required=True)
    currency_id = fields.Many2one(related='company_id.currency_id')
    date_start = fields.Date(default=fields.Date.context_today, required=True)
    date_due = fields.Date(compute='_compute_date_due', store=True, readonly=False,
                           precompute=True)
    date_returned = fields.Date(readonly=True, copy=False)
    state = fields.Selection([
        ('draft', 'Draft'),
        ('ongoing', 'Ongoing'),
        ('returned', 'Returned'),
        ('cancelled', 'Cancelled'),
    ], default='draft', required=True, tracking=True, copy=False)
    is_late = fields.Boolean(compute='_compute_is_late', search='_search_is_late')
    penalty_amount = fields.Monetary(compute='_compute_penalty', store=True,
                                     aggregator='sum')
    note = fields.Text()

    _dates_check = models.Constraint(
        'CHECK(date_due IS NULL OR date_due >= date_start)',
        'The due date must be after the start date.',
    )

    # ---------- Compute ----------
    @api.depends('date_start')
    def _compute_date_due(self):
        for loan in self:
            loan.date_due = loan.date_start and loan.date_start + timedelta(days=14)

    @api.depends('state', 'date_due')
    def _compute_is_late(self):
        today = fields.Date.context_today(self)
        for loan in self:
            loan.is_late = loan.state == 'ongoing' and bool(loan.date_due) and loan.date_due < today

    def _search_is_late(self, operator, value):
        if operator not in ('=', '!='):
            return NotImplemented
        today = fields.Date.context_today(self)
        late = [('state', '=', 'ongoing'), ('date_due', '<', today)]
        return late if (operator == '=') == bool(value) else ['!', '&'] + late

    @api.depends('date_returned', 'date_due')
    def _compute_penalty(self):
        daily = 0.5
        for loan in self:
            if loan.date_returned and loan.date_due and loan.date_returned > loan.date_due:
                loan.penalty_amount = (loan.date_returned - loan.date_due).days * daily
            else:
                loan.penalty_amount = 0.0

    # ---------- Constraints ----------
    @api.constrains('book_id', 'state')
    def _check_single_ongoing_loan(self):
        for loan in self.filtered(lambda l: l.state == 'ongoing'):
            count = self.search_count([
                ('book_id', '=', loan.book_id.id),
                ('state', '=', 'ongoing'),
                ('id', '!=', loan.id),
            ])
            if count >= loan.book_id.copies:
                raise ValidationError(self.env._("No copy of %s is available.", loan.book_id.name))

    # ---------- CRUD ----------
    @api.model_create_multi
    def create(self, vals_list):
        for vals in vals_list:
            if vals.get('reference', 'New') == 'New':
                vals['reference'] = self.env['ir.sequence'].next_by_code('library.loan') or 'New'
        return super().create(vals_list)

    @api.ondelete(at_uninstall=False)
    def _unlink_except_ongoing(self):
        if any(loan.state == 'ongoing' for loan in self):
            raise UserError(self.env._("You cannot delete an ongoing loan."))

    # ---------- Actions (boutons) ----------
    def action_confirm(self):
        for loan in self:
            if loan.state != 'draft':
                raise UserError(self.env._("Only draft loans can be confirmed."))
        self.write({'state': 'ongoing'})
        self.book_id.write({'state': 'borrowed'})
        return True

    def action_return(self):
        self.write({'state': 'returned', 'date_returned': fields.Date.context_today(self)})
        self.book_id.write({'state': 'available'})
        return True

    def action_cancel(self):
        self.filtered(lambda l: l.state in ('draft', 'ongoing')).write({'state': 'cancelled'})
```

---

### Références officielles

- ORM API : https://www.odoo.com/documentation/19.0/developer/reference/backend/orm.html
- Changelog ORM (19.0) : https://www.odoo.com/documentation/19.0/developer/reference/backend/orm/changelog.html
- Performance : https://www.odoo.com/documentation/19.0/developer/reference/backend/performance.html
- Tutoriel Server Framework 101 (chapitres 4 à 12) : https://www.odoo.com/documentation/19.0/developer/tutorials/server_framework_101.html

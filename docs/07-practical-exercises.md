# 07 — Cas pratiques (15 exercices progressifs avec solutions)

> **Mode d'emploi** : lisez l'énoncé, essayez **seul** pendant le temps indiqué (installez Odoo 19 Community en local), puis lisez la solution et surtout les explications. Les exercices construisent un module complet `library_mgmt`, puis des extensions.
>
> Environnement conseillé : `./odoo-bin -c odoo.conf -d lib_dev -i library_mgmt --dev=all` et le mode développeur activé dans le navigateur.

## Table des matières

| # | Thème | Niveau | Temps |
|---|---|---|---|
| 1 | [Squelette de module et premier modèle](#exercice-1--squelette-de-module) | ★ | 30 min |
| 2 | [Vues form, list, search](#exercice-2--vues-form-list-search) | ★ | 30 min |
| 3 | [Relations et séquence (prêts)](#exercice-3--relations-et-séquence) | ★★ | 45 min |
| 4 | [Champs calculés, related, recherche sur champ calculé](#exercice-4--champs-calculés) | ★★ | 45 min |
| 5 | [Contraintes SQL et Python](#exercice-5--contraintes) | ★★ | 30 min |
| 6 | [Workflow : états et boutons](#exercice-6--workflow) | ★★ | 45 min |
| 7 | [Étendre `res.partner` + smart button](#exercice-7--étendre-respartner) | ★★ | 45 min |
| 8 | [Sécurité : groupes, ACL, record rules](#exercice-8--sécurité) | ★★★ | 45 min |
| 9 | [Wizard de retour groupé](#exercice-9--wizard) | ★★★ | 45 min |
| 10 | [Cron de relance + template mail](#exercice-10--cron-et-mail) | ★★★ | 45 min |
| 11 | [Rapport PDF QWeb](#exercice-11--rapport-qweb) | ★★ | 30 min |
| 12 | [Controller public + route JSON](#exercice-12--controllers) | ★★★ | 45 min |
| 13 | [Tests unitaires](#exercice-13--tests-unitaires) | ★★★ | 45 min |
| 14 | [Optimisation : corriger un N+1](#exercice-14--optimisation) | ★★★ | 30 min |
| 15 | [Module pont avec la vente (`sale.order`)](#exercice-15--module-pont-avec-la-vente) | ★★★ | 45 min |

---

## Exercice 1 — Squelette de module

### Énoncé

Créez le module `library_mgmt` (Odoo 19, LGPL-3) dépendant de `base` et `mail`, avec un modèle `library.book` (titre obligatoire, ISBN, nombre de pages, nombre d'exemplaires — défaut 1 —, date d'achat, champ `active`). Ajoutez un menu racine *Library* → *Books* qui ouvre une liste. Tous les utilisateurs internes ont tous les droits pour l'instant.

### Solution

```
library_mgmt/
├── __init__.py
├── __manifest__.py
├── models/__init__.py
├── models/library_book.py
├── security/ir.model.access.csv
└── views/library_book_views.xml, views/library_menus.xml
```

```python
# __manifest__.py
{
    'name': 'Library Management',
    'version': '19.0.1.0.0',
    'category': 'Services/Library',
    'summary': 'Books, members and loans',
    'license': 'LGPL-3',
    'depends': ['base', 'mail'],
    'data': [
        'security/ir.model.access.csv',
        'views/library_book_views.xml',
        'views/library_menus.xml',
    ],
    'application': True,
    'installable': True,
}
```

```python
# __init__.py
from . import models

# models/__init__.py
from . import library_book
```

```python
# models/library_book.py
from odoo import fields, models


class LibraryBook(models.Model):
    _name = 'library.book'
    _description = 'Library Book'
    _order = 'name'

    name = fields.Char(string='Title', required=True)
    isbn = fields.Char(string='ISBN')
    pages = fields.Integer()
    copies = fields.Integer(default=1)
    purchase_date = fields.Date()
    active = fields.Boolean(default=True)
```

```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_library_book_user,library.book.user,model_library_book,base.group_user,1,1,1,1
```

```xml
<!-- views/library_book_views.xml -->
<odoo>
    <record id="library_book_action" model="ir.actions.act_window">
        <field name="name">Books</field>
        <field name="res_model">library.book</field>
        <field name="view_mode">list,form</field>
    </record>
</odoo>
```

```xml
<!-- views/library_menus.xml -->
<odoo>
    <menuitem id="library_menu_root" name="Library" sequence="40"/>
    <menuitem id="library_menu_books" name="Books" parent="library_menu_root"
              action="library_book_action" sequence="10"/>
</odoo>
```

### Explications

- Sans vue XML explicite, Odoo **génère** des vues list/form par défaut : le module fonctionne déjà.
- `model_library_book` est l'external ID créé automatiquement pour le modèle.
- Le fichier d'actions est chargé **avant** les menus.
- Erreurs typiques : oublier `from . import library_book` (modèle inexistant) ; `version` sans préfixe `19.0`.

---

## Exercice 2 — Vues form, list, search

### Énoncé

Créez pour `library.book` : une vue liste (titre, ISBN, exemplaires, colonne date d'achat optionnelle), une vue formulaire avec titre en `<h1>`, deux groupes et un ruban « Archivé », et une vue de recherche (recherche par titre ou ISBN dans le même champ, filtre « Archivés », regroupement par année d'achat).

### Solution

```xml
<odoo>
    <record id="library_book_view_list" model="ir.ui.view">
        <field name="name">library.book.view.list</field>
        <field name="model">library.book</field>
        <field name="arch" type="xml">
            <list>
                <field name="name"/>
                <field name="isbn"/>
                <field name="copies" sum="Total copies"/>
                <field name="purchase_date" optional="hide"/>
            </list>
        </field>
    </record>

    <record id="library_book_view_form" model="ir.ui.view">
        <field name="name">library.book.view.form</field>
        <field name="model">library.book</field>
        <field name="arch" type="xml">
            <form>
                <sheet>
                    <widget name="web_ribbon" title="Archived" bg_color="text-bg-danger"
                            invisible="active"/>
                    <div class="oe_title">
                        <label for="name"/>
                        <h1><field name="name" placeholder="Book title"/></h1>
                    </div>
                    <group>
                        <group>
                            <field name="isbn"/>
                            <field name="pages"/>
                        </group>
                        <group>
                            <field name="copies"/>
                            <field name="purchase_date"/>
                            <field name="active" invisible="1"/>
                        </group>
                    </group>
                </sheet>
            </form>
        </field>
    </record>

    <record id="library_book_view_search" model="ir.ui.view">
        <field name="name">library.book.view.search</field>
        <field name="model">library.book</field>
        <field name="arch" type="xml">
            <search>
                <field name="name" string="Title or ISBN"
                       filter_domain="['|', ('name', 'ilike', self), ('isbn', 'ilike', self)]"/>
                <filter name="archived" string="Archived" domain="[('active', '=', False)]"/>
                <group>
                    <filter name="group_purchase_year" string="Purchase Year"
                            context="{'group_by': 'purchase_date:year'}"/>
                </group>
            </search>
        </field>
    </record>

    <record id="library_book_action" model="ir.actions.act_window">
        <field name="name">Books</field>
        <field name="res_model">library.book</field>
        <field name="view_mode">list,form</field>
        <field name="search_view_id" ref="library_book_view_search"/>
    </record>
</odoo>
```

### Explications

- `<list>` (et non `<tree>`) en 18+/19.
- `invisible="active"` : expression Python (pas d'`attrs`). Le champ `active` doit être présent dans la vue.
- Le filtre « Archivés » fonctionne car un domaine explicite sur `active` désactive le filtrage automatique `active_test`.
- `filter_domain` avec `self` = texte saisi.
- Les vues sont définies **avant** l'action qui référence la search view.

---

## Exercice 3 — Relations et séquence

### Énoncé

1. Créez `library.tag` (nom, couleur) et ajoutez au livre : `tag_ids` (Many2many), `author_ids` (Many2many vers `res.partner`, table nommée explicitement), `publisher_id` (Many2one restreint aux sociétés, suppression interdite si utilisé).
2. Créez `library.loan` : référence auto `LOAN/2026/00001`, livre, membre (`res.partner`), dates de début/échéance, état (`draft`, `ongoing`, `returned`, `cancelled`).
3. Ajoutez `loan_ids` (One2many) sur le livre et affichez-les dans un onglet.

### Solution

```python
# models/library_tag.py
class LibraryTag(models.Model):
    _name = 'library.tag'
    _description = 'Library Tag'

    name = fields.Char(required=True)
    color = fields.Integer()

    _name_uniq = models.Constraint('UNIQUE(name)', 'Tag name must be unique.')
```

```python
# models/library_book.py (ajouts)
    tag_ids = fields.Many2many('library.tag', string='Tags')
    author_ids = fields.Many2many(
        'res.partner', 'library_book_author_rel', 'book_id', 'partner_id', string='Authors')
    publisher_id = fields.Many2one(
        'res.partner', ondelete='restrict', domain="[('is_company', '=', True)]")
    loan_ids = fields.One2many('library.loan', 'book_id', string='Loans')
```

```python
# models/library_loan.py
from odoo import api, fields, models


class LibraryLoan(models.Model):
    _name = 'library.loan'
    _description = 'Book Loan'
    _order = 'date_start desc, id desc'
    _rec_name = 'reference'

    reference = fields.Char(readonly=True, copy=False, default='New')
    book_id = fields.Many2one('library.book', required=True, ondelete='restrict')
    member_id = fields.Many2one('res.partner', required=True)
    date_start = fields.Date(default=fields.Date.context_today, required=True)
    date_due = fields.Date()
    state = fields.Selection([
        ('draft', 'Draft'), ('ongoing', 'Ongoing'),
        ('returned', 'Returned'), ('cancelled', 'Cancelled'),
    ], default='draft', required=True, copy=False)

    @api.model_create_multi
    def create(self, vals_list):
        for vals in vals_list:
            if vals.get('reference', 'New') == 'New':
                vals['reference'] = self.env['ir.sequence'].next_by_code('library.loan') or 'New'
        return super().create(vals_list)
```

```xml
<!-- data/ir_sequence_data.xml -->
<odoo>
    <data noupdate="1">
        <record id="seq_library_loan" model="ir.sequence">
            <field name="name">Library Loan</field>
            <field name="code">library.loan</field>
            <field name="prefix">LOAN/%(year)s/</field>
            <field name="padding">5</field>
        </record>
    </data>
</odoo>
```

```csv
access_library_tag_user,library.tag.user,model_library_tag,base.group_user,1,1,1,1
access_library_loan_user,library.loan.user,model_library_loan,base.group_user,1,1,1,1
```

Onglet dans le formulaire du livre :

```xml
<notebook>
    <page string="Loans" name="loans">
        <field name="loan_ids" readonly="1">
            <list>
                <field name="reference"/>
                <field name="member_id"/>
                <field name="date_start"/>
                <field name="state" widget="badge"/>
            </list>
        </field>
    </page>
</notebook>
```

### Explications

- Nommer la table du Many2many vers `res.partner` évite une collision si un autre Many2many livre→partenaire est ajouté plus tard (ex. « lecteurs favoris »).
- `ondelete='restrict'` sur `book_id` : on ne peut pas supprimer un livre ayant des prêts (intégrité historique).
- `next_by_code` + `noupdate="1"` : la séquence n'est pas réinitialisée à l'update.
- Penser à ajouter le fichier de séquence et les nouveaux modèles au manifest et aux `__init__.py`.

---

## Exercice 4 — Champs calculés

### Énoncé

Sur `library.loan` :
1. `date_due` = début + 14 jours, mais **modifiable** par l'utilisateur, calculé aussi lors d'une création en Python.
2. `is_late` (non stocké) + possibilité de filtrer « En retard » dans la recherche.
3. `book_isbn` : ISBN du livre affiché dans le prêt.
4. Sur `library.book` : `available_copies` = exemplaires − prêts en cours, **stocké**.

### Solution

```python
from datetime import timedelta

class LibraryLoan(models.Model):
    _inherit = 'library.loan'

    date_due = fields.Date(compute='_compute_date_due', store=True, readonly=False, precompute=True)
    is_late = fields.Boolean(compute='_compute_is_late', search='_search_is_late')
    book_isbn = fields.Char(related='book_id.isbn')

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


class LibraryBook(models.Model):
    _inherit = 'library.book'

    available_copies = fields.Integer(compute='_compute_available_copies', store=True)

    @api.depends('copies', 'loan_ids.state')
    def _compute_available_copies(self):
        data = dict(self.env['library.loan']._read_group(
            [('book_id', 'in', self.ids), ('state', '=', 'ongoing')],
            ['book_id'], ['__count']))
        for book in self:
            book.available_copies = book.copies - data.get(book, 0)
```

```xml
<filter name="late" string="Late" domain="[('is_late', '=', True)]"/>
```

### Explications

- **Compute stocké `readonly=False`** plutôt qu'un onchange : la valeur est calculée en UI **et** en Python/import, et reste modifiable.
- `precompute=True` : calculé avant l'INSERT (évite un UPDATE).
- `is_late` **ne doit pas** être stocké : il dépend de la date du jour, qui change sans `write`.
- Pour filtrer sur un champ non stocké, il faut `search=`.
- `available_copies` dépend de `loan_ids.state` : à chaque changement d'état d'un prêt, l'ORM recalcule le livre concerné. Le `_read_group` évite de charger tous les prêts. Attention : sur un **nouveau** livre non encore enregistré, `self.ids` est vide, le résultat est `copies`, ce qui est correct.

---

## Exercice 5 — Contraintes

### Énoncé

1. L'ISBN est unique.
2. Le nombre d'exemplaires est ≥ 0.
3. La date d'échéance ne peut pas précéder la date de début.
4. Un ISBN, s'il est renseigné, doit contenir exactement 10 ou 13 chiffres (tirets autorisés).

### Solution

```python
import re
from odoo.exceptions import ValidationError


class LibraryBook(models.Model):
    _inherit = 'library.book'

    _isbn_uniq = models.Constraint('UNIQUE(isbn)', 'ISBN must be unique.')
    _copies_positive = models.Constraint('CHECK(copies >= 0)', 'Copies cannot be negative.')

    @api.constrains('isbn')
    def _check_isbn_format(self):
        for book in self:
            if book.isbn:
                digits = re.sub(r'[-\s]', '', book.isbn)
                if not digits.isdigit() or len(digits) not in (10, 13):
                    raise ValidationError(self.env._("Invalid ISBN: %s", book.isbn))


class LibraryLoan(models.Model):
    _inherit = 'library.loan'

    _dates_check = models.Constraint(
        'CHECK(date_due IS NULL OR date_due >= date_start)',
        'The due date must be after the start date.')
```

### Explications

- En **Odoo 19**, `_sql_constraints` est **ignoré** : utiliser `models.Constraint`. Le nom PostgreSQL devient `library_book_isbn_uniq`.
- `UNIQUE(isbn)` autorise plusieurs NULL (livres sans ISBN) : c'est le comportement souhaité ici.
- Règle de format = Python (SQL serait illisible). La règle d'ordre de dates = SQL (simple et garantie même en import SQL).
- Si la base contient déjà des doublons, l'ajout de la contrainte échoue (warning dans les logs) : nettoyer les données avant (script de migration).

---

## Exercice 6 — Workflow

### Énoncé

Ajoutez au prêt des boutons **Confirmer** (draft → ongoing, passe le livre en « emprunté »), **Retourner** (ongoing → returned, date de retour = aujourd'hui), **Annuler** (draft/ongoing → cancelled). Affichez une statusbar. Les champs livre et membre sont en lecture seule hors brouillon. Un prêt en cours ne peut pas être supprimé. Ajoutez le chatter avec suivi de l'état.

### Solution

```python
from odoo.exceptions import UserError


class LibraryLoan(models.Model):
    _name = 'library.loan'
    _inherit = ['library.loan', 'mail.thread', 'mail.activity.mixin']
    # NB : en pratique, mettez directement _inherit = ['mail.thread', 'mail.activity.mixin']
    # dans la définition initiale du modèle (voir 02 §17).

    date_returned = fields.Date(readonly=True, copy=False)
    state = fields.Selection(tracking=True)            # ajoute le tracking au champ existant

    def action_confirm(self):
        if any(loan.state != 'draft' for loan in self):
            raise UserError(self.env._("Only draft loans can be confirmed."))
        self.write({'state': 'ongoing'})
        self.book_id.write({'state': 'borrowed'})

    def action_return(self):
        if any(loan.state != 'ongoing' for loan in self):
            raise UserError(self.env._("Only ongoing loans can be returned."))
        self.write({'state': 'returned', 'date_returned': fields.Date.context_today(self)})
        self.book_id.write({'state': 'available'})

    def action_cancel(self):
        self.filtered(lambda l: l.state in ('draft', 'ongoing')).write({'state': 'cancelled'})

    @api.ondelete(at_uninstall=False)
    def _unlink_except_ongoing(self):
        if any(loan.state == 'ongoing' for loan in self):
            raise UserError(self.env._("You cannot delete an ongoing loan."))
```

(Le livre a besoin d'un champ `state` : `available` / `borrowed` / `lost`.)

```xml
<form>
    <header>
        <button name="action_confirm" type="object" string="Confirm" class="btn-primary"
                invisible="state != 'draft'"/>
        <button name="action_return" type="object" string="Return" class="btn-primary"
                invisible="state != 'ongoing'"/>
        <button name="action_cancel" type="object" string="Cancel"
                invisible="state not in ('draft', 'ongoing')"
                confirm="Cancel this loan?"/>
        <field name="state" widget="statusbar" statusbar_visible="draft,ongoing,returned"/>
    </header>
    <sheet>
        <div class="oe_title"><h1><field name="reference"/></h1></div>
        <group>
            <group>
                <field name="book_id" readonly="state != 'draft'"/>
                <field name="member_id" readonly="state != 'draft'"/>
            </group>
            <group>
                <field name="date_start" readonly="state != 'draft'"/>
                <field name="date_due"/>
                <field name="date_returned" invisible="state != 'returned'"/>
            </group>
        </group>
    </sheet>
    <chatter/>
</form>
```

### Explications

- Les méthodes contrôlent l'état **côté serveur** : masquer le bouton ne suffit pas (RPC possible).
- `self.book_id.write(...)` sur un recordset multiple : `mapped` implicite, une seule requête.
- `state = fields.Selection(tracking=True)` dans une extension : on peut **redéfinir les attributs** d'un champ existant en le redéclarant avec seulement les attributs à modifier.
- `@api.ondelete(at_uninstall=False)` plutôt que surcharger `unlink`.
- Dépendance `mail` obligatoire.

---

## Exercice 7 — Étendre `res.partner`

### Énoncé

Ajoutez aux contacts : case « Membre de la bibliothèque », numéro de carte (unique, obligatoire si membre, visible seulement si membre), un smart button « Prêts » (compteur) ouvrant la liste filtrée des prêts du membre avec le membre prérempli. Le Many2one `member_id` des prêts ne propose que les membres.

### Solution

Code Python : voir **05 §2.1** (modèle `ResPartner` complet avec `_read_group`).

```python
# library_loan.py
member_id = fields.Many2one('res.partner', required=True,
                            domain="[('is_library_member', '=', True)]")
```

```xml
<record id="res_partner_view_form_inherit_library" model="ir.ui.view">
    <field name="name">res.partner.view.form.inherit.library</field>
    <field name="model">res.partner</field>
    <field name="inherit_id" ref="base.view_partner_form"/>
    <field name="arch" type="xml">
        <div name="button_box" position="inside">
            <button name="action_view_library_loans" type="object" class="oe_stat_button"
                    icon="fa-book" invisible="not is_library_member">
                <field name="loan_count" widget="statinfo" string="Loans"/>
            </button>
        </div>
        <xpath expr="//field[@name='category_id']" position="after">
            <field name="is_library_member"/>
            <field name="library_card_number"
                   invisible="not is_library_member" required="is_library_member"/>
        </xpath>
    </field>
</record>
```

Contrainte « obligatoire si membre » aussi côté serveur :

```python
@api.constrains('is_library_member', 'library_card_number')
def _check_card_number(self):
    for partner in self:
        if partner.is_library_member and not partner.library_card_number:
            raise ValidationError(self.env._("A library member needs a card number."))
```

### Explications

- `_inherit = 'res.partner'` sans `_name` : extension in-place.
- `required="is_library_member"` dans la vue = confort UI ; la contrainte Python garantit la règle en import/API.
- Le compteur utilise `_read_group` : **pas** de `len(partner.loan_ids)` (charge tous les prêts).
- L'action renvoyée met `default_member_id` dans le contexte : un prêt créé depuis cette liste a le membre prérempli.
- Le XPath cible `category_id` (étiquettes) : vérifiez que ce champ existe bien dans la vue 19 (*Modifier la vue* en mode debug) avant de l'utiliser.

---

## Exercice 8 — Sécurité

### Énoncé

Deux groupes **Library / User** et **Library / Administrator** (Odoo 19). Les users lisent les livres et tags, créent/modifient des prêts mais ne voient **que les prêts dont ils sont le bibliothécaire** (`user_id`), et ne suppriment rien. Les administrateurs ont tous les droits et voient tout. Le champ « prix d'achat » du livre n'est visible que par les administrateurs. Isolation multi-société sur les prêts.

### Solution

`security/library_security.xml` : voir **04 §2.3** (catégorie, `res.groups.privilege`, deux groupes avec `implied_ids`) et **04 §5.2** (règles `own loans`, `all loans` pour les managers, règle globale société).

```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_library_book_user,library.book.user,model_library_book,group_library_user,1,0,0,0
access_library_book_manager,library.book.manager,model_library_book,group_library_manager,1,1,1,1
access_library_tag_user,library.tag.user,model_library_tag,group_library_user,1,0,0,0
access_library_tag_manager,library.tag.manager,model_library_tag,group_library_manager,1,1,1,1
access_library_loan_user,library.loan.user,model_library_loan,group_library_user,1,1,1,0
access_library_loan_manager,library.loan.manager,model_library_loan,group_library_manager,1,1,1,1
```

```python
purchase_price = fields.Monetary(groups='library_mgmt.group_library_manager')
user_id = fields.Many2one('res.users', default=lambda self: self.env.user)   # sur library.loan
```

Menus :

```xml
<menuitem id="library_menu_root" name="Library" groups="group_library_user"/>
<menuitem id="library_menu_config" name="Configuration" parent="library_menu_root"
          groups="group_library_manager"/>
```

Manifest : `security/library_security.xml` **avant** `security/ir.model.access.csv`.

### Explications

- Odoo 19 : `privilege_id` (et non `category_id`) sur `res.groups`, `user_ids` (et non `users`).
- La règle manager `[(1, '=', 1)]` est indispensable : les règles de groupe sont combinées en **OR**, et le manager est aussi user (implied).
- La règle société est **globale** (AND) : même un manager ne voit pas les autres sociétés non sélectionnées.
- `groups=` sur le champ Python est une vraie protection ; sur la vue, ce ne serait qu'un masquage.
- Testez en vous connectant avec un utilisateur **non admin** (l'admin a souvent des droits qui masquent les erreurs).

---

## Exercice 9 — Wizard

### Énoncé

Depuis la liste des prêts, l'utilisateur sélectionne plusieurs prêts → *Actions → Return Loans* → popup demandant la date de retour, l'état du livre (bon/abîmé/perdu) et une remarque. Valider retourne les prêts en cours, met le livre en « perdu » si perdu, poste la remarque dans le chatter de chaque prêt.

### Solution

Voir **05 §6** (code Python du `TransientModel`, vue, action avec `binding_model_id`). Ajouter :

```csv
access_library_loan_return_wizard,library.loan.return.wizard,model_library_loan_return_wizard,group_library_user,1,1,1,1
```

```python
# wizard/__init__.py
from . import loan_return_wizard
# __init__.py du module
from . import models, wizard
```

### Explications

- `binding_model_id` + `binding_view_types="list,form"` : l'action apparaît dans le menu ⚙ Actions.
- `default_get` lit `active_ids` du contexte et remplit `loan_ids` avec `Command.set`.
- Les prêts non « en cours » sont **filtrés**, pas rejetés : comportement tolérant documenté ; ou lever une `UserError` si on préfère être strict — à valider avec le métier.
- La remarque est postée via `message_post` : chaque prêt a son historique.
- Sans ACL sur le wizard → `AccessError` à l'ouverture (erreur très fréquente).

---

## Exercice 10 — Cron et mail

### Énoncé

Chaque jour, envoyer un e-mail de relance aux membres dont un prêt est en retard, une seule fois par prêt. Le traitement doit supporter des dizaines de milliers de prêts.

### Solution

```python
reminder_sent = fields.Boolean(copy=False)     # sur library.loan
```

Template de mail : **05 §12.3**. Cron XML et méthode avec `_commit_progress` : **05 §8.1–8.2**.

Remise à zéro du drapeau quand le prêt est prolongé :

```python
def write(self, vals):
    if 'date_due' in vals:
        vals['reminder_sent'] = False
    return super().write(vals)
```

### Explications

- **Idempotence** : le drapeau `reminder_sent` empêche les doublons si le cron est relancé.
- **Lots** : `limit=batch_size` + `_commit_progress()` → chaque lot est committé ; si le temps alloué est dépassé, le cron s'arrête proprement et le planificateur le relance rapidement.
- `send_mail(force_send=False)` (défaut) met l'e-mail en file : l'envoi SMTP se fait par le cron de la file mail, hors de notre transaction.
- `noupdate="1"` pour le cron et le template.
- En Odoo 19 : pas de `numbercall`/`doall`.

---

## Exercice 11 — Rapport QWeb

### Énoncé

Ajoutez une impression « Reçu de prêt » (PDF) depuis le formulaire et la liste des prêts : référence, membre avec adresse, livre, dates, pénalité éventuelle, mention « EN RETARD » en rouge. Nom du fichier : `Loan - LOAN/2026/00001.pdf`.

### Solution

Voir **05 §10.1–10.2** (`ir.actions.report` + template). Ajouter les deux fichiers au manifest (`report/library_loan_report.xml`, `report/library_loan_templates.xml`).

### Explications

- `report_name` doit être égal à `<module>.<id du template>`.
- `binding_model_id` + `binding_type="report"` → menu **Imprimer**.
- `docs` = recordset des records sélectionnés, fourni automatiquement (sans modèle `report.*` personnalisé).
- `t-field` formate selon le type (date dans la langue de l'utilisateur, monnaie).
- `web.external_layout` ajoute l'en-tête/pied de la société.
- Si le PDF n'a pas de style : vérifier wkhtmltopdf et le paramètre système `web.base.url` (ou `report.url`).

---

## Exercice 12 — Controllers

### Énoncé

1. Page publique `/library/books` listant les livres disponibles (titre, auteurs), avec recherche.
2. Route JSON `/library/book/availability` (utilisateurs connectés) renvoyant la disponibilité d'un livre.
3. Expliquez pourquoi `sudo()` est acceptable dans le 1 mais pas dans le 2.

### Solution

Code : **05 §11.1**. Template de page :

```xml
<template id="books_page" name="Library Catalog">
    <t t-call="web.layout">          <!-- ou website.layout si le module website est installé -->
        <div class="container py-4">
            <h1>Catalog</h1>
            <form method="get" class="mb-3">
                <input type="text" name="search" t-att-value="search" class="form-control"
                       placeholder="Search a title…"/>
            </form>
            <ul class="list-group">
                <li t-foreach="books" t-as="book" class="list-group-item">
                    <strong t-out="book.name"/>
                    <span class="text-muted" t-out="', '.join(book.author_ids.mapped('name'))"/>
                </li>
            </ul>
        </div>
    </t>
</template>
```

### Explications

- (1) Le catalogue est **volontairement public** : `sudo()` est utilisé avec un **domaine contrôlé par le code**, une **limite**, et seuls des champs non sensibles sont affichés. Alternative plus propre : ACL `perm_read` pour `base.group_public` + record rule publique ; alors pas besoin de `sudo()`.
- (2) L'id vient du client : on travaille **sans sudo**, avec `exists()` et `check_access('read')` → un utilisateur ne peut pas interroger un livre qu'il n'a pas le droit de voir (IDOR).
- `type='jsonrpc'` en Odoo 19 (`'json'` renommé).
- `t-out` échappe le contenu (protection XSS).
- `website=True` nécessite le module `website` dans `depends` ; sinon utiliser `web.layout` et ne pas mettre `website=True`.

---

## Exercice 13 — Tests unitaires

### Énoncé

Écrivez des tests couvrant : séquence, calcul de l'échéance, confirmation (état du livre), double confirmation interdite, contrainte d'exemplaires, pénalité, suppression interdite, droits (un user ne crée pas de livre, ne voit pas les prêts des autres), wizard de retour.

### Solution

Voir **06 §3** (fichiers `common.py`, `test_library_loan.py`, `test_security.py`) et **06 §4** (test du wizard avec `Form`).

```bash
./odoo-bin -c odoo.conf -d test_lib -i library_mgmt --test-tags /library_mgmt --stop-after-init
```

### Explications

- `TransactionCase` + données dans `setUpClass` (créées une fois) ; chaque test est rollbacké.
- `@tagged('post_install', '-at_install')` : les tests tournent quand tout est installé.
- Utilisateur de test créé avec `group_ids` (Odoo 19).
- `assertRaises` crée un savepoint : le test peut continuer après l'exception.
- `tracking_disable` dans le contexte accélère les tests (pas de messages chatter).

---

## Exercice 14 — Optimisation

### Énoncé

Ce code est lent sur 20 000 membres. Expliquez pourquoi et corrigez.

```python
class ResPartner(models.Model):
    _inherit = 'res.partner'

    late_loan_count = fields.Integer(compute='_compute_late_loan_count')

    def _compute_late_loan_count(self):
        for partner in self:
            loans = self.env['library.loan'].search([('member_id', '=', partner.id)])
            count = 0
            for loan in loans:
                if loan.sudo().is_late:
                    count += 1
            partner.late_loan_count = count
```

### Solution

Problèmes :

1. Un `search` **par partenaire** → N requêtes.
2. Charge **tous** les prêts pour ne compter que les retards.
3. `loan.sudo()` dans la boucle → nouvel environnement à chaque itération, **prefetch cassé** (1 requête par prêt).
4. Pas de `@api.depends` (valeur non invalidée correctement).
5. `is_late` calculé en Python alors que la condition est exprimable en SQL.

```python
@api.depends('loan_ids.state', 'loan_ids.date_due')
def _compute_late_loan_count(self):
    today = fields.Date.context_today(self)
    counts = dict(self.env['library.loan']._read_group(
        [('member_id', 'in', self.ids), ('state', '=', 'ongoing'), ('date_due', '<', today)],
        ['member_id'], ['__count'],
    ))
    for partner in self:
        partner.late_loan_count = counts.get(partner, 0)
```

### Explications

- **Une seule requête** `SELECT member_id, count(*) … GROUP BY member_id`, quel que soit le nombre de partenaires.
- La condition de retard est traduite en domaine SQL (indexer `date_due` et `state` si la table est grande).
- Pas de `sudo()` : si l'utilisateur ne voit pas certains prêts (record rules), le compteur reflète ce qu'il a le droit de voir. Si le métier exige un total global, faire **un seul** `sudo()` sur le modèle avant le `_read_group`, pas dans une boucle.
- Vérifier le gain avec `--log-handler=odoo.sql_db:DEBUG` ou `assertQueryCount`.

---

## Exercice 15 — Module pont avec la vente

### Énoncé

Quand `library_mgmt` **et** `sale` sont installés, on veut :
1. un champ « Adhésion bibliothèque » (booléen) sur la ligne de produit (`product.template`) ;
2. à la confirmation d'une commande contenant un tel produit, le client devient automatiquement membre et reçoit un numéro de carte de séquence `CARD-00001` ;
3. le tout sans rendre `sale` obligatoire pour `library_mgmt`.

### Solution

```python
# library_sale/__manifest__.py
{
    'name': 'Library - Sales',
    'version': '19.0.1.0.0',
    'license': 'LGPL-3',
    'depends': ['library_mgmt', 'sale'],
    'auto_install': True,
    'data': [
        'data/ir_sequence_data.xml',
        'views/product_template_views.xml',
    ],
}
```

```python
# library_sale/models/product_template.py
class ProductTemplate(models.Model):
    _inherit = 'product.template'

    is_library_membership = fields.Boolean(string='Library Membership')
```

```python
# library_sale/models/sale_order.py
class SaleOrder(models.Model):
    _inherit = 'sale.order'

    def action_confirm(self):
        res = super().action_confirm()
        membership_orders = self.filtered(
            lambda o: any(o.order_line.product_id.mapped('is_library_membership')))
        partners = membership_orders.partner_id.filtered(lambda p: not p.is_library_member)
        for partner in partners:
            partner.write({
                'is_library_member': True,
                'library_card_number': self.env['ir.sequence'].next_by_code('library.card'),
            })
        return res
```

```xml
<!-- data/ir_sequence_data.xml -->
<odoo>
    <data noupdate="1">
        <record id="seq_library_card" model="ir.sequence">
            <field name="name">Library Card</field>
            <field name="code">library.card</field>
            <field name="prefix">CARD-</field>
            <field name="padding">5</field>
        </record>
    </data>
</odoo>
```

```xml
<!-- views/product_template_views.xml -->
<odoo>
    <record id="product_template_form_view_inherit_library" model="ir.ui.view">
        <field name="name">product.template.form.inherit.library</field>
        <field name="model">product.template</field>
        <field name="inherit_id" ref="product.product_template_form_view"/>
        <field name="arch" type="xml">
            <xpath expr="//field[@name='categ_id']" position="after">
                <field name="is_library_membership"/>
            </xpath>
        </field>
    </record>
</odoo>
```

### Explications

- **Module pont** `auto_install: True` : installé automatiquement dès que les deux modules sont présents ; `library_mgmt` reste indépendant de la vente.
- On **appelle `super()` d'abord** : si la confirmation standard échoue, aucun membre n'est créé (et de toute façon la transaction est annulée en cas d'erreur).
- `o.order_line.product_id.mapped('is_library_membership')` : `product_id` est un `product.product` ; le champ défini sur le template est accessible via la délégation `_inherits` de `product.product` vers `product.template`.
- `self.filtered(...)` puis `partner_id` dédoublonné : un client avec deux commandes ne reçoit qu'une carte.
- `partner_id` peut être une adresse de livraison/contact enfant : selon le besoin, utiliser `commercial_partner_id`. À confirmer avec le métier — c'est le genre de question à poser en entretien.

---

### Pour aller plus loin

- Tutoriel officiel « Server Framework 101 » (module Real Estate) : refaites-le en entier en Odoo 19, c'est le référentiel attendu en entretien. https://www.odoo.com/documentation/19.0/developer/tutorials/server_framework_101.html
- Tutoriel « Discover the Web Framework » (OWL) si le poste inclut du front-end : https://www.odoo.com/documentation/19.0/developer/tutorials/discover_js_framework.html

# 05 — Développement avancé (Odoo 19)

> **Objectif** : savoir étendre proprement les modules standards et utiliser les briques techniques qu'on retrouve dans tout projet client : wizards, séquences, crons, rapports PDF, controllers, chatter, import/export.

## Table des matières

1. [Héritage des modèles standards : méthodologie](#1-héritage-des-modèles-standards)
2. [Extension de `res.partner` (cas complet)](#2-extension-de-respartner)
3. [Extension des vues existantes](#3-extension-des-vues-existantes)
4. [Surcharger une méthode standard (`super()`)](#4-surcharger-une-méthode-standard)
5. [Inheritance et modularité](#5-inheritance-et-modularité)
6. [Wizards et TransientModel](#6-wizards-et-transientmodel)
7. [Séquences avec `ir.sequence`](#7-séquences-avec-irsequence)
8. [Scheduled Actions et `ir.cron`](#8-scheduled-actions-et-ircron)
9. [Server actions](#9-server-actions)
10. [QWeb Reports](#10-qweb-reports)
11. [Controllers et HTTP routes](#11-controllers-et-http-routes)
12. [Notifications et `mail.thread`](#12-notifications-et-mailthread)
13. [Gestion des dépendances entre modules](#13-gestion-des-dépendances)
14. [Import/export et données XML/CSV](#14-importexport-et-données-xmlcsv)
15. [Scripts de migration](#15-scripts-de-migration)
16. [Questions d'entretien](#16-questions-dentretien)

---

## 1. Héritage des modèles standards

Méthode professionnelle quand un client demande « ajoutez X dans les ventes » :

1. **Trouver le modèle et la vue** : mode debug → *Voir les métadonnées* / *Modifier la vue*, ou chercher dans le code (`grep -rn "_name = 'sale.order'" addons/sale`).
2. **Créer un module dédié** (`sale_custom_x`) avec `depends: ['sale']` — jamais de modification du code standard.
3. **Étendre le modèle** (`_inherit = 'sale.order'`) : champs, méthodes.
4. **Étendre la vue** (`inherit_id`) avec des XPath robustes (sur `name` plutôt que sur position).
5. **Surcharger les méthodes** en appelant **toujours** `super()`.
6. **Tester** + vérifier la mise à jour (`-u`) et la désinstallation.

---

## 2. Extension de `res.partner`

### 2.1 Modèle

```python
# library_mgmt/models/res_partner.py
from odoo import api, fields, models


class ResPartner(models.Model):
    _inherit = 'res.partner'           # extension in-place : pas de _name

    is_library_member = fields.Boolean(string='Library Member', tracking=True)
    library_card_number = fields.Char(copy=False, index=True)
    loan_ids = fields.One2many('library.loan', 'member_id', string='Loans')
    loan_count = fields.Integer(compute='_compute_loan_count')
    ongoing_loan_count = fields.Integer(compute='_compute_loan_count')

    _library_card_uniq = models.Constraint(
        'UNIQUE(library_card_number)',
        'This library card number is already used.',
    )

    @api.depends('loan_ids.state')
    def _compute_loan_count(self):
        # Une seule requête GROUP BY pour tous les partenaires (pas de N+1)
        data = self.env['library.loan']._read_group(
            [('member_id', 'in', self.ids)],
            groupby=['member_id', 'state'],
            aggregates=['__count'],
        )
        totals, ongoing = {}, {}
        for member, state, count in data:
            totals[member.id] = totals.get(member.id, 0) + count
            if state == 'ongoing':
                ongoing[member.id] = count
        for partner in self:
            partner.loan_count = totals.get(partner.id, 0)
            partner.ongoing_loan_count = ongoing.get(partner.id, 0)

    def action_view_library_loans(self):
        self.ensure_one()
        action = self.env['ir.actions.act_window']._for_xml_id('library_mgmt.library_loan_action')
        action['domain'] = [('member_id', '=', self.id)]
        action['context'] = {'default_member_id': self.id}
        return action
```

**Pourquoi `_read_group` ?** Si on écrivait `len(partner.loan_ids)` dans la boucle, l'ORM chargerait **tous** les prêts de tous les partenaires (potentiellement des milliers de lignes) ; `_read_group` ne renvoie que les compteurs.

> Note : sur un `NewId` (formulaire en création), `self.ids` ne contient pas l'enregistrement : la valeur sera 0, ce qui est correct.

### 2.2 Vue (voir aussi 03 §15)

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
            <field name="library_card_number" invisible="not is_library_member"
                   required="is_library_member"/>
        </xpath>
    </field>
</record>

<!-- Ajouter le filtre "Membres" dans la recherche des contacts -->
<record id="res_partner_view_search_inherit_library" model="ir.ui.view">
    <field name="name">res.partner.view.search.inherit.library</field>
    <field name="model">res.partner</field>
    <field name="inherit_id" ref="base.view_res_partner_filter"/>
    <field name="arch" type="xml">
        <filter name="type_company" position="after">
            <filter name="library_members" string="Library Members"
                    domain="[('is_library_member', '=', True)]"/>
        </filter>
    </field>
</record>
```

> Les noms d'éléments XPath (`category_id`, `type_company`…) dépendent de la version : **toujours vérifier l'arch de la vue en 19** avant d'écrire un XPath.

---

## 3. Extension des vues existantes

Récapitulatif des techniques (détails en 03) :

| Besoin | Technique |
|---|---|
| Ajouter un champ | `<field name="x" position="after">` |
| Ajouter un onglet | `<xpath expr="//notebook" position="inside">` |
| Masquer un élément standard | `position="attributes"` + `<attribute name="invisible">1</attribute>` |
| Rendre obligatoire | `<attribute name="required">True</attribute>` |
| Ajouter une colonne à une liste | vue héritée de la vue liste |
| Ajouter un bouton au header | `<xpath expr="//header" position="inside">` |
| Vue spécifique pour une action | `mode="primary"` + `view_id` dans l'action |

---

## 4. Surcharger une méthode standard

```python
class SaleOrder(models.Model):
    _inherit = 'sale.order'

    def action_confirm(self):
        # 1. Contrôles AVANT
        for order in self:
            if order.partner_id.is_library_member and not order.partner_id.library_card_number:
                raise UserError(self.env._("Library members need a card number."))
        # 2. Appel du standard
        res = super().action_confirm()
        # 3. Traitement APRÈS
        self.filtered(lambda o: o.partner_id.is_library_member)._create_library_welcome_activity()
        return res                       # 4. Toujours retourner le résultat de super()
```

Règles :

- **Toujours** appeler `super()` (sauf intention explicite de remplacer, très rare et documentée).
- **Toujours** renvoyer sa valeur de retour (beaucoup de méthodes standard retournent une action).
- Garder la **même signature** (`*args, **kwargs` si incertain).
- Si on surcharge une méthode privée `_prepare_invoice_values`, c'est un point d'extension prévu : enrichir le dict renvoyé.

```python
def _prepare_invoice(self):
    vals = super()._prepare_invoice()
    vals['narration'] = self.env._("Library member card: %s", self.partner_id.library_card_number or '-')
    return vals
```

Les méthodes `_prepare_*`, `_get_*`, `_compute_*` sont les **hooks** idéaux : surcharge ciblée, peu de risques.

---

## 5. Inheritance et modularité

### 5.1 Ordre de résolution (MRO)

```
Modules installés (ordre des dépendances) : base → mail → sale → library_mgmt → library_sale

sale.order final = library_sale.SaleOrder → library_mgmt.SaleOrder → sale.SaleOrder → mail mixins → base
                    (super() remonte dans cet ordre)
```

Deux modules sans relation de dépendance qui surchargent la même méthode : l'ordre entre eux n'est **pas garanti** (dépend de l'ordre de chargement) → chaque surcharge doit fonctionner indépendamment et appeler `super()`.

### 5.2 Principes de conception

- **Un module = une fonctionnalité cohérente**, avec des dépendances minimales.
- Séparer le cœur (`library_mgmt`) des intégrations (`library_sale`, `library_website`) via des modules pont `auto_install`.
- Exposer des **points d'extension** dans son propre code : méthodes `_prepare_*`, `_get_*` plutôt que de grosses méthodes monolithiques.
- Utiliser des **mixins** (`AbstractModel`) pour partager un comportement entre modèles.

```python
class LibraryLoan(models.Model):
    _inherit = 'library.loan'

    def action_return(self):
        for loan in self:
            vals = loan._prepare_return_values()     # point d'extension
            loan.write(vals)
        self.book_id.write({'state': 'available'})
        return True

    def _prepare_return_values(self):
        return {'state': 'returned', 'date_returned': fields.Date.context_today(self)}
```

---

## 6. Wizards et TransientModel

### 6.1 Cas : retour groupé de prêts avec état du livre

```python
# library_mgmt/wizard/loan_return_wizard.py
from odoo import api, fields, models
from odoo.exceptions import UserError


class LibraryLoanReturnWizard(models.TransientModel):
    _name = 'library.loan.return.wizard'
    _description = 'Return Loans Wizard'

    loan_ids = fields.Many2many('library.loan', string='Loans')
    return_date = fields.Date(default=fields.Date.context_today, required=True)
    condition = fields.Selection(
        [('good', 'Good'), ('damaged', 'Damaged'), ('lost', 'Lost')],
        default='good', required=True)
    note = fields.Text()

    @api.model
    def default_get(self, fields_list):
        res = super().default_get(fields_list)
        # Records sélectionnés dans la liste (ou le formulaire)
        if self.env.context.get('active_model') == 'library.loan':
            active_ids = self.env.context.get('active_ids', [])
            res['loan_ids'] = [fields.Command.set(active_ids)]
        return res

    def action_apply(self):
        self.ensure_one()
        loans = self.loan_ids.filtered(lambda l: l.state == 'ongoing')
        if not loans:
            raise UserError(self.env._("No ongoing loan selected."))
        loans.write({'state': 'returned', 'date_returned': self.return_date})
        book_state = 'lost' if self.condition == 'lost' else 'available'
        loans.book_id.write({'state': book_state})
        if self.note:
            for loan in loans:
                loan.message_post(body=self.note)
        return {'type': 'ir.actions.act_window_close'}
```

### 6.2 Vue et action

```xml
<record id="library_loan_return_wizard_view_form" model="ir.ui.view">
    <field name="name">library.loan.return.wizard.view.form</field>
    <field name="model">library.loan.return.wizard</field>
    <field name="arch" type="xml">
        <form string="Return Loans">
            <group>
                <field name="return_date"/>
                <field name="condition" widget="radio"/>
                <field name="note" placeholder="Remarks about the returned books…"/>
            </group>
            <field name="loan_ids" readonly="1">
                <list>
                    <field name="reference"/>
                    <field name="book_id"/>
                    <field name="member_id"/>
                    <field name="state"/>
                </list>
            </field>
            <footer>
                <button name="action_apply" type="object" string="Confirm Return"
                        class="btn-primary" data-hotkey="q"/>
                <button string="Cancel" special="cancel" data-hotkey="x"/>
            </footer>
        </form>
    </field>
</record>

<record id="library_loan_return_wizard_action" model="ir.actions.act_window">
    <field name="name">Return Loans</field>
    <field name="res_model">library.loan.return.wizard</field>
    <field name="view_mode">form</field>
    <field name="target">new</field>
    <!-- Apparaît dans le menu "Actions" de la liste et du formulaire des prêts -->
    <field name="binding_model_id" ref="model_library_loan"/>
    <field name="binding_view_types">list,form</field>
</record>
```

### 6.3 Points clés

- `target="new"` → popup.
- `active_model`, `active_id`, `active_ids` sont dans le contexte quand le wizard est lancé depuis une action liée ou un bouton `type="action"`.
- Le wizard **doit** avoir une ACL.
- Retourner `{'type': 'ir.actions.act_window_close'}` ferme la popup ; on peut aussi retourner une autre action (ex. ouvrir les records créés).
- `special="cancel"` ferme sans appeler le serveur.

---

## 7. Séquences avec `ir.sequence`

```xml
<odoo>
    <data noupdate="1">
        <record id="seq_library_loan" model="ir.sequence">
            <field name="name">Library Loan</field>
            <field name="code">library.loan</field>
            <field name="prefix">LOAN/%(year)s/</field>
            <field name="padding">5</field>
            <field name="number_next">1</field>
            <field name="number_increment">1</field>
            <field name="company_id" eval="False"/>
            <field name="implementation">standard</field>
        </record>
    </data>
</odoo>
```

```python
@api.model_create_multi
def create(self, vals_list):
    for vals in vals_list:
        if vals.get('reference', 'New') == 'New':
            vals['reference'] = self.env['ir.sequence'].next_by_code('library.loan') or 'New'
    return super().create(vals_list)
```

| Élément | Détail |
|---|---|
| `code` | Clé utilisée par `next_by_code` |
| `prefix`/`suffix` | Supportent `%(year)s`, `%(month)s`, `%(day)s`, `%(y)s`, `%(doy)s`, `%(range_year)s`… |
| `padding` | Nombre de chiffres (00001) |
| `implementation` | `standard` : séquence PostgreSQL (rapide, **peut avoir des trous** si rollback) ; `no_gap` : verrouillage de ligne, **sans trou** mais sérialise les transactions (comptabilité) |
| `use_date_range` | Numérotation qui redémarre par période |
| `company_id` | Séquence par société ; `next_by_code` prend la séquence de `env.company` ou sans société |

Pièges : `noupdate="1"` est indispensable (sinon le compteur peut être réinitialisé au `-u`) ; `next_by_code` vérifie que l'utilisateur peut **lire** `ir.sequence` (les utilisateurs internes y ont accès, pas les utilisateurs portail/public : dans un controller public, appeler `next_by_code` en `sudo()`) ; si aucun `code` ne correspond, la méthode renvoie `False` → d'où le `or 'New'`.

---

## 8. Scheduled Actions et `ir.cron`

### 8.1 Déclaration XML (Odoo 19)

```xml
<odoo>
    <data noupdate="1">
        <record id="ir_cron_library_late_reminder" model="ir.cron">
            <field name="name">Library: send late loan reminders</field>
            <field name="model_id" ref="model_library_loan"/>
            <field name="state">code</field>
            <field name="code">model._cron_send_late_reminders()</field>
            <field name="interval_number">1</field>
            <field name="interval_type">days</field>
            <field name="nextcall" eval="(DateTime.now() + timedelta(days=1)).strftime('%Y-%m-%d 06:00:00')"/>
            <field name="user_id" ref="base.user_root"/>
            <field name="active" eval="True"/>
        </record>
    </data>
</odoo>
```

- `ir.cron` hérite de `ir.actions.server` : `state="code"` + `code` exécuté avec `model` = recordset vide du modèle.
- `interval_type` : `minutes`, `hours`, `days`, `weeks`, `months`.
- `numbercall` et `doall` **n'existent plus** (supprimés en 18) : un cron tourne indéfiniment tant qu'il est actif.
- `nextcall` est en **UTC**.

### 8.2 Méthode avec traitement par lots (API de progression 18.3+/19)

Odoo 19 fournit `ir.cron._commit_progress()` : il **commit** le travail déjà fait, enregistre la progression (« X traités, Y restants ») et indique au planificateur qu'il faut relancer rapidement le cron s'il reste du travail. Le cron n'a plus à gérer lui-même `cr.commit()`.

```python
import logging
_logger = logging.getLogger(__name__)

class LibraryLoan(models.Model):
    _inherit = 'library.loan'

    def _cron_send_late_reminders(self, batch_size=200):
        late_loans = self.search(
            [('state', '=', 'ongoing'), ('date_due', '<', fields.Date.today()),
             ('reminder_sent', '=', False)],
            limit=batch_size,
        )
        # Annonce le volume à traiter dans ce passage
        self.env['ir.cron']._commit_progress(remaining=len(late_loans))
        template = self.env.ref('library_mgmt.mail_template_late_loan')
        for loan in late_loans:
            try:
                template.send_mail(loan.id)
                loan.reminder_sent = True
            except Exception:
                _logger.exception("Reminder failed for loan %s", loan.reference)
            # Commit + progression ; renvoie 0/False si le temps alloué est écoulé
            if not self.env['ir.cron']._commit_progress(1):
                break
```

> Vérifiez la signature exacte de `_commit_progress` dans `odoo/addons/base/models/ir_cron.py` de votre version (paramètres `processed`, `remaining`, `deactivate`). En dehors d'un cron (appel manuel), la méthode ne commit pas.

### 8.3 Bonnes pratiques

- Méthode **idempotente** (rejouable sans effet double) : drapeau `reminder_sent`, état…
- Traiter par **lots** (`limit`), ne jamais charger des centaines de milliers de records d'un coup.
- Une erreur non gérée **rollback** le lot en cours ; le cron réessaiera au prochain passage. Après plusieurs échecs consécutifs, Odoo peut désactiver le cron.
- Déclencher un cron immédiatement depuis le code : `self.env.ref('module.cron_id')._trigger()` (ou `_trigger(at=datetime)`).
- Les crons s'exécutent dans des workers dédiés (`max_cron_threads`) avec leurs propres limites de temps (`limit_time_real_cron`).

---

## 9. Server actions

```xml
<record id="action_server_mark_members" model="ir.actions.server">
    <field name="name">Mark as Library Member</field>
    <field name="model_id" ref="base.model_res_partner"/>
    <field name="binding_model_id" ref="base.model_res_partner"/>
    <field name="binding_view_types">list</field>
    <field name="state">code</field>
    <field name="code">records.write({'is_library_member': True})</field>
</record>
```

Variables dans `code` : `env`, `model`, `record`, `records`, `log`, `UserError`, `Command`, `datetime`, `time`… (évalué via `safe_eval` : pas d'`import`). On préfère appeler une méthode Python du modèle (testable) plutôt que d'écrire beaucoup de code dans le XML.

---

## 10. QWeb Reports

### 10.1 Action de rapport

```xml
<record id="action_report_library_loan" model="ir.actions.report">
    <field name="name">Loan Receipt</field>
    <field name="model">library.loan</field>
    <field name="report_type">qweb-pdf</field>             <!-- ou qweb-html, qweb-text -->
    <field name="report_name">library_mgmt.report_library_loan</field>   <!-- = id du template -->
    <field name="report_file">library_mgmt.report_library_loan</field>
    <field name="print_report_name">'Loan - %s' % object.reference</field>
    <field name="binding_model_id" ref="model_library_loan"/>  <!-- menu Imprimer -->
    <field name="binding_type">report</field>
</record>
```

### 10.2 Template QWeb

```xml
<template id="report_library_loan">
    <t t-call="web.html_container">
        <t t-foreach="docs" t-as="loan">
            <t t-call="web.external_layout">          <!-- en-tête/pied société -->
                <div class="page">
                    <h2>Loan <span t-field="loan.reference"/></h2>
                    <div class="row mt-4">
                        <div class="col-6">
                            <strong>Member:</strong>
                            <div t-field="loan.member_id"
                                 t-options='{"widget": "contact", "fields": ["address", "name", "phone"], "no_marker": True}'/>
                        </div>
                        <div class="col-6">
                            <strong>Start:</strong> <span t-field="loan.date_start"/><br/>
                            <strong>Due:</strong> <span t-field="loan.date_due"/>
                        </div>
                    </div>
                    <table class="table table-sm mt-4">
                        <thead>
                            <tr><th>Book</th><th>ISBN</th><th class="text-end">Penalty</th></tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td><span t-field="loan.book_id.name"/></td>
                                <td><span t-field="loan.book_id.isbn"/></td>
                                <td class="text-end">
                                    <span t-field="loan.penalty_amount"
                                          t-options='{"widget": "monetary", "display_currency": loan.currency_id}'/>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                    <p t-if="loan.is_late" class="text-danger">This loan is late.</p>
                </div>
            </t>
        </t>
    </t>
</template>
```

### 10.3 Directives QWeb à connaître

| Directive | Rôle |
|---|---|
| `t-call` | Inclut un autre template |
| `t-foreach` / `t-as` | Boucle (variables `x_index`, `x_first`, `x_last`) |
| `t-if` / `t-elif` / `t-else` | Conditions |
| `t-field` | Affiche un champ **formaté** selon son type (dates, monnaie, m2o) — uniquement sur des records |
| `t-out` | Affiche une valeur (échappée sauf `Markup`) |
| `t-esc` | Ancien alias de `t-out` (toujours accepté, à éviter) |
| `t-set` / `t-value` | Variable |
| `t-att-<attr>` / `t-attf-<attr>` | Attribut dynamique / formaté (`t-attf-class="badge {{ 'bg-danger' if x else '' }}"`) |
| `t-options` | Options du widget de `t-field` |

`t-raw` est **supprimé** : utiliser `t-out` avec une valeur `Markup`.

### 10.4 Données personnalisées : modèle de rapport

```python
class ReportLibraryLoan(models.AbstractModel):
    _name = 'report.library_mgmt.report_library_loan'     # report.<report_name>
    _description = 'Library Loan Report'

    @api.model
    def _get_report_values(self, docids, data=None):
        loans = self.env['library.loan'].browse(docids)
        return {
            'doc_ids': docids,
            'doc_model': 'library.loan',
            'docs': loans,
            'member_totals': {m.id: m.loan_count for m in loans.member_id},
        }
```

### 10.5 Générer un PDF en code

```python
pdf_content, _ = self.env['ir.actions.report']._render_qweb_pdf(
    'library_mgmt.action_report_library_loan', res_ids=self.ids)
```

Le PDF est produit par **wkhtmltopdf** (version patchée Qt recommandée par Odoo). Erreurs typiques : wkhtmltopdf absent, `web.base.url` / `report.url` incorrects derrière un proxy (CSS non chargé → PDF sans style).

---

## 11. Controllers et HTTP routes

### 11.1 Exemple complet

```python
# library_mgmt/controllers/main.py
from odoo import http
from odoo.http import request


class LibraryController(http.Controller):

    # Page HTML publique : catalogue
    @http.route('/library/books', type='http', auth='public', website=True, sitemap=True)
    def books(self, search='', **kw):
        domain = [('state', '!=', 'lost')]
        if search:
            domain.append(('name', 'ilike', search))
        # Lecture en sudo d'un catalogue PUBLIC, avec un domaine contrôlé et des champs non sensibles
        books = request.env['library.book'].sudo().search(domain, limit=50)
        return request.render('library_mgmt.books_page', {'books': books, 'search': search})

    # API JSON-RPC (appelée par du JS du web client ou du site)
    @http.route('/library/book/availability', type='jsonrpc', auth='user')
    def availability(self, book_id):
        book = request.env['library.book'].browse(int(book_id)).exists()
        if not book:
            return {'error': 'not_found'}
        book.check_access('read')
        return {'id': book.id, 'name': book.name, 'available': book.state == 'available'}

    # Webhook externe en POST, sans session, sans CSRF, protégé par un secret
    @http.route('/library/webhook/isbn', type='http', auth='public', methods=['POST'], csrf=False)
    def isbn_webhook(self, **kw):
        secret = request.env['ir.config_parameter'].sudo().get_param('library.webhook_secret')
        if not secret or request.httprequest.headers.get('X-Library-Token') != secret:
            return request.make_json_response({'error': 'unauthorized'}, status=401)
        payload = request.get_json_data()
        # … traitement contrôlé …
        return request.make_json_response({'status': 'ok'})
```

### 11.2 Paramètres de `@http.route`

| Paramètre | Valeurs | Remarques |
|---|---|---|
| `route` | `'/path/<int:id>'`, `'/path/<model("library.book"):book>'` | Convertisseurs Werkzeug ; `model(...)` fait le `browse` (pensez aux droits) |
| `type` | `'http'` ou **`'jsonrpc'`** | En **19.0**, `type='json'` a été renommé `'jsonrpc'` |
| `auth` | `'user'`, `'public'`, `'none'`, `'bearer'` | Détermine l'environnement de `request.env` |
| `methods` | `['GET']`, `['POST']` | |
| `csrf` | bool | Actif par défaut pour `http`, inactif pour `jsonrpc` |
| `website` | bool | Intégration au site (module `website`) |
| `cors` | `'*'` ou origine | En-têtes CORS |
| `readonly` | bool/callable | Exécution sur un réplica en lecture seule si configuré |

### 11.3 Surcharger un controller

```python
from odoo.addons.library_mgmt.controllers.main import LibraryController

class LibraryControllerExt(LibraryController):

    @http.route()              # re-décorer OBLIGATOIREMENT (sans arguments = garde la route)
    def books(self, search='', **kw):
        response = super().books(search=search, **kw)
        response.qcontext['promo'] = True   # réponse "lazy" : qcontext modifiable avant rendu
        return response
```

Si on oublie `@http.route()` sur la méthode surchargée, la route est **dépubliée**.

---

## 12. Notifications et `mail.thread`

### 12.1 Activer le chatter

```python
class LibraryLoan(models.Model):
    _name = 'library.loan'
    _inherit = ['mail.thread', 'mail.activity.mixin']   # chatter + activités
    _description = 'Book Loan'

    state = fields.Selection([...], tracking=True)      # changements loggés dans le chatter
    member_id = fields.Many2one('res.partner', tracking=True)
```

```xml
<form>
    <sheet>…</sheet>
    <chatter/>     <!-- Odoo 18+ -->
</form>
```

`depends` doit contenir `'mail'`.

### 12.2 API principale

```python
# Poster un message (note interne ou message aux followers)
loan.message_post(
    body=Markup("<p>Book returned in <b>%s</b> condition.</p>") % condition,
    subject="Return",
    message_type='comment',
    subtype_xmlid='mail.mt_note',          # note interne ; 'mail.mt_comment' = envoyé aux followers
    partner_ids=loan.member_id.ids,        # destinataires explicites (avec mt_comment)
)

# Followers
loan.message_subscribe(partner_ids=loan.member_id.ids)

# Activités planifiées
loan.activity_schedule(
    'mail.mail_activity_data_todo',
    date_deadline=loan.date_due,
    summary=self.env._("Check book return"),
    user_id=loan.user_id.id,
)
loan.activity_feedback(['mail.mail_activity_data_todo'])   # marquer comme fait

# E-mail via template
self.env.ref('library_mgmt.mail_template_late_loan').send_mail(loan.id, force_send=False)
```

### 12.3 Template de mail (Odoo 19, syntaxe inline `{{ }}` et QWeb)

```xml
<record id="mail_template_late_loan" model="mail.template">
    <field name="name">Library: Late Loan Reminder</field>
    <field name="model_id" ref="model_library_loan"/>
    <field name="subject">Reminder: {{ object.book_id.name }} is overdue</field>
    <field name="email_from">{{ (object.company_id.email_formatted or user.email_formatted) }}</field>
    <field name="partner_to">{{ object.member_id.id }}</field>
    <field name="body_html" type="html">
        <div>
            <p>Hello <t t-out="object.member_id.name or ''"/>,</p>
            <p>The book <strong t-out="object.book_id.name or ''"/> was due on
               <t t-out="format_date(object.date_due) or ''"/>.</p>
            <p>Thank you for returning it as soon as possible.</p>
        </div>
    </field>
    <field name="auto_delete" eval="True"/>
</record>
```

### 12.4 Envoi : file d'attente

`send_mail(force_send=False)` crée un `mail.mail` en file ; le cron **« Mail: Email Queue Manager »** l'envoie. Avantage : pas d'appel SMTP dans la transaction utilisateur (pas d'effet de bord si rollback).

### 12.5 Contextes utiles

| Clé | Effet |
|---|---|
| `tracking_disable=True` | Désactive tout le tracking (imports massifs) |
| `mail_create_nolog=True` | Pas de message « Document créé » |
| `mail_create_nosubscribe=True` | Le créateur n'est pas ajouté aux followers |
| `mail_notrack=True` | Pas de tracking des valeurs |

---

## 13. Gestion des dépendances

| Situation | Solution |
|---|---|
| Mon module utilise `sale.order` | `depends: ['sale']` |
| Mon module étend une vue de `sale_stock` | `depends: ['sale_stock']` (pas seulement `sale`) |
| Fonctionnalité optionnelle si `website` est installé | Module pont `library_website` avec `depends: ['library_mgmt', 'website']`, `auto_install: True` |
| Bibliothèque Python externe | `'external_dependencies': {'python': ['isbnlib']}` (l'installation échoue proprement si absente) |
| Deux modules qui se référencent mutuellement | Refactoriser : module commun ou pont |
| Tester la présence d'un module au runtime (à éviter) | `'sale.order' in self.env` ou `self.env['ir.module.module']._get('sale').state == 'installed'` |

Désinstaller un module désinstalle tous ceux qui en dépendent : prévenir le client.

---

## 14. Import/export et données XML/CSV

### 14.1 Fichiers de données CSV

Le nom du fichier = **nom du modèle** : `library.tag.csv`.

```csv
id,name,color
library_tag_novel,Novel,1
library_tag_science,Science,2
library_tag_rare,Rare,3
```

```csv
# library.book.csv — relations via :id
id,name,isbn,tag_ids/id,publisher_id/id
library_book_dune,Dune,9780441013593,"library_tag_novel,library_tag_rare",base.res_partner_1
```

| Syntaxe colonne | Sens |
|---|---|
| `id` | External ID |
| `field_id/id` ou `field_id:id` | Many2one via external ID |
| `field_ids/id` | Many2many : liste d'external IDs séparés par des virgules |
| `field_id/.id` | Via id de base de données |
| `field_id` | Via `display_name` (name_search) |

### 14.2 Import/export par l'interface

- **Export** : sélection en liste → Action → Exporter. Cocher *« I want to update data (import-compatible export) »* pour obtenir les colonnes `id` (external IDs `__export__.xxx`) réimportables.
- **Import** : Favoris/⚙ → Importer des enregistrements ; mapping de colonnes, test (`dryrun`) avant import.
- Une colonne `id` permet de **mettre à jour** des records existants au lieu d'en créer.

### 14.3 Import en code

```python
# load() : même moteur que l'import UI (external IDs, relations)
result = self.env['library.book'].load(
    ['id', 'name', 'isbn'],
    [['__import__.book_1', 'Dune', '9780441013593'],
     ['__import__.book_2', 'Foundation', '9780553293357']],
)
if result['messages']:
    _logger.warning(result['messages'])
```

Pour des volumes importants : `create(vals_list)` par lots, contexte `tracking_disable=True`, commit par lots via un cron (§8).

### 14.4 Export en code

```python
data = self.env['library.book'].search([]).export_data(['id', 'name', 'tag_ids/id'])
# {'datas': [['__export__.library_book_3_a1b2', 'Dune', 'library_mgmt.library_tag_rare'], ...]}
```

### 14.5 API externe (intégrations) — JSON-2 (19.0)

```python
import requests

resp = requests.post(
    "https://odoo.example.com/json/2/library.book/search_read",
    headers={"Authorization": "bearer <API_KEY>", "X-Odoo-Database": "prod"},
    json={"domain": [["state", "=", "available"]], "fields": ["name", "isbn"], "limit": 100},
    timeout=30,
)
resp.raise_for_status()
books = resp.json()
```

- Clé API générée dans *Préférences → Sécurité du compte*, liée à un utilisateur : **ses droits s'appliquent**.
- Chaque appel JSON-2 est exécuté dans **sa propre transaction**.
- XML-RPC/JSON-RPC (`/xmlrpc/2/object`, `execute_kw`) restent disponibles en 19.0 mais sont **dépréciés** (leur retrait est annoncé pour une version future ; la date a été repoussée dans la doc). Toute nouvelle intégration doit utiliser JSON-2.

---

## 15. Scripts de migration

Quand on change la version du module (`19.0.1.0.0` → `19.0.1.1.0`), Odoo exécute à l'update les scripts du dossier `migrations/<version>/` :

```
library_mgmt/migrations/19.0.1.1.0/
├── pre-migrate.py     # avant le chargement du nouveau code/schéma
├── post-migrate.py    # après mise à jour du schéma et des données
└── end-migrate.py     # après la mise à jour de tous les modules
```

```python
# migrations/19.0.1.1.0/pre-migrate.py
def migrate(cr, version):
    # Renommer une colonne AVANT que l'ORM ne crée la nouvelle (sinon données perdues)
    cr.execute("ALTER TABLE library_loan RENAME COLUMN due_date TO date_due")
```

```python
# migrations/19.0.1.1.0/post-migrate.py
from odoo import api, SUPERUSER_ID

def migrate(cr, version):
    env = api.Environment(cr, SUPERUSER_ID, {})
    env['library.loan'].search([('state', '=', 'ongoing')])._compute_penalty()
```

---

## 16. Questions d'entretien

1. **Comment ajouter un champ au modèle Contact sans toucher au module `base` ?** Créer un module qui dépend de `base` (ou `contacts`), classe avec `_inherit = 'res.partner'`, champ ajouté, vue héritée de `base.view_partner_form`.
2. **Pourquoi toujours appeler `super()` ?** Pour conserver le comportement standard et celui des autres modules dans la chaîne d'héritage ; sinon on casse des fonctionnalités.
3. **Comment un wizard sait-il sur quels records travailler ?** Via `active_model` / `active_ids` dans le contexte, typiquement lus dans `default_get`.
4. **Différence séquence `standard` / `no_gap` ?** Standard = séquence PostgreSQL, rapide mais trous possibles ; no_gap = verrou, sans trou mais sérialise les transactions (factures).
5. **Pourquoi mettre crons et séquences en `noupdate` ?** Pour ne pas écraser à chaque update les modifications faites par le client (intervalle, compteur).
6. **Comment traiter 500 000 records dans un cron en Odoo 19 ?** Par lots avec `limit`, méthode idempotente, et `ir.cron._commit_progress()` pour committer et laisser le planificateur relancer le cron jusqu'à la fin.
7. **Quel type de route pour une API appelée par le web client ?** `type='jsonrpc'` (renommé depuis `json` en 19).
8. **Comment surcharger une route d'un autre module ?** Hériter de la classe du controller, redéfinir la méthode **en la re-décorant** avec `@http.route()`, appeler `super()`.
9. **Comment afficher l'historique des modifications d'un champ ?** Hériter de `mail.thread`, `tracking=True` sur le champ, `<chatter/>` dans le formulaire.
10. **Différence `message_post` avec `mail.mt_note` et `mail.mt_comment` ?** Note = interne, pas d'e-mail aux followers ; comment = message notifié aux followers.
11. **Comment générer un rapport PDF avec des données calculées spécifiques ?** Modèle abstrait `report.<module>.<template>` avec `_get_report_values`.
12. **Comment importer des données en conservant la possibilité de les mettre à jour ?** Utiliser des external IDs dans la colonne `id`.
13. **Quelle API externe utiliser pour une nouvelle intégration en Odoo 19 ?** JSON-2 (`/json/2/<model>/<method>`, clé API en bearer).

---

### Références officielles

- ORM / héritage : https://www.odoo.com/documentation/19.0/developer/reference/backend/orm.html
- Actions (window, server, report, cron) : https://www.odoo.com/documentation/19.0/developer/reference/backend/actions.html
- QWeb reports : https://www.odoo.com/documentation/19.0/developer/reference/backend/reports.html
- QWeb templates : https://www.odoo.com/documentation/19.0/developer/reference/frontend/qweb.html
- Web controllers : https://www.odoo.com/documentation/19.0/developer/reference/backend/http.html
- Mixins (mail.thread, activités) : https://www.odoo.com/documentation/19.0/developer/reference/backend/mixins.html
- Data files : https://www.odoo.com/documentation/19.0/developer/reference/backend/data.html
- Upgrade scripts : https://www.odoo.com/documentation/19.0/developer/reference/upgrades/upgrade_scripts.html
- External JSON-2 API : https://www.odoo.com/documentation/19.0/developer/reference/external_api.html

# 03 — XML et interface Odoo 19

> **Objectif** : savoir écrire, lire et hériter n'importe quelle vue, action et menu, en syntaxe **Odoo 19** (plus de `attrs`, plus de `<tree>`, plus de `kanban-box`).

## Table des matières

1. [Vues vs modèles : qui fait quoi](#1-vues-vs-modèles)
2. [Les records XML](#2-les-records-xml)
3. [Form view](#3-form-view)
4. [List view](#4-list-view)
5. [Search view](#5-search-view)
6. [Kanban view](#6-kanban-view)
7. [Calendar view](#7-calendar-view)
8. [Graph et Pivot views](#8-graph-et-pivot-views)
9. [Actions `ir.actions.act_window`](#9-actions-iractionsact_window)
10. [Menus et `menuitem`](#10-menus-et-menuitem)
11. [Domains et contexts dans les vues](#11-domains-et-contexts-dans-les-vues)
12. [Attributs dynamiques : invisible, readonly, required](#12-attributs-dynamiques)
13. [Boutons `object` et `action`](#13-boutons-object-et-action)
14. [Widgets et attributs des champs](#14-widgets-et-attributs-des-champs)
15. [Héritage de vues et XPath](#15-héritage-de-vues-et-xpath)
16. [Erreurs fréquentes](#16-erreurs-fréquentes)
17. [Questions d'entretien](#17-questions-dentretien)

---

## 1. Vues vs modèles

| | Modèle (Python) | Vue (XML) |
|---|---|---|
| Stocké dans | Code + table PostgreSQL | `ir.ui.view` (champ `arch`) |
| Décrit | Les **données** et la **logique** | La **présentation** |
| Champ obligatoire | `required=True` → NOT NULL en base | `required="1"` dans la vue → obligatoire **dans ce formulaire seulement** |
| Lecture seule | `readonly=True` → défaut pour toutes les vues | `readonly="..."` → spécifique à la vue |
| Sécurité | ACL, record rules, `groups=` sur champ = **sécurité réelle** | `groups=` sur élément de vue = **simple masquage** |
| Héritage | `_inherit` | `inherit_id` + XPath |
| Plusieurs pour un même objet | Un seul modèle | Plusieurs vues par type, choisies par `priority` ou par l'action |

**Règle d'or** : une vue ne sécurise rien. Masquer un bouton avec `groups` n'empêche pas d'appeler la méthode en RPC : la méthode doit elle-même vérifier les droits (cf. 04-security).

Types de vues disponibles en **Community** : `form`, `list`, `search`, `kanban`, `calendar`, `pivot`, `graph`, `activity`, `hierarchy` (17+). **Enterprise** ajoute : `gantt`, `map`, `cohort`, `grid`.

---

## 2. Les records XML

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
    <!-- Un record = une ligne dans la table du modèle indiqué -->
    <record id="library_tag_rare" model="library.tag">
        <field name="name">Rare</field>
        <field name="color">1</field>
    </record>

    <record id="library_book_dune" model="library.book">
        <field name="name">Dune</field>
        <field name="isbn">9780441013593</field>
        <!-- ref : Many2one vers un external ID -->
        <field name="publisher_id" ref="base.res_partner_1"/>
        <!-- eval : expression Python évaluée au chargement -->
        <field name="copies" eval="3"/>
        <field name="purchase_date" eval="(DateTime.today() - relativedelta(years=1)).strftime('%Y-%m-%d')"/>
        <!-- x2many : liste de commandes (tuples) -->
        <field name="tag_ids" eval="[(6, 0, [ref('library_tag_rare')])]"/>
    </record>

    <!-- Données non mises à jour lors des -u -->
    <data noupdate="1">
        <record id="seq_library_loan" model="ir.sequence">
            <field name="name">Library Loan</field>
            <field name="code">library.loan</field>
            <field name="prefix">LOAN/%(year)s/</field>
            <field name="padding">5</field>
        </record>
    </data>

    <!-- Appeler une méthode au chargement -->
    <function model="library.book" name="_init_default_tags"/>

    <!-- Supprimer un record -->
    <delete model="library.tag" id="library_tag_obsolete"/>
</odoo>
```

| Attribut / balise | Rôle |
|---|---|
| `id` | External ID (préfixé automatiquement par le module) |
| `model` | Modèle cible |
| `<field name eval>` | Valeur Python (`True`, `[(4, ref('x'))]`, dates…) |
| `<field name ref>` | Many2one vers un external ID |
| `forcecreate="0"` | Ne crée pas le record s'il n'existe pas en mode update |
| `<data noupdate="1">` | Créé à l'installation uniquement |
| `<function>` | Appel de méthode au chargement |

Dans `eval`, sont disponibles : `ref()`, `time`, `datetime`, `DateTime`, `timedelta`, `relativedelta`, `Command` (selon contexte), `obj()`.

---

## 3. Form view

### 3.1 Exemple complet (livre)

```xml
<record id="library_book_view_form" model="ir.ui.view">
    <field name="name">library.book.view.form</field>
    <field name="model">library.book</field>
    <field name="arch" type="xml">
        <form string="Book">
            <!-- Barre d'en-tête : boutons d'action + barre d'état -->
            <header>
                <button name="action_mark_lost" type="object" string="Mark as Lost"
                        invisible="state != 'borrowed'"
                        confirm="Are you sure this book is lost?"
                        groups="library_mgmt.group_library_manager"/>
                <button name="%(library_mgmt.library_loan_action_from_book)d" type="action"
                        string="New Loan" class="btn-primary"
                        invisible="state != 'available'"
                        context="{'default_book_id': id}"/>
                <field name="state" widget="statusbar" statusbar_visible="available,borrowed"/>
            </header>

            <sheet>
                <!-- Smart buttons (en haut à droite) -->
                <div class="oe_button_box" name="button_box">
                    <button name="action_view_loans" type="object"
                            class="oe_stat_button" icon="fa-book">
                        <field name="loan_count" widget="statinfo" string="Loans"/>
                    </button>
                </div>

                <!-- Ruban "Archivé" -->
                <widget name="web_ribbon" title="Archived" bg_color="text-bg-danger"
                        invisible="active"/>

                <field name="cover" widget="image" class="oe_avatar"/>

                <div class="oe_title">
                    <label for="name"/>
                    <h1><field name="name" placeholder="e.g. Dune"/></h1>
                </div>

                <group>
                    <group string="Identification">
                        <field name="isbn"/>
                        <field name="author_ids" widget="many2many_tags"
                               options="{'no_create': True}"/>
                        <field name="tag_ids" widget="many2many_tags"
                               options="{'color_field': 'color'}"/>
                    </group>
                    <group string="Stock">
                        <field name="copies"/>
                        <field name="price" widget="monetary"/>
                        <field name="currency_id" invisible="1"/>
                        <field name="company_id" groups="base.group_multi_company"/>
                        <field name="active" invisible="1"/>
                    </group>
                </group>

                <notebook>
                    <page string="Summary" name="summary">
                        <field name="summary"/>
                    </page>
                    <page string="Loans" name="loans">
                        <!-- One2many avec sa propre liste éditable -->
                        <field name="loan_ids" readonly="1">
                            <list decoration-danger="is_late">
                                <field name="reference"/>
                                <field name="member_id"/>
                                <field name="date_start"/>
                                <field name="date_due"/>
                                <field name="state" widget="badge"/>
                                <field name="is_late" column_invisible="True"/>
                            </list>
                        </field>
                    </page>
                    <page string="Internal" name="internal"
                          groups="library_mgmt.group_library_manager">
                        <field name="internal_note"/>
                    </page>
                </notebook>
            </sheet>

            <!-- Chatter (mail.thread) — balise introduite en 18.0 -->
            <chatter/>
        </form>
    </field>
</record>
```

### 3.2 Explication des éléments

| Élément | Rôle |
|---|---|
| `<header>` | Boutons de workflow + `statusbar` |
| `<sheet>` | Zone « feuille » centrée |
| `oe_button_box` | Smart buttons (compteurs cliquables) |
| `web_ribbon` | Bandeau diagonal (Archivé, Payé…) |
| `oe_title` + `<h1>` | Titre principal |
| `<group>` imbriqués | Mise en colonnes (2 groupes = 2 colonnes) |
| `<notebook>`/`<page>` | Onglets |
| `<field name="o2m"><list>…</list></field>` | Sous-vue embarquée pour le One2many |
| `<chatter/>` | Chatter (remplace `<div class="oe_chatter">` en 18+) |

> Tout champ utilisé dans une **expression** (`invisible="state != 'draft'"`) doit être présent dans la vue (au besoin en `invisible="1"`), sinon erreur de validation de vue. En 17+, Odoo ajoute automatiquement certains champs, mais il reste prudent de les déclarer.

---

## 4. List view

```xml
<record id="library_loan_view_list" model="ir.ui.view">
    <field name="name">library.loan.view.list</field>
    <field name="model">library.loan</field>
    <field name="arch" type="xml">
        <list string="Loans"
              decoration-danger="is_late"
              decoration-muted="state == 'cancelled'"
              decoration-success="state == 'returned'"
              default_order="date_start desc"
              multi_edit="1">
            <header>
                <!-- Bouton visible quand des lignes sont sélectionnées -->
                <button name="action_return" type="object" string="Return"/>
            </header>
            <field name="reference" readonly="1"/>
            <field name="book_id"/>
            <field name="member_id" widget="many2one_avatar"/>
            <field name="date_start"/>
            <field name="date_due" optional="show"/>
            <field name="date_returned" optional="hide"/>
            <field name="penalty_amount" sum="Total penalties" widget="monetary"/>
            <field name="currency_id" column_invisible="True"/>
            <field name="state" widget="badge"
                   decoration-info="state == 'ongoing'"
                   decoration-success="state == 'returned'"/>
            <field name="is_late" column_invisible="True"/>
        </list>
    </field>
</record>
```

| Attribut | Effet |
|---|---|
| `editable="top"/"bottom"` | Édition directe dans la liste (pas de formulaire) |
| `multi_edit="1"` | Modifier plusieurs lignes sélectionnées en une fois |
| `decoration-<style>` | Couleur de ligne conditionnelle (`danger`, `warning`, `success`, `info`, `muted`, `bf`, `it`) |
| `default_order` | Tri par défaut de cette vue |
| `create="0"`, `delete="0"`, `edit="0"` | Masque les actions (UI uniquement) |
| `optional="show"/"hide"` | Colonne activable par l'utilisateur |
| `sum`, `avg` | Agrégat en pied de colonne |
| `column_invisible` | Masque la **colonne** (différent de `invisible` qui masque la cellule) |
| `<field name="sequence" widget="handle"/>` | Réordonnancement par glisser-déposer |
| `limit="80"` | Pagination |

> **Odoo 18+** : `<tree>` → `<list>`. En 19, `<tree>` n'est plus accepté par le validateur RNG.

---

## 5. Search view

```xml
<record id="library_loan_view_search" model="ir.ui.view">
    <field name="name">library.loan.view.search</field>
    <field name="model">library.loan</field>
    <field name="arch" type="xml">
        <search string="Search Loans">
            <!-- Champs de recherche (tapés dans la barre) -->
            <field name="reference"/>
            <field name="book_id"/>
            <field name="member_id"
                   filter_domain="['|', ('member_id.name', 'ilike', self), ('member_id.email', 'ilike', self)]"/>

            <!-- Filtres prédéfinis -->
            <filter name="ongoing" string="Ongoing" domain="[('state', '=', 'ongoing')]"/>
            <filter name="late" string="Late" domain="[('is_late', '=', True)]"/>
            <separator/>
            <filter name="my_loans" string="My Loans" domain="[('user_id', '=', uid)]"/>
            <separator/>
            <!-- Filtre de date avec périodes (mois, trimestre, année) -->
            <filter name="filter_date_start" string="Start Date" date="date_start"/>
            <filter name="archived" string="Archived" domain="[('active', '=', False)]"
                    invisible="1"/>

            <!-- Regroupements -->
            <group>
                <filter name="group_member" string="Member" context="{'group_by': 'member_id'}"/>
                <filter name="group_state" string="Status" context="{'group_by': 'state'}"/>
                <filter name="group_month" string="Month" context="{'group_by': 'date_start:month'}"/>
            </group>

            <!-- Panneau latéral de filtres -->
            <searchpanel>
                <field name="state" icon="fa-filter" select="multi"/>
                <field name="member_id" icon="fa-user"/>
            </searchpanel>
        </search>
    </field>
</record>
```

Points clés :

- Deux `<filter>` **consécutifs** sont combinés en **OR** ; séparés par `<separator/>`, ils sont combinés en **AND**.
- `self` dans `filter_domain` = texte tapé par l'utilisateur.
- `uid`, `context_today()`, `datetime`, `relativedelta` sont utilisables dans les domaines des filtres.
- Activer un filtre par défaut depuis l'action : `context="{'search_default_ongoing': 1}"`.
- Granularités de `group_by` sur dates : `:day`, `:week`, `:month`, `:quarter`, `:year`.

---

## 6. Kanban view

Syntaxe **18+** : le template s'appelle `card` (plus `kanban-box`), et les `<field>` dans la carte sont rendus directement.

```xml
<record id="library_book_view_kanban" model="ir.ui.view">
    <field name="name">library.book.view.kanban</field>
    <field name="model">library.book</field>
    <field name="arch" type="xml">
        <kanban default_group_by="state" quick_create="false">
            <!-- Champs utilisés dans les conditions t-if -->
            <field name="state"/>
            <field name="copies"/>
            <templates>
                <t t-name="card">
                    <div class="d-flex">
                        <field name="cover" widget="image" class="me-2"
                               options="{'size': [64, 64]}"/>
                        <div>
                            <field name="name" class="fw-bold fs-5"/>
                            <field name="author_ids" widget="many2many_tags"/>
                        </div>
                    </div>
                    <footer>
                        <span t-if="record.copies.raw_value &gt; 1">
                            <field name="copies"/> copies
                        </span>
                        <field name="tag_ids" widget="many2many_tags"
                               options="{'color_field': 'color'}" class="ms-auto"/>
                    </footer>
                </t>
            </templates>
        </kanban>
    </field>
</record>
```

| Élément | Rôle |
|---|---|
| `default_group_by` | Colonnes par défaut |
| `record.<champ>.value` / `.raw_value` | Valeur formatée / brute dans les expressions QWeb |
| `t-if`, `t-foreach`, `t-esc`/`t-out` | Directives QWeb (client) |
| `<footer>` | Pied de carte |
| `<t t-name="menu">` | Menu déroulant de la carte (éditer, supprimer, couleurs) |
| `quick_create`, `group_create`, `records_draggable` | Comportements de colonnes |
| `<progressbar field="state" colors='{"done": "success"}'/>` | Barre de progression par colonne |

> Dans un attribut XML, `<` et `&` **doivent** être échappés (`&lt;`, `&amp;`) ; `>` est toléré mais souvent écrit `&gt;` par symétrie. Dans les expressions de vue (`invisible="..."`), on peut écrire `and`/`or` au lieu de `&&`/`||`.

---

## 7. Calendar view

```xml
<record id="library_loan_view_calendar" model="ir.ui.view">
    <field name="name">library.loan.view.calendar</field>
    <field name="model">library.loan</field>
    <field name="arch" type="xml">
        <calendar string="Loans" date_start="date_start" date_stop="date_due"
                  color="member_id" mode="month" quick_create="0" event_open_popup="1">
            <field name="book_id"/>
            <field name="member_id" filters="1" avatar_field="avatar_128"/>
            <field name="state"/>
        </calendar>
    </field>
</record>
```

- `date_start` obligatoire ; `date_stop` ou `date_delay` (durée) optionnels ; `all_day` pour un booléen « journée entière ».
- `color` : champ (souvent Many2one) déterminant la couleur.
- `filters="1"` sur un champ : filtre latéral.

---

## 8. Graph et Pivot views

```xml
<record id="library_loan_view_graph" model="ir.ui.view">
    <field name="name">library.loan.view.graph</field>
    <field name="model">library.loan</field>
    <field name="arch" type="xml">
        <graph string="Loans Analysis" type="bar" stacked="1">
            <field name="date_start" interval="month"/>   <!-- axe X (row par défaut) -->
            <field name="state"/>                          <!-- série -->
            <field name="penalty_amount" type="measure"/>  <!-- mesure -->
        </graph>
    </field>
</record>

<record id="library_loan_view_pivot" model="ir.ui.view">
    <field name="name">library.loan.view.pivot</field>
    <field name="model">library.loan</field>
    <field name="arch" type="xml">
        <pivot string="Loans Analysis" sample="1">
            <field name="member_id" type="row"/>
            <field name="date_start" interval="month" type="col"/>
            <field name="penalty_amount" type="measure"/>
        </pivot>
    </field>
</record>
```

- Les **mesures** doivent être des champs numériques **stockés** (ou `__count`). L'agrégation suit l'attribut `aggregator` du champ.
- `type="bar" | "line" | "pie"`.
- Odoo 19 : le pivot supporte les **GROUPING SETS** côté ORM (sous-totaux calculés en une requête).

---

## 9. Actions `ir.actions.act_window`

```xml
<record id="library_loan_action" model="ir.actions.act_window">
    <field name="name">Loans</field>
    <field name="res_model">library.loan</field>
    <field name="view_mode">list,kanban,form,calendar,pivot,graph</field>
    <field name="path">library-loans</field>       <!-- URL lisible /odoo/library-loans (18+) -->
    <field name="search_view_id" ref="library_loan_view_search"/>
    <field name="domain">[]</field>
    <field name="context">{'search_default_ongoing': 1}</field>
    <field name="limit">80</field>
    <field name="help" type="html">
        <p class="o_view_nocontent_smiling_face">Register your first loan</p>
        <p>Loans track which member borrowed which book.</p>
    </field>
</record>

<!-- Action ouvrant le formulaire de création, préremplie, depuis un livre -->
<record id="library_loan_action_from_book" model="ir.actions.act_window">
    <field name="name">New Loan</field>
    <field name="res_model">library.loan</field>
    <field name="view_mode">form</field>
    <field name="target">new</field>               <!-- popup -->
</record>
```

| Champ | Rôle |
|---|---|
| `res_model` | Modèle affiché |
| `view_mode` | Vues disponibles, dans l'ordre (la 1re s'ouvre) |
| `view_id` / `view_ids` | Forcer une vue précise |
| `domain` | Filtre **permanent** (l'utilisateur ne peut pas le retirer) |
| `context` | Défauts, filtres par défaut, group_by… |
| `target` | `current` (défaut), `new` (popup), `fullscreen`, `main` (réinitialise le fil d'Ariane) |
| `res_id` | Ouvrir un record précis |
| `path` | Segment d'URL lisible (18+) |
| `binding_model_id` | Ajoute l'action au menu **Action** (⚙) d'un autre modèle |
| `group_ids` | Groupes autorisés (renommé depuis `groups_id` en 19) |

### Action retournée par une méthode Python

```python
def action_view_loans(self):
    self.ensure_one()
    return {
        'type': 'ir.actions.act_window',
        'name': self.env._("Loans"),
        'res_model': 'library.loan',
        'view_mode': 'list,form',
        'domain': [('book_id', '=', self.id)],
        'context': {'default_book_id': self.id},
    }

# Ou en partant d'une action existante
def action_view_loans_v2(self):
    action = self.env['ir.actions.act_window']._for_xml_id('library_mgmt.library_loan_action')
    action['domain'] = [('book_id', 'in', self.ids)]
    return action
```

Autres types d'actions : `ir.actions.server` (code Python côté serveur), `ir.actions.report` (impression), `ir.actions.client` (composant JS, ex. `display_notification`, `reload`), `ir.actions.act_url` (lien), `ir.actions.act_window_close`.

```python
# Notification "toast" puis rechargement
return {
    'type': 'ir.actions.client',
    'tag': 'display_notification',
    'params': {
        'title': self.env._("Done"),
        'message': self.env._("%s loans returned.", len(self)),
        'type': 'success',
        'sticky': False,
        'next': {'type': 'ir.actions.act_window_close'},
    },
}
```

---

## 10. Menus et `menuitem`

```xml
<!-- Menu racine (application) -->
<menuitem id="library_menu_root" name="Library"
          web_icon="library_mgmt,static/description/icon.png" sequence="40"/>

<!-- Menu de niveau 2 (sans action = conteneur) -->
<menuitem id="library_menu_operations" name="Operations"
          parent="library_menu_root" sequence="10"/>

<!-- Menu feuille (avec action) -->
<menuitem id="library_menu_loans" name="Loans"
          parent="library_menu_operations" action="library_loan_action" sequence="10"/>

<menuitem id="library_menu_config" name="Configuration"
          parent="library_menu_root" sequence="90"
          groups="library_mgmt.group_library_manager"/>
```

- Un menu sans action et sans enfants visibles **n'apparaît pas**.
- Un menu dont l'action pointe vers un modèle sans droit de lecture pour l'utilisateur est **masqué**.
- `groups` sur un menu = visibilité (pas une sécurité sur les données).
- Le fichier des menus est chargé **après** les actions dans le manifest.

---

## 11. Domains et contexts dans les vues

### Domaine sur un champ relationnel (filtre la liste de choix)

```xml
<!-- Statique -->
<field name="book_id" domain="[('state', '=', 'available')]"/>
<!-- Dynamique : dépend d'un autre champ du formulaire -->
<field name="book_id" domain="[('company_id', 'in', [company_id, False])]"/>
```

### Contexte sur un champ

```xml
<!-- Création rapide d'un membre depuis le m2o : valeur par défaut -->
<field name="member_id" context="{'default_is_library_member': True}"/>
<!-- Dans un o2m : les lignes créées héritent du parent -->
<field name="loan_ids" context="{'default_member_id': member_id}"/>
```

### Différences

| | Domaine dans la **vue** | Domaine dans le **modèle** (`fields.Many2one(domain=...)`) | Domaine de l'**action** |
|---|---|---|---|
| Effet | Filtre les choix dans ce formulaire | Filtre les choix dans toutes les vues | Filtre permanent de la liste |
| Sécurité | Aucune | Aucune | Aucune |

> **Aucun domaine n'est une règle de sécurité.** Pour restreindre réellement les données : record rules.

---

## 12. Attributs dynamiques

Depuis **Odoo 17**, `attrs` et `states` ont été **supprimés**. On écrit directement des **expressions Python** évaluées côté client :

```xml
<!-- Odoo ≤ 16 (obsolète, ne fonctionne plus) -->
<field name="date_returned" attrs="{'invisible': [('state', '!=', 'returned')]}"/>
<button name="action_confirm" states="draft"/>

<!-- Odoo 17 / 18 / 19 -->
<field name="date_returned" invisible="state != 'returned'"/>
<field name="book_id" readonly="state != 'draft'"/>
<field name="note" required="state == 'cancelled'"/>
<button name="action_confirm" type="object" string="Confirm" invisible="state != 'draft'"/>

<!-- Dans une sous-liste : référence au parent -->
<field name="loan_ids">
    <list>
        <field name="penalty_amount" column_invisible="parent.state == 'available'"/>
    </list>
</field>
```

Opérateurs utilisables : `==`, `!=`, `<`, `>`, `in`, `not in`, `and`, `or`, `not`, `context.get('x')`, `uid`, `parent.<champ>`. Un m2o vide vaut `False`.

---

## 13. Boutons `object` et `action`

| `type` | `name` | Comportement |
|---|---|---|
| `object` | nom de méthode Python publique | Sauvegarde le record puis appelle `records.methode()` ; si la méthode retourne une action (dict), le client l'exécute |
| `action` | `%(module.xml_id)d` | Exécute l'action référencée (fenêtre, rapport, serveur) avec `active_id`/`active_ids` dans le contexte |

```xml
<button name="action_return" type="object" string="Return Book"
        class="btn-primary"
        invisible="state != 'ongoing'"
        confirm="Confirm the return?"
        context="{'return_reason': 'normal'}"
        groups="library_mgmt.group_library_user"
        data-hotkey="r"/>

<button name="%(library_mgmt.library_loan_return_wizard_action)d" type="action"
        string="Return with damage…" invisible="state != 'ongoing'"/>

<!-- Dans un wizard (target new) -->
<footer>
    <button name="action_apply" type="object" string="Apply" class="btn-primary"/>
    <button string="Cancel" special="cancel" class="btn-secondary"/>
</footer>
```

Côté Python :

```python
def action_return(self):
    reason = self.env.context.get('return_reason')   # valeur passée par le bouton
    ...
```

**Sécurité** : la méthode d'un bouton `object` est appelable par RPC par **tout utilisateur ayant accès au modèle** ; `groups` sur le bouton ne protège pas. Ajouter un contrôle dans la méthode si l'action est sensible (voir 04-security).

---

## 14. Widgets et attributs des champs

### 14.1 Widgets courants

| Widget | Type de champ | Effet |
|---|---|---|
| `statusbar` | Selection / Many2one | Barre d'étapes dans `<header>` |
| `badge` | Selection / Char | Pastille colorée |
| `many2many_tags` | Many2many | Étiquettes |
| `many2one_avatar`, `many2one_avatar_user` | Many2one | Avatar + nom |
| `monetary` | Float/Monetary | Symbole de devise |
| `image` | Binary/Image | Image |
| `handle` | Integer (`sequence`) | Poignée de tri |
| `priority` | Selection | Étoiles |
| `boolean_toggle` | Boolean | Interrupteur |
| `progressbar` | Float/Integer | Barre de progression |
| `html` | Html | Éditeur riche |
| `email`, `phone`, `url` | Char | Liens cliquables |
| `statinfo` | Integer | Valeur dans un smart button |
| `radio` | Selection / Many2one | Boutons radio |
| `selection_badge` | Selection | Choix en badges |
| `daterange` | Date | Plage de dates (avec `options="{'end_date_field': 'x'}"`) |
| `color_picker`, `color` | Integer | Couleur |
| `binary` | Binary | Upload/téléchargement de fichier |
| `domain` | Char | Éditeur de domaine |
| `text` | Text | Zone de texte |

### 14.2 Attributs de `<field>` dans les vues

| Attribut | Effet |
|---|---|
| `string` | Libellé spécifique à la vue |
| `widget` | Widget |
| `options="{...}"` | Options du widget (`no_create`, `no_open`, `no_quick_create`, `color_field`, `currency_field`) |
| `placeholder` | Texte indicatif |
| `invisible`, `readonly`, `required`, `column_invisible` | Expressions |
| `nolabel="1"` | Pas de libellé dans un `<group>` |
| `groups` | Visible seulement pour ces groupes |
| `domain`, `context` | Pour les champs relationnels |
| `force_save="1"` | Envoie au serveur la valeur d'un champ readonly modifié par onchange/compute |
| `decoration-*` | Couleur conditionnelle (listes) |
| `optional` | Colonne optionnelle (listes) |
| `sum`, `avg` | Agrégat (listes) |
| `filters`, `avatar_field` | Calendar |

---

## 15. Héritage de vues et XPath

### 15.1 Principe

Une vue héritée (**extension**) contient `inherit_id` et une suite d'instructions qui **modifient l'arch** de la vue parente. Odoo combine parent + toutes les vues héritées (triées par `priority` puis id) au moment de `get_views`.

```xml
<record id="res_partner_view_form_inherit_library" model="ir.ui.view">
    <field name="name">res.partner.view.form.inherit.library</field>
    <field name="model">res.partner</field>
    <field name="inherit_id" ref="base.view_partner_form"/>
    <field name="arch" type="xml">

        <!-- 1. Raccourci : localiser un champ par son nom -->
        <field name="vat" position="after">
            <field name="is_library_member"/>
            <field name="library_card_number" invisible="not is_library_member"/>
        </field>

        <!-- 2. XPath : localiser un élément quelconque -->
        <xpath expr="//notebook" position="inside">
            <page string="Library" name="library" invisible="not is_library_member">
                <field name="loan_ids" readonly="1"/>
            </page>
        </xpath>

        <!-- 3. Modifier des attributs -->
        <xpath expr="//field[@name='email']" position="attributes">
            <attribute name="required">is_library_member</attribute>
        </xpath>

        <!-- 4. Ajouter une classe sans écraser les existantes -->
        <xpath expr="//field[@name='phone']" position="attributes">
            <attribute name="class" add="o_library_phone" separator=" "/>
        </xpath>

        <!-- 5. Déplacer un élément -->
        <xpath expr="//field[@name='website']" position="after">
            <xpath expr="//field[@name='function']" position="move"/>
        </xpath>

        <!-- 6. Smart button dans la button_box -->
        <div name="button_box" position="inside">
            <button name="action_view_library_loans" type="object"
                    class="oe_stat_button" icon="fa-book"
                    invisible="not is_library_member">
                <field name="loan_count" widget="statinfo" string="Loans"/>
            </button>
        </div>
    </field>
</record>
```

### 15.2 Positions

| `position` | Effet |
|---|---|
| `inside` (défaut) | Ajoute à la fin du contenu de l'élément |
| `after` | Ajoute après l'élément (frère suivant) |
| `before` | Ajoute avant |
| `replace` | Remplace l'élément (à éviter : casse les autres héritages ; `$0` permet de réinjecter l'original) |
| `attributes` | Modifie les attributs via `<attribute name="x">` |
| `move` | Déplace un élément (utilisé à l'intérieur d'un autre xpath) |

### 15.3 Expressions XPath utiles

```
//field[@name='partner_id']                  champ par nom (premier trouvé dans tout l'arbre)
//sheet/group[1]                             premier group direct de la sheet
//page[@name='other_info']                   page par name
//button[@name='action_confirm']             bouton par méthode
//div[hasclass('oe_title')]                  par classe CSS (fonction Odoo)
//field[@name='order_line']/list/field[@name='price_unit']   champ dans une sous-liste
//group[@name='sale_info']//field[@name='user_id']
```

### 15.4 Extension vs vue primaire

| `mode` | Effet |
|---|---|
| `extension` (défaut avec `inherit_id`) | Modifie la vue parente **partout** |
| `primary` | Crée une **nouvelle vue indépendante** basée sur le parent (le parent n'est pas modifié). Utilisée pour une vue spécifique d'une action |

```xml
<record id="res_partner_view_form_library_member" model="ir.ui.view">
    <field name="name">res.partner.view.form.library.member</field>
    <field name="model">res.partner</field>
    <field name="inherit_id" ref="base.view_partner_form"/>
    <field name="mode">primary</field>
    <field name="priority">32</field>
    <field name="arch" type="xml">
        <xpath expr="//notebook" position="replace"/>
    </field>
</record>
```

### 15.5 Priorité

`priority` (défaut 16) : la vue de **plus petite priorité** est la vue par défaut d'un type pour un modèle ; pour l'héritage, elle détermine l'ordre d'application.

---

## 16. Erreurs fréquentes

| Erreur | Cause | Correction |
|---|---|---|
| `Element '<xpath expr="…">' cannot be located in parent view` | XPath ne correspond à rien (vue modifiée, champ renommé en 19) | Vérifier l'arch réelle (mode debug → « Voir la vue ») |
| `Field "x" does not exist in model "y"` | Champ non défini ou fichier Python non importé | Vérifier le modèle / `__init__.py` / `depends` |
| `attrs` / `states` ignorés ou erreur | Syntaxe ≤ 16 | Expressions `invisible="..."` |
| `<tree>` invalide | Syntaxe ≤ 17 | `<list>` + `view_mode="list,form"` |
| `External ID not found: module.action_x` | Ordre du manifest ou typo | Charger l'action avant la vue/menu qui la référence |
| Bouton invisible pour tous | Expression incorrecte ou champ absent de la vue | Ajouter le champ `invisible="1"` |
| `kanban-box` non rendu | Syntaxe ≤ 17 | `t-name="card"` |
| Le formulaire ne sauvegarde pas un champ readonly calculé par onchange | Champs readonly non envoyés | `force_save="1"` |
| Les XPath d'un autre module cassent après `position="replace"` | Replace supprime les nœuds ciblés par d'autres | Préférer `attributes` (ex. `invisible`) |

---

## 17. Questions d'entretien

1. **Comment rendre un champ invisible selon l'état en Odoo 19 ?** `invisible="state != 'draft'"` ; `attrs` n'existe plus depuis 17.
2. **Différence entre `invisible` et `column_invisible` ?** Dans une liste, `invisible` masque la cellule ligne par ligne ; `column_invisible` masque toute la colonne (évalué sur le contexte/parent).
3. **Différence bouton `object` / `action` ?** `object` appelle une méthode Python du modèle ; `action` exécute un `ir.actions.*` par external ID (`%(xml_id)d`).
4. **Comment ajouter un champ dans le formulaire partenaire sans modifier le module `base` ?** Vue héritée (`inherit_id="base.view_partner_form"`) avec un XPath ou `<field name="x" position="after">`.
5. **Pourquoi éviter `position="replace"` ?** Il supprime des nœuds sur lesquels d'autres modules peuvent s'appuyer ; préférer masquer via `attributes`.
6. **Différence `mode="extension"` / `mode="primary"` ?** Extension modifie la vue parente partout ; primary crée une nouvelle vue dérivée, utilisable par une action spécifique.
7. **Comment activer un filtre par défaut ?** `context="{'search_default_<filter_name>': 1}"` dans l'action.
8. **Deux filtres consécutifs dans une search view : AND ou OR ?** OR ; un `<separator/>` les combine en AND.
9. **Le domaine d'une action est-il une sécurité ?** Non, il filtre l'affichage ; un utilisateur peut accéder aux autres records par d'autres chemins (RPC, autre menu). La sécurité = record rules.
10. **Que fait `target="new"` ?** Ouvre l'action dans une fenêtre modale (wizards).
11. **Comment afficher le chatter en 19 ?** `<chatter/>` à la fin du `<form>`, le modèle héritant de `mail.thread`.
12. **Comment rendre une liste éditable en ligne ?** `<list editable="bottom">`.

---

### Références officielles

- View architectures : https://www.odoo.com/documentation/19.0/developer/reference/user_interface/view_architectures.html
- View records (héritage, XPath) : https://www.odoo.com/documentation/19.0/developer/reference/user_interface/view_records.html
- Actions : https://www.odoo.com/documentation/19.0/developer/reference/backend/actions.html
- Data files : https://www.odoo.com/documentation/19.0/developer/reference/backend/data.html
- Tutoriel (chapitres 5–6, 10–14) : https://www.odoo.com/documentation/19.0/developer/tutorials/server_framework_101.html

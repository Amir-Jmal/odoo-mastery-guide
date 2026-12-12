# 04 — Sécurité dans Odoo 19

> **Objectif** : savoir concevoir le modèle de sécurité d'un module (groupes, ACL, record rules, champs), comprendre comment l'ORM l'applique, et éviter les failles classiques (`sudo()` mal placé, méthodes publiques, injection SQL, XSS).

## Table des matières

1. [Vue d'ensemble : les couches de sécurité](#1-vue-densemble)
2. [Groups et `res.groups` (nouveautés 19)](#2-groups-et-resgroups)
3. [Access Rights : `ir.model.access.csv`](#3-access-rights--irmodelaccesscsv)
4. [Permissions CRUD](#4-permissions-crud)
5. [Record Rules (`ir.rule`)](#5-record-rules-irrule)
6. [ACL vs Record Rules](#6-acl-vs-record-rules)
7. [Permissions sur les champs](#7-permissions-sur-les-champs)
8. [Multi-société](#8-multi-société)
9. [`sudo()` et ses risques](#9-sudo-et-ses-risques)
10. [Vérification des accès dans le code](#10-vérification-des-accès-dans-le-code)
11. [Sécurité des méthodes publiques et des controllers](#11-méthodes-publiques-et-controllers)
12. [Injection SQL et XSS](#12-injection-sql-et-xss)
13. [Bonnes pratiques](#13-bonnes-pratiques)
14. [Questions d'entretien](#14-questions-dentretien)

---

## 1. Vue d'ensemble

```
Requête : user U veut WRITE sur library.loan [ids 5, 8]
        │
        ▼
 ① ACL (ir.model.access)   U appartient-il à un groupe qui a perm_write sur library.loan ?
        │  non → AccessError "You are not allowed to modify 'Book Loan'"
        ▼  oui
 ② Record rules (ir.rule)  les records 5 et 8 satisfont-ils les règles write applicables à U ?
        │  non → AccessError "Due to security restrictions…"
        ▼  oui
 ③ Champs (groups=)        U a-t-il accès aux champs écrits ?
        │  non → AccessError
        ▼  oui
 ④ Logique métier          contraintes, UserError…
        ▼
     Écriture
```

- Pour **search/read**, les record rules ne lèvent pas d'erreur sur la recherche : elles **ajoutent leur domaine au WHERE** (les records non autorisés sont simplement invisibles). Un `browse` d'un id interdit puis lecture → `AccessError`.
- **Superutilisateur** (`sudo()` / `env.su = True`) : ACL et record rules **ignorées**.

| Utilisateur spécial | External ID | Remarque |
|---|---|---|
| `__system__` (OdooBot) | `base.user_root` (id 1) | Superutilisateur technique |
| Administrator | `base.user_admin` (id 2) | **Pas** superutilisateur : membre de `base.group_system` (Paramètres), soumis aux règles |
| Public | `base.public_user` | Visiteur non connecté du site |

Groupes de base à connaître :

| Groupe | Rôle |
|---|---|
| `base.group_user` | Utilisateur interne (back-office) |
| `base.group_portal` | Utilisateur portail (client/fournisseur externe) |
| `base.group_public` | Visiteur public |
| `base.group_system` | Paramètres (administration) |
| `base.group_erp_manager` | Droits d'accès (gestion des utilisateurs) |
| `base.group_multi_company` | Fonctionnalités multi-société visibles |
| `base.group_no_one` | « Fonctionnalités techniques » : éléments visibles uniquement en mode debug |

---

## 2. Groups et `res.groups`

### 2.1 Définition

Un **groupe** est un ensemble d'utilisateurs auquel on attache des ACL, des record rules, des menus, des vues et des champs. Les droits d'un utilisateur sont **l'union** des droits de ses groupes (ACL additives).

`implied_ids` : appartenir à un groupe implique d'appartenir aux groupes impliqués (ex. Manager ⇒ User). Cela crée une hiérarchie.

### 2.2 Changements Odoo 19

| ≤ 18 | 19.0 |
|---|---|
| `res.groups.category_id` → `ir.module.category` | `res.groups.privilege_id` → **`res.groups.privilege`** (qui porte lui-même `category_id`) |
| `res.groups.users` | `res.groups.user_ids` (+ `all_user_ids` incluant les implications) |
| `res.users.groups_id` | `res.users.group_ids` (+ `all_group_ids`) |
| `ir.ui.menu` / actions : `groups_id` | `group_ids` |

Le **privilège** sert à présenter les groupes d'une application sous forme de **sélection exclusive** dans la fiche utilisateur (ex. Library : *User* / *Administrator*).

### 2.3 Exemple complet (`security/library_security.xml`)

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
    <!-- Catégorie d'application (regroupement dans la fiche utilisateur) -->
    <record id="module_category_library" model="ir.module.category">
        <field name="name">Library</field>
        <field name="sequence">50</field>
    </record>

    <!-- Odoo 19 : le privilège relie les groupes à la catégorie -->
    <record id="res_groups_privilege_library" model="res.groups.privilege">
        <field name="name">Library</field>
        <field name="category_id" ref="module_category_library"/>
    </record>

    <record id="group_library_user" model="res.groups">
        <field name="name">User</field>
        <field name="privilege_id" ref="res_groups_privilege_library"/>
        <!-- Un bibliothécaire est un utilisateur interne -->
        <field name="implied_ids" eval="[(4, ref('base.group_user'))]"/>
    </record>

    <record id="group_library_manager" model="res.groups">
        <field name="name">Administrator</field>
        <field name="privilege_id" ref="res_groups_privilege_library"/>
        <!-- Manager ⇒ User : hérite de tous ses droits -->
        <field name="implied_ids" eval="[(4, ref('group_library_user'))]"/>
        <!-- L'admin reçoit automatiquement le groupe -->
        <field name="user_ids" eval="[(4, ref('base.user_root')), (4, ref('base.user_admin'))]"/>
    </record>
</odoo>
```

### 2.4 Tester l'appartenance

```python
if self.env.user.has_group('library_mgmt.group_library_manager'):
    ...
```

### 2.5 Erreurs fréquentes

- Utiliser `category_id`, `users` ou `groups_id` dans du XML Odoo 19 → erreur de chargement (champ inexistant).
- Oublier `implied_ids` vers `base.group_user` → les utilisateurs ne voient pas les menus de base.
- Définir les groupes **après** le CSV dans le manifest → `External ID not found`.

---

## 3. Access Rights : `ir.model.access.csv`

### 3.1 Format

```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_library_book_user,library.book.user,model_library_book,group_library_user,1,0,0,0
access_library_book_manager,library.book.manager,model_library_book,group_library_manager,1,1,1,1
access_library_loan_user,library.loan.user,model_library_loan,group_library_user,1,1,1,0
access_library_loan_manager,library.loan.manager,model_library_loan,group_library_manager,1,1,1,1
access_library_tag_user,library.tag.user,model_library_tag,group_library_user,1,0,0,0
access_library_tag_manager,library.tag.manager,model_library_tag,group_library_manager,1,1,1,1
access_library_loan_return_wizard,library.loan.return.wizard,model_library_loan_return_wizard,group_library_user,1,1,1,1
access_library_book_portal,library.book.portal,model_library_book,base.group_portal,1,0,0,0
```

### 3.2 Explication des colonnes

| Colonne | Contenu |
|---|---|
| `id` | External ID de la ligne d'ACL |
| `name` | Libellé (convention `model.group`) |
| `model_id:id` | External ID du modèle : **`model_` + `_name` avec `.` → `_`** (généré automatiquement) |
| `group_id:id` | Groupe ; **vide = s'applique à tous les utilisateurs** (y compris portail/public) |
| `perm_*` | 1 / 0 |

Le suffixe `:id` indique qu'on fournit un external ID (résolu en id de base).

### 3.3 Fonctionnement interne

- Sans **aucune** ACL, un modèle est inaccessible à tous sauf au superutilisateur (warning au chargement : *« The model library.book has no access rules »*).
- Les ACL sont **additives** : il suffit d'un groupe donnant le droit.
- Elles sont mises en cache (`ir.model.access._get_allowed_models`).

> Note version : sur **Odoo Online saas-19.4**, ACL et record rules fusionnent dans un modèle `ir.access`. **Ce n'est pas le cas en 19.0** : on garde `ir.model.access.csv` + `ir.rule`.

---

## 4. Permissions CRUD

| Permission | Méthodes ORM concernées |
|---|---|
| `perm_read` | `search`, `read`, `browse` + lecture de champs, `search_count`, `_read_group` |
| `perm_write` | `write` (et affectation de champs) |
| `perm_create` | `create`, `copy` |
| `perm_unlink` | `unlink` |

**Exemple de matrice** pour le module :

| Modèle | User (lecture/écriture/création/suppression) | Manager |
|---|---|---|
| `library.book` | R | CRUD |
| `library.loan` | R W C | CRUD |
| `library.tag` | R | CRUD |
| wizard retour | CRUD | (impliqué) |

---

## 5. Record Rules (`ir.rule`)

### 5.1 Définition

Une record rule est un **domaine** appliqué aux opérations sur un modèle pour un ensemble de groupes (ou pour tous si global). Elle filtre **quels enregistrements** sont accessibles.

### 5.2 Exemple

```xml
<odoo>
    <data noupdate="1">
        <!-- Un bibliothécaire ne voit / modifie que les prêts qu'il gère -->
        <record id="library_loan_rule_user" model="ir.rule">
            <field name="name">Library Loan: own loans</field>
            <field name="model_id" ref="model_library_loan"/>
            <field name="domain_force">[('user_id', '=', user.id)]</field>
            <field name="groups" eval="[(4, ref('group_library_user'))]"/>
            <field name="perm_read" eval="True"/>
            <field name="perm_write" eval="True"/>
            <field name="perm_create" eval="True"/>
            <field name="perm_unlink" eval="True"/>
        </record>

        <!-- Le manager voit tout : règle "toujours vraie" qui OUVRE l'accès -->
        <record id="library_loan_rule_manager" model="ir.rule">
            <field name="name">Library Loan: all loans</field>
            <field name="model_id" ref="model_library_loan"/>
            <field name="domain_force">[(1, '=', 1)]</field>
            <field name="groups" eval="[(4, ref('group_library_manager'))]"/>
        </record>

        <!-- Règle GLOBALE (sans groupe) : multi-société -->
        <record id="library_loan_rule_company" model="ir.rule">
            <field name="name">Library Loan: multi-company</field>
            <field name="model_id" ref="model_library_loan"/>
            <field name="global" eval="True"/>
            <field name="domain_force">[('company_id', 'in', company_ids)]</field>
        </record>

        <!-- Portail : un membre ne voit que ses propres prêts -->
        <record id="library_loan_rule_portal" model="ir.rule">
            <field name="name">Library Loan: portal own</field>
            <field name="model_id" ref="model_library_loan"/>
            <field name="domain_force">[('member_id', 'child_of', [user.commercial_partner_id.id])]</field>
            <field name="groups" eval="[(4, ref('base.group_portal'))]"/>
            <field name="perm_write" eval="False"/>
            <field name="perm_create" eval="False"/>
            <field name="perm_unlink" eval="False"/>
        </record>
    </data>
</odoo>
```

Variables disponibles dans `domain_force` : `user` (record `res.users`, en sudo), `company_id` (id de la société active), `company_ids` (ids des sociétés autorisées), `time`.

### 5.3 Combinaison des règles (à connaître par cœur)

```
Règles GLOBALES (sans groupe)  → combinées en AND  (elles RESTREIGNENT toujours)
Règles de GROUPE               → combinées en OR   (pour les groupes de l'utilisateur)
Résultat = GLOBAL_1 AND GLOBAL_2 AND … AND (GROUPE_1 OR GROUPE_2 OR …)
```

Conséquences :

- Une règle de groupe ne peut **pas** élargir au-delà d'une règle globale.
- Pour qu'un manager voie tout alors qu'une règle de groupe « user » restreint, on ajoute une règle de groupe manager `[(1, '=', 1)]` : comme le manager est aussi « user » (implied), les deux règles sont en OR → tout est visible.
- Les `perm_*` d'une règle indiquent **à quelles opérations elle s'applique** (et non ce qu'elle autorise). Une règle avec `perm_write=False` ne s'applique pas aux écritures.

### 5.4 Erreurs fréquentes

- Croire qu'une règle de groupe peut contourner une règle globale.
- Oublier la règle manager → le manager ne voit que ses prêts.
- Règle utilisant un champ non stocké → erreur (le domaine est traduit en SQL ; seuls les champs stockés ou avec `search=` fonctionnent).
- Règles très coûteuses (`child_of` sur de grosses hiérarchies, chemins pointés multiples) → lenteurs sur **toutes** les requêtes.
- Mettre les règles hors `noupdate` → les personnalisations client sont écrasées au `-u` (choix à faire consciemment).

---

## 6. ACL vs Record Rules

| | ACL (`ir.model.access`) | Record Rules (`ir.rule`) |
|---|---|---|
| Granularité | **Modèle** entier | **Enregistrement** (ligne) |
| Question | « Peut-il lire/écrire ce *type* d'objet ? » | « Peut-il lire/écrire *ces* objets-là ? » |
| Combinaison | Union (additive) | Globales en AND, de groupe en OR |
| Sans configuration | Accès **refusé** | Accès **autorisé** (pas de restriction) |
| Définition | CSV | XML (`ir.rule`) |
| Effet sur search | Erreur si pas de droit read | Filtrage silencieux |
| Ignorées en sudo | Oui | Oui |

**Les deux sont nécessaires** : ACL d'abord, puis record rules.

---

## 7. Permissions sur les champs

```python
class LibraryBook(models.Model):
    _inherit = 'library.book'

    purchase_price = fields.Monetary(groups='library_mgmt.group_library_manager')
    supplier_ref = fields.Char(groups='library_mgmt.group_library_manager,base.group_system')
```

- Le champ est **retiré des vues** pour les autres utilisateurs (`get_views` filtre l'arch).
- Toute **lecture/écriture** du champ par un utilisateur hors groupe lève `AccessError` (même via RPC).
- Plusieurs groupes séparés par des virgules = OU. Préfixe `!` = « sauf ce groupe ».

À distinguer de `groups` dans une **vue** (`<field name="x" groups="..."/>`) : simple masquage visuel, le champ reste lisible via RPC.

---

## 8. Multi-société

```python
class LibraryLoan(models.Model):
    _inherit = 'library.loan'
    _check_company_auto = True       # active la vérification automatique

    company_id = fields.Many2one('res.company', required=True,
                                 default=lambda self: self.env.company)
    book_id = fields.Many2one('library.book', check_company=True)
```

- `check_company=True` + `_check_company_auto = True` : à la création/écriture, l'ORM vérifie que le livre appartient à la même société que le prêt (ou n'a pas de société) → sinon `UserError`.
- `check_company` ajoute aussi automatiquement un domaine sur le champ dans l'UI.
- Règle globale type : `[('company_id', 'in', company_ids)]` (ou `['|', ('company_id', '=', False), ('company_id', 'in', company_ids)]` pour les records partagés).
- En code : `self.with_company(company)` change la société active ; `self.env.companies` = sociétés cochées.

---

## 9. `sudo()` et ses risques

### 9.1 Ce que fait `sudo()`

`records.sudo()` renvoie le même recordset avec un environnement `su=True` : **ACL, record rules et contrôle des champs `groups` sont ignorés**. L'utilisateur (`env.user`, `env.uid`) **ne change pas** : `create_uid`/`write_uid` restent l'utilisateur réel.

```python
# Légitime : lire un paramètre système que l'utilisateur ne peut pas lire
max_loans = int(self.env['ir.config_parameter'].sudo().get_param('library.max_loans', 3))

# Légitime : créer un enregistrement technique (log) sur lequel l'utilisateur n'a pas de droit
self.env['library.audit.log'].sudo().create({'loan_id': self.id, 'action': 'return'})
```

### 9.2 Risques

| Risque | Exemple |
|---|---|
| **Escalade de privilèges** | Controller public qui fait `request.env['library.loan'].sudo().browse(int(kw['id']))` et renvoie les données → n'importe qui lit n'importe quel prêt (IDOR) |
| Fuite multi-société | `sudo().search([])` retourne les records de toutes les sociétés |
| Propagation du sudo | Un recordset sudo **reste** sudo : les records liés (`loan.sudo().member_id`) sont aussi en sudo, et toute la suite du code aussi |
| Écritures non contrôlées | `sudo().write(vals)` avec des `vals` venant de l'utilisateur → il peut modifier n'importe quel champ |

### 9.3 Bonnes pratiques

```python
# ❌ Mauvais : sudo sur des données contrôlées par l'utilisateur, sans vérification
@http.route('/library/loan/<int:loan_id>', auth='public')
def loan(self, loan_id):
    loan = request.env['library.loan'].sudo().browse(loan_id)
    return request.render('library_mgmt.loan_page', {'loan': loan})

# ✅ Bon : vérifier l'accès avec l'utilisateur réel, ou un jeton
@http.route('/my/loans/<int:loan_id>', auth='user')
def my_loan(self, loan_id):
    loan = request.env['library.loan'].browse(loan_id)
    loan.check_access('read')                       # lève AccessError si interdit
    return request.render('library_mgmt.loan_page', {'loan': loan})
```

- Limiter `sudo()` au **plus petit périmètre** (une ligne), jamais sur tout le traitement.
- Revenir à l'utilisateur normal : `records.sudo(False)`.
- Ne jamais passer directement des données utilisateur à un `sudo().write/create`.
- Commenter **pourquoi** chaque `sudo()` est nécessaire.

---

## 10. Vérification des accès dans le code

API **Odoo 18+/19** (remplace `check_access_rights` + `check_access_rule`) :

| Méthode | Retour | Usage |
|---|---|---|
| `records.check_access(operation)` | None ou **lève `AccessError`** | Vérifier ACL + record rules pour `'read'`, `'write'`, `'create'`, `'unlink'` |
| `records.has_access(operation)` | `bool` | Tester sans exception |
| `records._filtered_access(operation)` | recordset | Ne garder que les records accessibles |
| `self.env.user.has_group(xmlid)` | `bool` | Appartenance à un groupe |
| `self.env.is_admin()` / `is_system()` | `bool` | Admin / paramètres |
| `record._check_company()` | — | Cohérence multi-société |

```python
def action_force_return(self):
    """Action réservée aux managers, même si le bouton est masqué dans la vue."""
    if not self.env.user.has_group('library_mgmt.group_library_manager'):
        raise AccessError(self.env._("Only library managers can force a return."))
    self.check_access('write')
    self.sudo()._do_force_return()      # sudo limité à l'opération interne

def _do_force_return(self):
    self.write({'state': 'returned', 'date_returned': fields.Date.context_today(self)})

def get_visible_loans(self, loan_ids):
    loans = self.browse(loan_ids).exists()
    return loans._filtered_access('read')
```

---

## 11. Méthodes publiques et controllers

### 11.1 Méthodes de modèle exposées en RPC

**Toute méthode dont le nom ne commence pas par `_`** est appelable à distance (web client, JSON-2) par un utilisateur ayant accès au modèle (et aux records). Les ACL/record rules s'appliquent aux opérations ORM **à l'intérieur**, mais pas à la logique : si la méthode fait un `sudo()`, la protection disparaît.

Règles :

1. Les helpers internes commencent par `_` → non appelables en RPC.
2. Odoo 19 : `@api.private` pour une méthode publique en Python mais **interdite en RPC**.
3. Les méthodes de boutons (`action_*`) **valident** l'état et les droits.
4. Ne jamais faire confiance aux arguments (ids, vals) : un attaquant peut appeler la méthode avec n'importe quels paramètres.

```python
from odoo import api, models

class LibraryLoan(models.Model):
    _inherit = 'library.loan'

    def action_confirm(self):           # appelable en RPC (bouton)
        ...

    def _compute_fine_amount(self):     # privée : non appelable en RPC
        ...

    @api.private
    def recompute_all_fines(self):      # utilisable par d'autres modules, pas en RPC
        ...
```

### 11.2 Controllers

| Paramètre `@http.route` | Bonnes pratiques |
|---|---|
| `auth='user'` | Utilisateur connecté : les droits de l'utilisateur s'appliquent |
| `auth='public'` | Visiteur possible (utilisateur public) : **ne jamais** faire de `sudo()` sur des ids fournis sans contrôle (jeton d'accès, `portal.mixin`) |
| `auth='none'` | Aucune base/utilisateur (rare : endpoints techniques) |
| `auth='bearer'` | Authentification par jeton API dans le header `Authorization` |
| `csrf=True` | Actif par défaut pour `type='http'` en POST ; ne le désactiver que pour les webhooks authentifiés autrement |
| `methods=['POST']` | Restreindre les méthodes HTTP |

---

## 12. Injection SQL et XSS

### 12.1 Injection SQL

```python
# ❌ DANGEREUX : concaténation
self.env.cr.execute("SELECT id FROM library_book WHERE name = '%s'" % name)
self.env.cr.execute(f"SELECT id FROM library_book WHERE name = '{name}'")

# ✅ Paramètres psycopg2
self.env.cr.execute("SELECT id FROM library_book WHERE name = %s", (name,))

# ✅ Odoo 17+ : objet SQL (paramètres + identifiants sûrs)
from odoo.tools import SQL
self.env.cr.execute(SQL(
    "SELECT id FROM %s WHERE %s = %s",
    SQL.identifier('library_book'), SQL.identifier('name'), name,
))
```

Rappel : le SQL brut **contourne** ACL et record rules → à réserver aux cas de performance, et à contrôler.

### 12.2 XSS

- QWeb : `t-out` **échappe** par défaut ; le contenu n'est rendu en HTML que s'il est de type `Markup` (`markupsafe`). `t-raw` est **supprimé** (depuis 15/16).
- `fields.Html(sanitize=True)` (défaut) nettoie le HTML saisi. Ne désactiver `sanitize` que pour des champs réservés aux administrateurs.
- Ne jamais construire du HTML par concaténation avec des données utilisateur ; utiliser `markupsafe.Markup` + `escape` :

```python
from markupsafe import Markup, escape
body = Markup("<p>Loan of <b>%s</b> returned.</p>") % self.book_id.name   # %s est échappé
self.message_post(body=body)
```

### 12.3 Autres points

- `safe_eval` (et non `eval`) pour évaluer des expressions saisies (domaines, code de server action).
- Ne pas exposer de messages d'erreur internes (traceback) sur le site public.
- `list_db = False`, `admin_passwd` fort, `dbfilter` en production.

---

## 13. Bonnes pratiques

1. **Toujours** définir une ACL pour chaque modèle (y compris wizards et modèles techniques).
2. Concevoir les groupes par **rôle** (User / Manager), hiérarchisés par `implied_ids`.
3. Record rules : globales pour l'isolation (société), de groupe pour la visibilité par rôle ; tester avec un utilisateur non admin.
4. Ne jamais compter sur la vue (`groups`, `invisible`, domaine d'action) pour sécuriser.
5. `sudo()` minimal, justifié, jamais sur des paramètres utilisateur non vérifiés.
6. Méthodes internes préfixées `_` ou `@api.private`.
7. SQL paramétré ou objet `SQL` ; jamais de f-string.
8. Contrôles explicites (`check_access`, `has_group`) dans les méthodes sensibles.
9. Tests unitaires avec `with_user(user_non_admin)` pour valider les droits (voir 06).
10. Contrôleurs publics : jetons d'accès (`portal.mixin`, `access_token`) plutôt que des ids devinables.

---

## 14. Questions d'entretien

**1. Quelle est la différence entre ACL et record rules ?**
Les ACL donnent ou non l'accès à un modèle entier par opération CRUD, de façon additive entre groupes. Les record rules filtrent quels enregistrements sont accessibles par un domaine ; globales en AND, de groupe en OR.

**2. Un utilisateur a une ACL de lecture mais ne voit aucun enregistrement. Pourquoi ?**
Une record rule (globale ou de groupe) filtre les records : par exemple règle multi-société, ou règle « propres records » sans règle élargie pour son groupe.

**3. Un modèle n'a aucune ligne dans `ir.model.access.csv`. Que se passe-t-il ?**
Personne, à part le superutilisateur, ne peut y accéder ; Odoo affiche un warning au chargement du module.

**4. Une règle de groupe peut-elle donner accès à des records exclus par une règle globale ?**
Non. Les règles globales sont toujours appliquées en AND.

**5. Que fait `sudo()` exactement ?**
Il retourne le recordset avec `su=True` : ACL, record rules et restrictions `groups` des champs sont ignorées. L'utilisateur courant ne change pas.

**6. Quels sont les dangers de `sudo()` ?**
Escalade de privilèges, fuite de données (y compris inter-sociétés), propagation du mode sudo aux records liés et à la suite du traitement.

**7. Comment vérifier dans le code qu'un utilisateur peut modifier un record (Odoo 19) ?**
`record.check_access('write')` (lève une exception) ou `record.has_access('write')` (booléen).

**8. Le bouton est masqué avec `groups` : la méthode est-elle protégée ?**
Non. Elle reste appelable par RPC ; il faut vérifier les droits dans la méthode ou la rendre privée.

**9. Comment restreindre un champ à un groupe ?**
`groups='module.group_x'` sur la définition du champ en Python : il disparaît des vues et devient inaccessible en lecture/écriture pour les autres.

**10. Qu'est-ce qui change pour les groupes en Odoo 19 ?**
`category_id` remplacé par `privilege_id` (`res.groups.privilege`), `users` → `user_ids`, `res.users.groups_id` → `group_ids`, `groups_id` → `group_ids` sur menus et actions.

**11. Comment éviter l'injection SQL ?**
Utiliser l'ORM ; sinon requêtes paramétrées (`%s` + tuple) ou l'objet `odoo.tools.SQL`, jamais de formatage de chaîne.

**12. Comment protéger une route publique qui affiche un document ?**
Avec un jeton d'accès vérifié (`portal.mixin` / `_document_check_access`) ou `auth='user'` + `check_access('read')`, jamais `sudo().browse(id)` direct.

---

### Références officielles

- Security in Odoo : https://www.odoo.com/documentation/19.0/developer/reference/backend/security.html
- Tutoriel Security (chapitre 4 et « Restrict access to data ») : https://www.odoo.com/documentation/19.0/developer/tutorials/restrict_data_access.html
- Web Controllers (auth, csrf) : https://www.odoo.com/documentation/19.0/developer/reference/backend/http.html
- Changelog ORM (`check_access`, `@api.private`) : https://www.odoo.com/documentation/19.0/developer/reference/backend/orm/changelog.html

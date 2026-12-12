# 08 — Préparation à l'entretien technique Odoo 19

> **Contenu** : 60 questions techniques avec réponses détaillées, 20 questions avancées, 10 exercices de lecture/correction de code, 5 exercices de conception de module, 10 questions sur les bonnes pratiques et erreurs fréquentes, puis un plan de révision sur 3 jours.
>
> **Conseil** : entraînez-vous à répondre **à voix haute** en 30 à 90 secondes : définition → comment ça marche → exemple concret → piège à éviter.

## Table des matières

- [A. 60 questions techniques](#a-60-questions-techniques)
  - [A1. Architecture et modules (1–10)](#a1-architecture-et-modules)
  - [A2. ORM et modèles (11–30)](#a2-orm-et-modèles)
  - [A3. Vues et XML (31–42)](#a3-vues-et-xml)
  - [A4. Sécurité (43–50)](#a4-sécurité)
  - [A5. Développement avancé (51–60)](#a5-développement-avancé)
- [B. 20 questions avancées](#b-20-questions-avancées)
- [C. 10 exercices de lecture et correction de code](#c-10-exercices-de-lecture-et-correction-de-code)
- [D. 5 exercices de conception de module](#d-5-exercices-de-conception-de-module)
- [E. 10 questions bonnes pratiques / erreurs fréquentes](#e-10-questions-bonnes-pratiques--erreurs-fréquentes)
- [F. Plan de révision sur 3 jours](#f-plan-de-révision-sur-3-jours)
- [G. Questions à poser au recruteur](#g-questions-à-poser-au-recruteur)

---

## A. 60 questions techniques

### A1. Architecture et modules

**1. Décrivez l'architecture d'Odoo.**
Application web 3 tiers. Le client (framework JavaScript **OWL**) affiche des vues décrites en XML et appelle le serveur en JSON-RPC. Le serveur Python comprend la couche HTTP (Werkzeug, controllers `@http.route`), la couche métier (modèles des addons) et l'**ORM** (mapping, cache, sécurité, transactions). PostgreSQL stocke données et métadonnées (vues, menus, droits sont eux-mêmes des enregistrements). Tout est découpé en **modules** qui ajoutent ou étendent modèles, vues, données et règles.

**2. Qu'est-ce qu'un module Odoo, au minimum ?**
Un dossier dans l'`addons_path` contenant un `__init__.py` et un `__manifest__.py`. Le manifest décrit nom, version, licence, dépendances et fichiers de données ; le `__init__.py` importe le code Python.

**3. Quel est le rôle de `addons_path` ?**
C'est la liste ordonnée des répertoires dans lesquels Odoo cherche les modules. Si deux dossiers contiennent un module du même nom, le premier gagne. Pour Enterprise, le dossier `enterprise` est placé en tête.

**4. Que contient le manifest et quelles clés sont essentielles ?**
`name`, `version` (`19.0.x.y.z`), `license` (LGPL-3 pour un module Community), `depends`, `data` (ordre de chargement significatif), `demo`, `assets`, `application`, `auto_install`, `installable`, éventuellement `external_dependencies` et les hooks (`pre_init_hook`, `post_init_hook`, `uninstall_hook`).

**5. Pourquoi l'ordre des fichiers dans `data` compte-t-il ?**
Les fichiers sont chargés séquentiellement ; une référence (`ref`, `%(xml_id)d`) doit exister au moment du chargement. On charge donc les groupes, puis les ACL, puis les données, les vues/actions, puis les menus.

**6. Que se passe-t-il à l'installation d'un module ?**
Résolution des dépendances, import du code Python, construction des modèles dans le Registry, création/mise à jour des tables (`_auto_init`), enregistrement dans `ir.model`/`ir.model.fields`, chargement des fichiers data (avec création des external IDs), démo si demandée, hooks, puis tests si `--test-enable`.

**7. Différence entre `-i` et `-u` ?**
`-i` installe. `-u` met à jour un module installé : met à jour le schéma (nouvelles colonnes), recharge les fichiers data (sauf records `noupdate`), supprime les records retirés du XML. Le code Python est relu au redémarrage du serveur.

**8. Qu'est-ce qu'un external ID ?**
Identifiant stable `module.nom` stocké dans `ir.model.data` qui relie un enregistrement à sa définition XML/CSV. Il permet la mise à jour idempotente des données et les références (`env.ref('module.nom')`).

**9. Qu'est-ce qu'un module `auto_install` ?**
Un module installé automatiquement quand toutes ses dépendances sont installées. C'est le mécanisme des modules pont (ex. `sale_stock`).

**10. Community vs Enterprise ?**
Même framework. Community est LGPL-3 ; Enterprise ajoute un dépôt propriétaire (OEEL-1) : Studio, vues Gantt/Map/Cohort/Grid, comptabilité complète, Documents, Sign, Helpdesk, etc. Un module destiné à Community ne doit pas dépendre d'un module Enterprise.

### A2. ORM et modèles

**11. Différence entre `Model`, `TransientModel` et `AbstractModel` ?**
`Model` : table permanente. `TransientModel` : table dont les données sont purgées automatiquement (wizards). `AbstractModel` : pas de table, sert de mixin ou de modèle de rapport.

**12. Que fait `_inherit` sans `_name` ?**
Il étend le modèle existant « en place » : champs et méthodes ajoutés sont visibles par tous les utilisateurs du modèle.

**13. Que fait `_inherit` avec un `_name` différent ?**
Héritage par prototype : un **nouveau** modèle avec sa propre table, qui copie champs et méthodes du parent. Le parent n'est pas modifié.

**14. Qu'est-ce que `_inherits` ?**
Héritage par délégation : le modèle enfant a un Many2one obligatoire vers le parent et expose ses champs de manière transparente ; les valeurs restent stockées dans la table du parent. Exemple : `res.users` → `res.partner`, `product.product` → `product.template`.

**15. Qu'est-ce qu'un recordset ?**
Une collection ordonnée d'ids d'un même modèle liée à un environnement. Les méthodes s'exécutent sur des recordsets ; un record est un recordset de taille 1. Les valeurs sont dans le cache de l'environnement.

**16. Qu'est-ce que `self.env` ?**
L'environnement : curseur (`cr`), utilisateur (`uid`, `user`), contexte, mode superutilisateur (`su`), société(s) active(s), et accès aux modèles via `env['model']`.

**17. Comment modifier le contexte ?**
`records.with_context(key=value)` (fusion) ou `with_context({...})` (remplacement). Le contexte est immuable : on ne peut pas faire `env.context['x'] = 1`.

**18. Différence entre `browse` et `search` ?**
`browse(ids)` construit un recordset sans requête et sans vérification d'existence. `search(domain)` exécute un SELECT filtré par le domaine **et** les record rules.

**19. Différence entre `read()` et l'accès aux champs ?**
`read` renvoie des dictionnaires sérialisables (APIs) ; l'accès aux champs utilise le cache et le prefetch et renvoie des recordsets pour les relations. Dans le code métier, on accède aux champs.

**20. Pourquoi `@api.model_create_multi` ?**
`create` reçoit une liste de dictionnaires pour insérer en lot. C'est la signature standard de toute surcharge de `create`.

**21. Comment empêcher la suppression d'un record selon une condition ?**
Méthode décorée `@api.ondelete(at_uninstall=False)` qui lève `UserError`. Cela n'empêche pas la désinstallation du module, contrairement à une surcharge de `unlink`.

**22. Différence entre `filtered`, `mapped`, `sorted` ?**
`filtered` garde les records vérifiant une condition (en mémoire), `mapped` extrait des valeurs (liste) ou des records liés (recordset dédoublonné), `sorted` trie (par défaut selon `_order`).

**23. Différence entre `@api.depends` et `@api.onchange` ?**
`depends` déclare les dépendances d'un champ calculé, recalculé côté serveur dans tous les contextes (UI, import, API). `onchange` ne s'exécute que dans le formulaire, sur un record virtuel, sans écriture en base.

**24. Quand stocker un champ calculé ?**
Quand il faut le rechercher, trier, grouper, agréger, ou qu'il est coûteux et souvent lu ; à condition qu'il ne dépende que de champs (pas de la date du jour ni de l'utilisateur) et que ses dépendances ne provoquent pas de recalculs massifs.

**25. Comment filtrer sur un champ calculé non stocké ?**
En définissant une méthode `search=` qui traduit la condition en domaine.

**26. Qu'est-ce qu'un champ `related` ?**
Un champ calculé qui suit un chemin (`related='partner_id.email'`). Par défaut non stocké, non copié, en lecture seule, calculé en mode superutilisateur. `store=True` permet de le rechercher/grouper.

**27. Comment déclarer une contrainte d'unicité en Odoo 19 ?**
`_name_uniq = models.Constraint('UNIQUE(name)', 'message')`. `_sql_constraints` n'est plus supporté en 19 (ignoré avec un avertissement).

**28. Différence contrainte SQL / `@api.constrains` ?**
SQL : vérifiée par PostgreSQL, fiable même en SQL direct, performante, limitée à UNIQUE/CHECK/EXCLUDE. Python : logique arbitraire, mais vérifiée seulement via l'ORM et seulement si un champ listé est modifié ; pas de chemins pointés.

**29. Qu'est-ce que le prefetching ?**
Lorsqu'on lit un champ sur un record, l'ORM charge ce champ (et les autres champs simples stockés) pour tous les records du recordset d'origine en une requête, évitant le N+1.

**30. Comment les transactions fonctionnent-elles ?**
Une transaction par requête HTTP (ou par exécution de cron) en REPEATABLE READ ; commit à la fin, rollback en cas d'exception ; rejeu automatique en cas de conflit de sérialisation. `cr.savepoint()` permet d'annuler une partie du travail.

### A3. Vues et XML

**31. Quels types de vues existent en Community ?**
form, list, search, kanban, calendar, pivot, graph, activity, hierarchy. Enterprise ajoute gantt, map, cohort, grid.

**32. Comment rendre un champ invisible selon une condition en Odoo 19 ?**
`invisible="state != 'draft'"`. `attrs` et `states` ont été supprimés en 17.

**33. `<tree>` ou `<list>` ?**
`<list>` depuis 18.0, et `view_mode="list,form"`.

**34. Comment hériter d'une vue ?**
Créer un `ir.ui.view` avec `inherit_id` vers la vue parente, et des instructions `<xpath expr="..." position="...">` ou le raccourci `<field name="x" position="after">`.

**35. Positions XPath possibles ?**
`inside`, `after`, `before`, `replace`, `attributes`, `move`.

**36. Différence entre vue `extension` et `primary` ?**
`extension` modifie la vue parente partout ; `primary` crée une nouvelle vue dérivée, sans toucher au parent, souvent utilisée par une action précise.

**37. Différence bouton `type="object"` / `type="action"` ?**
`object` appelle une méthode Python du modèle (après sauvegarde du record) ; `action` exécute une action identifiée par son external ID `%(module.xml_id)d`.

**38. Qu'est-ce qu'une `ir.actions.act_window` ?**
Une action qui ouvre un modèle dans des vues : `res_model`, `view_mode`, `domain`, `context`, `target`, `view_id`, `search_view_id`, `path` (18+).

**39. Comment préremplir un champ à la création depuis une action ?**
Clé `default_<champ>` dans le contexte de l'action ou du bouton.

**40. Comment activer un filtre par défaut ?**
`search_default_<nom_du_filtre>: 1` dans le contexte de l'action.

**41. À quoi sert le domaine d'un champ Many2one dans une vue ?**
À filtrer les choix proposés à l'utilisateur dans ce formulaire. Ce n'est pas une sécurité.

**42. Comment afficher le chatter en 19 ?**
Hériter de `mail.thread` (et `mail.activity.mixin`), dépendre de `mail`, et mettre `<chatter/>` à la fin du `<form>`.

### A4. Sécurité

**43. Quels sont les niveaux de sécurité d'Odoo ?**
Groupes ; ACL par modèle (`ir.model.access`) ; record rules par enregistrement (`ir.rule`) ; restrictions sur les champs (`groups=`) ; contrôles explicites dans le code.

**44. Format de `ir.model.access.csv` ?**
`id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink`. `model_id:id` = `model_` + nom technique avec underscores. Groupe vide = tous les utilisateurs.

**45. Comment se combinent les record rules ?**
Les règles globales (sans groupe) sont combinées en AND ; les règles de groupe en OR entre elles ; le résultat global est `GLOBALES AND (GROUPE_1 OR GROUPE_2 …)`.

**46. Différence ACL / record rules ?**
ACL = accès au modèle par opération (additif) ; record rules = quels enregistrements (domaine). Sans ACL : accès refusé ; sans record rule : pas de restriction.

**47. Que fait `sudo()` et quels sont ses risques ?**
Ignore ACL, record rules et `groups` des champs, sans changer l'utilisateur. Risques : escalade de privilèges, fuites inter-sociétés, propagation du mode sudo aux records liés.

**48. Comment vérifier les droits dans le code (Odoo 18/19) ?**
`check_access(op)` (lève `AccessError`), `has_access(op)` (bool), `_filtered_access(op)` (recordset), `env.user.has_group(xmlid)`.

**49. Qu'est-ce qui change pour les groupes en 19 ?**
`res.groups.privilege` remplace la catégorie directe (`privilege_id`), `users` → `user_ids`, `res.users.groups_id` → `group_ids`, `groups_id` → `group_ids` sur menus et actions.

**50. Les méthodes publiques sont-elles exposées ?**
Oui : toute méthode sans `_` est appelable par RPC par un utilisateur ayant accès au modèle. Les helpers doivent être préfixés `_` ou décorés `@api.private` (Odoo 19).

### A5. Développement avancé

**51. Comment fonctionne un wizard ?**
Un `TransientModel` affiché en popup (`target='new'`). Il récupère les records sélectionnés via `active_model`/`active_ids` dans le contexte (souvent dans `default_get`), et un bouton `type="object"` applique le traitement puis renvoie `ir.actions.act_window_close`.

**52. Comment numéroter automatiquement des documents ?**
Un `ir.sequence` (code, préfixe, padding) en `noupdate`, et `env['ir.sequence'].next_by_code('code')` dans `create`.

**53. Comment créer une tâche planifiée ?**
Un record `ir.cron` (`model_id`, `state='code'`, `code="model._cron_x()"`, `interval_number`, `interval_type`) en `noupdate`, appelant une méthode idempotente qui traite par lots. En 19 : `_commit_progress()` pour committer et suivre la progression ; plus de `numbercall`/`doall`.

**54. Comment créer un rapport PDF ?**
Une action `ir.actions.report` (`report_type='qweb-pdf'`, `report_name`) et un template QWeb utilisant `web.html_container`, `web.external_layout`, boucle sur `docs`. Optionnellement un modèle `report.<module>.<template>` avec `_get_report_values`.

**55. Comment exposer une URL ?**
Classe `http.Controller` avec `@http.route('/path', type='http'|'jsonrpc', auth='user'|'public'|'none'|'bearer', methods=..., csrf=...)`.

**56. Comment surcharger un controller ?**
Hériter de sa classe, redéfinir la méthode en la re-décorant avec `@http.route()` (sinon elle est dépubliée), appeler `super()`.

**57. Comment ajouter le suivi des modifications ?**
`_inherit = ['mail.thread']`, `tracking=True` sur les champs, `<chatter/>` dans la vue.

**58. Comment envoyer un e-mail ?**
Via un `mail.template` et `template.send_mail(res_id)` (mis en file et envoyé par le cron mail), ou `message_post` avec `subtype_xmlid='mail.mt_comment'` aux followers/partenaires.

**59. Comment importer des données de référence avec un module ?**
Fichiers XML ou CSV (nom du CSV = nom du modèle) listés dans `data`, avec external IDs pour permettre les mises à jour.

**60. Quelle API externe utiliser en Odoo 19 ?**
L'API **JSON-2** : `POST /json/2/<model>/<method>`, authentification par clé API (`Authorization: bearer`), une transaction par appel. XML-RPC/JSON-RPC sont dépréciés.

---

## B. 20 questions avancées

**B1. Comment le Registry construit-il la classe finale d'un modèle ?**
Pour chaque `_name`, il collecte les classes qui le définissent ou l'étendent dans l'ordre de chargement des modules (dépendances), et crée dynamiquement une classe dont la MRO enchaîne ces classes ; `super()` remonte donc vers les modules chargés avant. Les champs sont fusionnés (une redéclaration partielle modifie les attributs).

**B2. Comment fonctionne le mécanisme de recompute ?**
À la construction du registry, l'ORM construit un arbre de dépendances inverses. Lors d'un `write`, il détermine les records impactés (y compris via les relations inverses) et les marque « à recalculer » ; les champs stockés sont recalculés au flush (ou à la lecture), en lot. Les non stockés sont invalidés du cache.

**B3. Qu'est-ce que le flush et quand se produit-il ?**
L'envoi en SQL des écritures et recalculs en attente dans le cache. Automatiquement avant une recherche ou une requête ORM qui dépend de ces données, en fin de requête, avant `_read_group`, ou manuellement (`flush_all`, `flush_model`). Indispensable avant du SQL brut.

**B4. Que se passe-t-il en cas de mise à jour concurrente de la même ligne ?**
PostgreSQL (REPEATABLE READ) lève une erreur de sérialisation ; Odoo annule la transaction et rejoue la requête quelques fois. D'où l'importance de ne pas avoir d'effets de bord externes non transactionnels (utiliser `postcommit` ou une file).

**B5. Comment Odoo gère-t-il le multi-société ?**
`company_id` sur les modèles, `allowed_company_ids` dans le contexte, `env.company`/`env.companies`, record rules globales `[('company_id', 'in', company_ids)]`, `check_company=True` + `_check_company_auto` pour la cohérence des relations, `company_dependent` pour les valeurs par société (jsonb depuis 18).

**B6. Comment sont stockés les champs traduisibles ?**
En jsonb par langue depuis 16.0 ; l'ORM lit la clé de la langue du contexte, avec repli sur `en_US`.

**B7. Comment écrire une méthode `search` pour un champ calculé en 19 ?**
`def _search_x(self, operator, value)` retournant un domaine (liste ou `Domain`). Retourner `NotImplemented` pour les opérateurs non gérés. L'ORM normalise les domaines (`=` traité comme `in`) avant d'appeler la méthode.

**B8. Qu'apporte la classe `Domain` en 19 ?**
Une API objet pour construire, combiner (`&`, `|`, `~`), optimiser et parcourir des domaines, remplaçant `odoo.osv.expression` (déprécié). Elle permet aussi des domaines personnalisés et des dates dynamiques.

**B9. Différence `_read_group`, `formatted_read_group`, `read_group` ?**
`_read_group` (back-end) renvoie des tuples avec des recordsets pour les groupby relationnels ; `formatted_read_group` est l'API publique formatée utilisée par le client ; `read_group` est déprécié depuis 18.2.

**B10. Comment optimiser un champ calculé stocké qui dépend d'un champ très partagé ?**
Évaluer si le stockage est nécessaire ; sinon non stocké + `search=`. Sinon : `precompute=True` pour éviter un UPDATE à la création, related stocké indexé plutôt que compute, recalcul en lot par cron, éviter les dépendances profondes (`a.b.c.d`).

**B11. Comment rendre une méthode publique non appelable en RPC ?**
`@api.private` (18.2+/19), ou préfixe `_`.

**B12. Comment les crons s'exécutent-ils en mode multi-process ?**
Des workers cron dédiés (`max_cron_threads`) interrogent la table `ir_cron` et verrouillent la ligne du job (`FOR NO KEY UPDATE SKIP LOCKED`) pour qu'un seul worker l'exécute ; chaque job a sa propre transaction et ses limites de temps.

**B13. Comment Odoo évite-t-il les injections SQL dans l'ORM ?**
Les domaines sont traduits en SQL paramétré via l'objet `SQL` (17+), et les noms de colonnes/tables sont validés comme identifiants. Le SQL brut du développeur doit utiliser `SQL(...)` ou des paramètres psycopg2.

**B14. Comment fonctionne `check_company` ?**
Sur un Many2one `check_company=True`, si le modèle a `_check_company_auto = True`, l'ORM vérifie à la création/écriture que la société du record lié est compatible (même société ou aucune), et ajoute un domaine dans l'UI. Sinon `_check_company()` peut être appelé manuellement.

**B15. Comment migrer une donnée lors d'un renommage de champ ?**
Script `migrations/<version>/pre-migrate.py` qui renomme la colonne en SQL avant que l'ORM ne crée la nouvelle colonne (sinon l'ancienne colonne reste et la nouvelle est vide). Incrémenter la version du manifest.

**B16. Différence entre `env.su` et `env.uid == SUPERUSER_ID` ?**
`env.su` indique le mode superutilisateur (sudo) qui contourne les droits. `SUPERUSER_ID` (1, `__system__`) est un utilisateur technique ; `sudo()` ne change pas l'uid, et l'utilisateur admin (id 2) n'est pas superutilisateur.

**B17. Comment fonctionne l'onchange côté serveur ?**
Le client appelle `onchange()` avec les valeurs du formulaire et les champs modifiés ; le serveur construit un record `NewId` en mémoire, applique les méthodes `@api.onchange` et recalcule les champs calculés dépendants, puis renvoie les nouvelles valeurs et d'éventuels warnings. Rien n'est écrit.

**B18. Quels sont les risques d'un `related` vers des données sensibles ?**
Il est calculé en superutilisateur : un utilisateur peut voir via le related une valeur qu'il ne pourrait pas lire sur le modèle source. Restreindre avec `groups=` sur le related si nécessaire.

**B19. Comment fonctionne l'API JSON-2 côté transactions et sécurité ?**
Chaque appel `/json/2/<model>/<method>` s'exécute dans sa propre transaction, avec l'utilisateur associé à la clé API (ACL et record rules appliquées) ; les méthodes privées et `@api.private` ne sont pas appelables.

**B20. Comment déboguer une lenteur dans une vue liste ?**
Profiler (mode debug) ou `--log-handler=odoo.sql_db:DEBUG` : repérer les requêtes répétées (N+1 dans un compute non stocké affiché en liste), les record rules coûteuses, les `ilike` sans index trigram, les tris sur champs non indexés ; puis `EXPLAIN ANALYZE` dans PostgreSQL.

---

## C. 10 exercices de lecture et correction de code

Pour chaque extrait : **trouvez les problèmes avant de lire la correction**.

### C1. Compute

```python
total = fields.Float(compute='_compute_total', store=True)

def _compute_total(self):
    self.total = self.price * self.quantity
```

**Problèmes** : pas de `@api.depends` (valeur stockée jamais recalculée) ; pas de boucle (`Expected singleton` sur plusieurs records).

```python
@api.depends('price', 'quantity')
def _compute_total(self):
    for line in self:
        line.total = line.price * line.quantity
```

### C2. Create

```python
def create(self, vals):
    vals['reference'] = self.env['ir.sequence'].next_by_code('library.loan')
    super().create(vals)
```

**Problèmes** : pas de `@api.model_create_multi` (signature obsolète) ; pas de `return` (le create renvoie `None` → erreurs en cascade) ; écrase une référence éventuellement fournie.

```python
@api.model_create_multi
def create(self, vals_list):
    for vals in vals_list:
        if vals.get('reference', 'New') == 'New':
            vals['reference'] = self.env['ir.sequence'].next_by_code('library.loan') or 'New'
    return super().create(vals_list)
```

### C3. Vue obsolète

```xml
<tree>
    <field name="name"/>
    <field name="date_returned" attrs="{'invisible': [('state', '!=', 'returned')]}"/>
</tree>
```

**Problèmes** : `<tree>` (≤17) → `<list>` ; `attrs` supprimé en 17 ; dans une liste, masquer une cellule par ligne utilise `invisible`, et `state` doit être présent dans la vue.

```xml
<list>
    <field name="name"/>
    <field name="state" column_invisible="True"/>
    <field name="date_returned" invisible="state != 'returned'"/>
</list>
```

### C4. Contrainte SQL

```python
_sql_constraints = [
    ('isbn_uniq', 'unique(isbn)', 'ISBN must be unique'),
]
```

**Problème** : en Odoo 19, `_sql_constraints` est **ignoré** → aucune contrainte en base.

```python
_isbn_uniq = models.Constraint('UNIQUE(isbn)', 'ISBN must be unique.')
```

### C5. Injection SQL

```python
def find_books(self, title):
    self.env.cr.execute(f"SELECT id FROM library_book WHERE name ILIKE '%{title}%'")
    return self.browse([r[0] for r in self.env.cr.fetchall()])
```

**Problèmes** : injection SQL (f-string) ; contourne les record rules ; méthode publique appelable en RPC ; inutile car l'ORM sait le faire.

```python
def _find_books(self, title):
    return self.search([('name', 'ilike', title)])
```

### C6. sudo dans un controller

```python
@http.route('/loan/<int:loan_id>', type='http', auth='public')
def loan(self, loan_id):
    loan = request.env['library.loan'].sudo().browse(loan_id)
    return request.render('library_mgmt.loan_page', {'loan': loan})
```

**Problèmes** : IDOR : n'importe quel visiteur lit n'importe quel prêt en changeant l'id ; pas de `exists()` (erreur 500 si id absent).

```python
@http.route('/my/loan/<int:loan_id>', type='http', auth='user')
def loan(self, loan_id):
    loan = request.env['library.loan'].browse(loan_id).exists()
    if not loan:
        return request.not_found()
    loan.check_access('read')
    return request.render('library_mgmt.loan_page', {'loan': loan})
```

### C7. N+1 et contexte dans la boucle

```python
def _compute_member_names(self):
    for book in self:
        names = []
        for loan_id in book.loan_ids.ids:
            loan = self.env['library.loan'].with_context(lang='fr_FR').browse(loan_id)
            names.append(loan.member_id.name)
        book.member_names = ', '.join(names)
```

**Problèmes** : `browse` individuel + `with_context` dans la boucle → prefetch cassé, 2 requêtes par prêt ; pas de `@api.depends`.

```python
@api.depends('loan_ids.member_id.name')
def _compute_member_names(self):
    for book in self:
        book.member_names = ', '.join(book.loan_ids.member_id.mapped('name'))
```

### C8. Surcharge de write

```python
def write(self, vals):
    for rec in self:
        if rec.state == 'returned':
            raise UserError("Locked")
        super(LibraryLoan, rec).write(vals)
```

**Problèmes** : `write` appelé record par record (N UPDATE) ; pas de `return` ; message non traduisible ; bloque aussi les écritures internes légitimes (ex. champs techniques, chatter) — à préciser selon le besoin.

```python
def write(self, vals):
    if any(loan.state == 'returned' for loan in self) and set(vals) - {'note'}:
        raise UserError(self.env._("Returned loans are locked."))
    return super().write(vals)
```

### C9. Onchange porteur de logique métier

```python
@api.onchange('member_id')
def _onchange_member(self):
    if self.member_id.loan_count >= 3:
        self.member_id = False
```

**Problèmes** : la règle « 3 prêts maximum » n'est appliquée que dans le formulaire ; un import ou un appel API la contourne.

```python
@api.constrains('member_id', 'state')
def _check_max_loans(self):
    for loan in self.filtered(lambda l: l.state == 'ongoing'):
        count = self.search_count([('member_id', '=', loan.member_id.id), ('state', '=', 'ongoing')])
        if count > 3:
            raise ValidationError(self.env._("A member cannot have more than 3 ongoing loans."))

@api.onchange('member_id')
def _onchange_member_warning(self):        # garder un avertissement UI si souhaité
    if self.member_id and self.member_id.ongoing_loan_count >= 3:
        return {'warning': {'title': self.env._("Limit reached"),
                            'message': self.env._("This member already has 3 loans.")}}
```

### C10. Groupes et cron obsolètes

```xml
<record id="group_library_manager" model="res.groups">
    <field name="name">Manager</field>
    <field name="category_id" ref="module_category_library"/>
    <field name="users" eval="[(4, ref('base.user_admin'))]"/>
</record>
<record id="cron_reminder" model="ir.cron">
    <field name="name">Reminder</field>
    <field name="model_id" ref="model_library_loan"/>
    <field name="state">code</field>
    <field name="code">model._cron_reminder()</field>
    <field name="interval_type">days</field>
    <field name="numbercall">-1</field>
</record>
```

**Problèmes (Odoo 19)** : `category_id` → `privilege_id` (via `res.groups.privilege`) ; `users` → `user_ids` ; `numbercall` n'existe plus ; cron hors `noupdate` ; pas d'`interval_number` explicite.

```xml
<record id="group_library_manager" model="res.groups">
    <field name="name">Manager</field>
    <field name="privilege_id" ref="res_groups_privilege_library"/>
    <field name="user_ids" eval="[(4, ref('base.user_admin'))]"/>
</record>
<data noupdate="1">
    <record id="cron_reminder" model="ir.cron">
        <field name="name">Reminder</field>
        <field name="model_id" ref="model_library_loan"/>
        <field name="state">code</field>
        <field name="code">model._cron_reminder()</field>
        <field name="interval_number">1</field>
        <field name="interval_type">days</field>
    </record>
</data>
```

---

## D. 5 exercices de conception de module

Méthode de réponse attendue en entretien (10–15 min) : **1)** reformuler le besoin et poser des questions, **2)** modèles et champs, **3)** relations, **4)** workflow/états, **5)** sécurité, **6)** vues/menus, **7)** automatisations (cron, mail, rapports), **8)** intégration avec les modules standards et dépendances, **9)** tests et volumétrie.

### D1. Gestion des réservations de salles de réunion

**Besoin** : réserver des salles par créneau, éviter les chevauchements, notifier les participants.

| Élément | Conception |
|---|---|
| Modules | `meeting_room` dépend de `mail` (et `calendar` si synchronisation souhaitée) |
| Modèles | `meeting.room` (nom, capacité, équipements m2m, société, active) ; `meeting.room.booking` (salle m2o, organisateur `res.users`, participants `res.partner` m2m, début/fin Datetime, état draft/confirmed/cancelled) |
| Contraintes | Fin > début (SQL CHECK) ; **pas de chevauchement** : `@api.constrains('room_id', 'start', 'stop', 'state')` avec `search_count` sur `[('room_id','=',r),('state','=','confirmed'),('start','<',stop),('stop','>',start),('id','!=',id)]` — ou, mieux, contrainte PostgreSQL `EXCLUDE USING gist (room_id WITH =, tsrange(start, stop) WITH &&) WHERE (state = 'confirmed')` (nécessite l'extension `btree_gist`) |
| Capacité | Contrainte : nombre de participants ≤ capacité |
| Vues | Calendar (couleur par salle, filtres par salle), list, form avec chatter, kanban des salles |
| Sécurité | Users : CRUD sur leurs réservations (rule `organizer_id = user.id`), lecture de toutes pour voir l'occupation ; Managers : tout ; rule multi-société globale |
| Automatisations | `message_subscribe` des participants + `message_post` à la confirmation ; cron qui annule les brouillons passés |
| Tests | Chevauchement, capacité, droits |

### D2. Gestion des notes de frais simplifiée (sans le module `hr_expense`)

| Élément | Conception |
|---|---|
| Dépendances | `hr` (employés), `mail`, `account` si comptabilisation |
| Modèles | `expense.claim` (employé, mois, état draft/submitted/approved/refused/paid, lignes o2m, total monetary stocké, devise, société) ; `expense.claim.line` (date, catégorie m2o, montant, justificatif `Binary` ou pièce jointe, description) ; `expense.category` (nom, plafond, compte) |
| Workflow | Soumettre (employé) → Approuver/Refuser (manager de l'employé) → Payé (comptable) ; boutons avec contrôles de droits dans les méthodes |
| Règles | Plafond par catégorie (`@api.constrains`), justificatif obligatoire au-delà d'un montant |
| Sécurité | Groupes Employé / Approbateur / Comptable ; record rules : employé = `employee_id.user_id = user.id`, approbateur = `employee_id.parent_id.user_id = user.id` OR propres notes, comptable = tout |
| Automatisations | Activité planifiée pour le manager à la soumission (`activity_schedule`) ; rapport PDF récapitulatif ; wizard de refus avec motif |
| Intégration | Bouton générant une pièce comptable (`account.move`) dans un module pont `expense_claim_account` |

### D3. Suivi des interventions de maintenance sur équipements clients

| Élément | Conception |
|---|---|
| Dépendances | `mail`, `product` (pièces), `sale` optionnel via module pont pour facturer |
| Modèles | `maintenance.equipment.customer` (client, n° de série unique par société, produit, date de mise en service, garantie jusqu'au) ; `field.intervention` (référence séquence, équipement, technicien `res.users`, date planifiée, durée, état, lignes de pièces o2m, rapport Html, signature `Binary`) ; `field.intervention.part` (produit, quantité) |
| Calculs | `under_warranty` (calcul non stocké + `search`), durée totale par technicien (pivot) |
| Vues | Calendar par technicien, kanban par état (`default_group_by='state'`), carte (Enterprise uniquement) |
| Sécurité | Technicien : seulement ses interventions (rule), lecture des équipements ; superviseur : tout |
| Portail | Le client voit ses interventions (`portal.mixin`, rule portail `partner_id child_of commercial_partner`) |
| Automatisations | Cron : intervention préventive annuelle automatique ; rapport d'intervention PDF envoyé par mail à la clôture |

### D4. Intégration d'un catalogue fournisseur via API

**Besoin** : synchroniser chaque nuit 200 000 articles d'un fournisseur (prix, stock disponible) dans Odoo.

| Élément | Conception |
|---|---|
| Module | `supplier_catalog_sync` dépendant de `product`, `purchase` |
| Configuration | Paramètres dans `res.config.settings` (URL, clé API) stockés en `ir.config_parameter` (accès réservé admin) |
| Modèles | `supplier.catalog.job` (date, statut, compteurs, log) ; champs sur `product.supplierinfo` (référence fournisseur indexée, dernière synchro) |
| Traitement | Cron : téléchargement paginé (requests avec timeout), file de pages, traitement par lots de 1 000 avec `_commit_progress`, `create(vals_list)` / `write` groupés, recherche préalable des existants en **une** requête par lot (`search` sur `product_code in [...]`) puis dict |
| Robustesse | Idempotence par référence fournisseur (unicité SQL), savepoint par lot, log des erreurs, désactivation du tracking (`tracking_disable`) |
| Sécurité | Appels HTTP sortants hors transaction longue ; clé jamais dans le code ; méthodes `_` privées |
| Tests | Mock des appels HTTP (`unittest.mock.patch`), test d'idempotence |

### D5. Programme de fidélité sur les ventes

| Élément | Conception |
|---|---|
| Dépendances | `sale` (et `point_of_sale` en module pont si besoin) — à noter : Odoo propose déjà `loyalty` ; en entretien, **mentionner l'existant** avant de développer |
| Modèles | `loyalty.custom.program` (nom, points par unité monétaire, date de validité) ; `loyalty.custom.ledger` (partenaire, commande m2o, points +/−, date, motif) ; sur `res.partner` : `loyalty_points` calculé via `_read_group` (non stocké, ou stocké si besoin de tri) |
| Règles | Points crédités à la confirmation de la commande (`action_confirm` + `super()`) ; débités à l'annulation ; expiration par cron |
| Intégration | Ligne de remise sur la commande via wizard « Utiliser des points » |
| Sécurité | Vendeurs : lecture ; responsables : ajustements manuels (wizard avec motif tracé) |
| Rapports | Pivot points par client/mois ; relevé PDF |

---

## E. 10 questions bonnes pratiques / erreurs fréquentes

**E1. Pourquoi ne jamais modifier le code d'un module standard ?**
Les modifications sont perdues à chaque mise à jour, impossibles à maintenir et non traçables. On crée un module qui hérite (modèles, vues) et on surcharge via `super()`.

**E2. Pourquoi éviter `cr.commit()` ?**
Il casse l'atomicité de la requête (données partiellement écrites en cas d'erreur ultérieure), les tests (qui reposent sur des rollbacks) et le rejeu automatique en cas de conflit. Seule exception : traitements par lots en cron, et en 19 on utilise `_commit_progress`.

**E3. Erreur classique avec les valeurs par défaut ?**
`default=fields.Date.today()` évalué au chargement du serveur (valeur figée). Passer un callable : `default=fields.Date.context_today` ou une lambda.

**E4. Erreur classique avec les champs calculés ?**
`@api.depends` incomplet (valeurs stockées obsolètes), pas de boucle sur `self`, branche qui n'assigne pas de valeur, stockage d'un champ dépendant de la date du jour.

**E5. Pourquoi les onchange ne doivent pas contenir de règle métier ?**
Ils ne s'exécutent que dans le formulaire : imports, API et code Python les ignorent. Utiliser compute stocké `readonly=False` et contraintes.

**E6. Quels sont les pièges des XPath ?**
Expressions trop fragiles (`//group[2]`), cibles qui changent entre versions, `position="replace"` qui casse les autres modules. Cibler par `name`, préférer `attributes` pour masquer, vérifier l'arch réelle de la version.

**E7. Erreurs fréquentes de sécurité ?**
Modèle sans ACL (inaccessible), wizard sans ACL, oubli de la règle manager (OR), croire qu'un `groups` de vue protège une méthode, `sudo()` sur des ids fournis par l'utilisateur, méthodes utilitaires publiques.

**E8. Erreurs fréquentes de performance ?**
`search` ou `search_count` dans une boucle, `browse` individuel, `with_context`/`sudo` dans une boucle, `create`/`write` record par record, champs stockés à dépendances larges, absence d'index sur des champs filtrés, `len(o2m)` pour compter.

**E9. Erreurs fréquentes de manifest / données ?**
Fichier oublié dans `data` ou dans `__init__.py`, mauvais ordre (menus avant actions, ACL avant groupes), dépendance manquante (vue héritée d'un module non déclaré), données modifiables hors `noupdate`, version non préfixée par `19.0`.

**E10. Quelles habitudes montrent un bon niveau en entretien ?**
Citer les changements de version (17 : `invisible=` ; 18 : `<list>`, `check_access`, `<chatter/>` ; 19 : `models.Constraint`, `group_ids`, `jsonrpc`, JSON-2, `@api.private`), parler tests et sécurité spontanément, raisonner en recordsets/lots, vérifier l'existant standard avant de développer, poser des questions métier.

---

## F. Plan de révision sur 3 jours

### Jour 1 — Fondations (≈ 8 h)

| Créneau | Activité |
|---|---|
| 1 h | Lire `01-architecture.md` ; installer Odoo 19 Community + PostgreSQL ; créer une base avec `--with-demo` |
| 3 h | Lire `02-python-orm.md` en testant chaque exemple dans `odoo-bin shell` |
| 3 h | Exercices 1 à 5 de `07-practical-exercises.md` |
| 1 h | Questions A1–A2 (1–30) à voix haute |

### Jour 2 — Interface, sécurité, avancé (≈ 8 h)

| Créneau | Activité |
|---|---|
| 2 h | `03-views-xml.md` + exercice 6 |
| 1 h 30 | `04-security.md` + exercice 8 (tester avec un utilisateur non admin) |
| 2 h 30 | `05-advanced-development.md` + exercices 7, 9, 10 |
| 1 h | Exercices 11 et 12 |
| 1 h | Questions A3–A5 (31–60) |

### Jour 3 — Qualité et simulation d'entretien (≈ 7 h)

| Créneau | Activité |
|---|---|
| 1 h 30 | `06-testing-performance.md` + exercice 13 (lancer les tests) |
| 1 h | Exercices 14 et 15 |
| 1 h 30 | Questions avancées B1–B20 |
| 1 h 30 | Corrections de code C1–C10 (chronométrées, 5 min chacune) |
| 1 h | Conceptions D1–D5 : en choisir 2, les présenter à voix haute en 10 min |
| 30 min | Bonnes pratiques E1–E10 + relecture du tableau « Ce qui a changé » (01 §10) + `GLOSSARY.md` |

---

## G. Questions à poser au recruteur

- Quelle version d'Odoo et quelle édition (Community, Enterprise, Odoo.sh, Online) utilisent vos clients ?
- Quelle part de développement back-end vs front-end (OWL) vs paramétrage fonctionnel ?
- Comment gérez-vous les migrations de version de vos modules clients ?
- Utilisez-vous des modules OCA ? Quelles pratiques de revue de code et de tests (CI, pre-commit, pylint-odoo) ?
- Quels secteurs/modules standards sont les plus sollicités (ventes, stock, comptabilité, MRP) ?

---

### Références officielles

- Documentation développeur 19.0 : https://www.odoo.com/documentation/19.0/developer.html
- Tutoriels : https://www.odoo.com/documentation/19.0/developer/tutorials.html
- Référence ORM : https://www.odoo.com/documentation/19.0/developer/reference/backend/orm.html
- Changelog ORM : https://www.odoo.com/documentation/19.0/developer/reference/backend/orm/changelog.html

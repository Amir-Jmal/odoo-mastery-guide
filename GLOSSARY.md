# Glossaire technique Odoo 19

Termes classés par ordre alphabétique. Entre crochets : le fichier du cours où la notion est détaillée.

| Terme | Définition |
|---|---|
| **AbstractModel** | Modèle sans table, utilisé comme mixin ou modèle de rapport. [[02](docs/02-python-orm.md)] |
| **Access Rights / ACL** | Droits CRUD par modèle et par groupe, déclarés dans `ir.model.access.csv`. Additifs. [[04](docs/04-security.md)] |
| **Action** | Enregistrement `ir.actions.*` décrivant ce que fait le client : ouvrir des vues (`act_window`), exécuter du code (`server`), imprimer (`report`), composant JS (`client`), URL (`act_url`). [[03](docs/03-views-xml.md)] |
| **active** | Champ spécial : `False` = archivé, exclu des recherches par défaut (`active_test`). [[02](docs/02-python-orm.md)] |
| **active_id / active_ids / active_model** | Clés de contexte désignant les records sélectionnés lors d'une action ou d'un wizard. [[05](docs/05-advanced-development.md)] |
| **addons_path** | Liste ordonnée des dossiers où Odoo cherche les modules. [[01](docs/01-architecture.md)] |
| **aggregator** | Attribut de champ définissant l'agrégation en vue groupée (`sum`, `avg`…). Remplace `group_operator` depuis 18. [[02](docs/02-python-orm.md)] |
| **API JSON-2** | API externe d'Odoo 19 : `POST /json/2/<model>/<method>`, clé API en bearer. Remplace XML-RPC/JSON-RPC (dépréciés). [[01](docs/01-architecture.md), [05](docs/05-advanced-development.md)] |
| **@api.private** | Décorateur (18.2+/19) rendant une méthode publique non appelable en RPC. [[02](docs/02-python-orm.md), [04](docs/04-security.md)] |
| **auto_install** | Clé de manifest : installation automatique quand les dépendances sont présentes (modules pont). [[01](docs/01-architecture.md)] |
| **binding_model_id** | Rattache une action au menu Actions/Imprimer d'un modèle. [[05](docs/05-advanced-development.md)] |
| **browse** | Construit un recordset à partir d'ids, sans requête. [[02](docs/02-python-orm.md)] |
| **Cache (ORM)** | Stockage par transaction des valeurs `(champ, id)` ; les écritures y sont appliquées avant le flush. [[02](docs/02-python-orm.md)] |
| **chatter** | Zone de messages/activités d'un formulaire (`mail.thread`) ; balise `<chatter/>` depuis 18. [[05](docs/05-advanced-development.md)] |
| **check_access / has_access / _filtered_access** | API 18+ de vérification combinée ACL + record rules. [[04](docs/04-security.md)] |
| **check_company** | Vérification de cohérence multi-société sur un Many2one. [[04](docs/04-security.md)] |
| **Command** | Helpers pour écrire les x2many : `create`, `update`, `delete`, `unlink`, `link`, `clear`, `set`. [[02](docs/02-python-orm.md)] |
| **Community / Enterprise** | Édition open source LGPL-3 / modules propriétaires OEEL-1 supplémentaires. [[01](docs/01-architecture.md)] |
| **company_dependent** | Champ dont la valeur dépend de la société (jsonb depuis 18). [[02](docs/02-python-orm.md)] |
| **compute** | Champ calculé par une méthode ; `store=True` pour le persister. [[02](docs/02-python-orm.md)] |
| **Constraint (models.Constraint)** | Déclaration d'une contrainte SQL comme attribut de modèle (19). Remplace `_sql_constraints`. [[02](docs/02-python-orm.md)] |
| **context** | Dictionnaire immuable transporté dans l'environnement (langue, fuseau, défauts, filtres…). [[02](docs/02-python-orm.md)] |
| **Controller** | Classe `http.Controller` exposant des routes HTTP. [[05](docs/05-advanced-development.md)] |
| **cron (ir.cron)** | Action planifiée exécutée périodiquement par les workers cron. [[05](docs/05-advanced-development.md)] |
| **CSRF** | Protection contre les requêtes forgées, active par défaut sur les routes `http`. [[04](docs/04-security.md)] |
| **default_get** | Méthode calculant les valeurs par défaut d'un nouveau record. [[02](docs/02-python-orm.md)] |
| **Domain** | Liste de conditions en notation préfixée filtrant des records ; classe `odoo.fields.Domain` en 19. [[02](docs/02-python-orm.md)] |
| **display_name** | Nom affiché d'un record, calculé par `_compute_display_name` (17+). [[02](docs/02-python-orm.md)] |
| **Environment (env)** | Objet regroupant curseur, utilisateur, contexte, mode su et accès aux modèles. [[02](docs/02-python-orm.md)] |
| **External ID (XML ID)** | Identifiant stable `module.nom` d'un record, stocké dans `ir.model.data`. [[01](docs/01-architecture.md)] |
| **filtered / mapped / sorted** | Opérations en mémoire sur les recordsets. [[02](docs/02-python-orm.md)] |
| **flush** | Envoi en SQL des écritures et recalculs en attente. [[02](docs/02-python-orm.md), [06](docs/06-testing-performance.md)] |
| **Form (tests)** | Outil de test simulant un formulaire (onchange, compute, modificateurs). [[06](docs/06-testing-performance.md)] |
| **group_ids** | Nom 19 des champs de groupes sur `res.users`, menus, actions (anciennement `groups_id`). [[04](docs/04-security.md)] |
| **groups (attribut)** | Sur un champ Python : restriction réelle d'accès. Sur un élément de vue : simple masquage. [[04](docs/04-security.md)] |
| **HttpCase** | Classe de test avec serveur HTTP et navigateur headless. [[06](docs/06-testing-performance.md)] |
| **implied_ids** | Groupes impliqués par l'appartenance à un groupe (hiérarchie). [[04](docs/04-security.md)] |
| **_inherit** | Héritage de classe : extension in-place ou prototype (avec `_name`). [[02](docs/02-python-orm.md)] |
| **_inherits** | Héritage par délégation via un Many2one obligatoire. [[02](docs/02-python-orm.md)] |
| **inherit_id** | Champ d'une vue héritée pointant vers la vue parente. [[03](docs/03-views-xml.md)] |
| **invalidate** | Vidage du cache ORM (après SQL direct). [[02](docs/02-python-orm.md)] |
| **ir.model.data** | Table des external IDs. [[01](docs/01-architecture.md)] |
| **ir.rule** | Record rule : domaine de restriction par enregistrement. [[04](docs/04-security.md)] |
| **ir.sequence** | Générateur de numéros (références de documents). [[05](docs/05-advanced-development.md)] |
| **ir.ui.view** | Modèle stockant les vues XML. [[03](docs/03-views-xml.md)] |
| **jsonrpc** | Type de route JSON en 19 (anciennement `json`). [[05](docs/05-advanced-development.md)] |
| **Kanban card** | Template `t-name="card"` d'une vue kanban (18+). [[03](docs/03-views-xml.md)] |
| **Manifest** | `__manifest__.py` : description du module. [[01](docs/01-architecture.md)] |
| **Many2one / One2many / Many2many** | Champs relationnels N→1, 1→N (inverse), N↔N (table de relation). [[02](docs/02-python-orm.md)] |
| **message_post** | Poste un message dans le chatter d'un record. [[05](docs/05-advanced-development.md)] |
| **Mixin** | AbstractModel apportant un comportement réutilisable (`mail.thread`, `portal.mixin`). [[02](docs/02-python-orm.md)] |
| **mode primary / extension** | Type de vue héritée : nouvelle vue dérivée / modification de la parente. [[03](docs/03-views-xml.md)] |
| **model_create_multi** | Décorateur de `create(vals_list)` pour la création en lot. [[02](docs/02-python-orm.md)] |
| **N+1** | Anti-pattern : une requête par élément d'une boucle. [[06](docs/06-testing-performance.md)] |
| **noupdate** | Records XML créés seulement à l'installation, non écrasés par les updates. [[01](docs/01-architecture.md)] |
| **onchange** | Méthode UI recalculant des valeurs du formulaire avant sauvegarde. [[02](docs/02-python-orm.md)] |
| **ondelete** | Attribut de Many2one (`set null`, `restrict`, `cascade`) ; décorateur `@api.ondelete` pour bloquer une suppression. [[02](docs/02-python-orm.md)] |
| **OWL** | Framework JavaScript à composants du client web Odoo. [[01](docs/01-architecture.md)] |
| **precompute** | Calcul d'un champ stocké avant l'INSERT. [[02](docs/02-python-orm.md)] |
| **prefetch** | Chargement groupé d'un champ pour tous les records d'un recordset. [[02](docs/02-python-orm.md), [06](docs/06-testing-performance.md)] |
| **privilege (res.groups.privilege)** | Modèle 19 regroupant les groupes d'une application (remplace `category_id` sur le groupe). [[04](docs/04-security.md)] |
| **QWeb** | Moteur de templates XML (rapports, site, mails, client). [[05](docs/05-advanced-development.md)] |
| **_read_group** | Agrégation SQL (GROUP BY) côté back-end ; `read_group` est déprécié. [[02](docs/02-python-orm.md)] |
| **Record rule** | Voir `ir.rule`. [[04](docs/04-security.md)] |
| **Recordset** | Collection ordonnée de records d'un même modèle. [[02](docs/02-python-orm.md)] |
| **_rec_name / _rec_names_search** | Champ d'affichage / champs de recherche par nom. [[02](docs/02-python-orm.md)] |
| **Registry** | Ensemble des classes de modèles finales d'une base. [[01](docs/01-architecture.md)] |
| **related** | Champ suivant un chemin vers un autre champ. [[02](docs/02-python-orm.md)] |
| **Savepoint** | Point de restauration partiel dans une transaction (`cr.savepoint()`). [[02](docs/02-python-orm.md)] |
| **SavepointCase** | Ancienne classe de test, **supprimée** ; utiliser `TransactionCase`. [[06](docs/06-testing-performance.md)] |
| **search / search_count / search_fetch** | Recherche d'ids / comptage / recherche + lecture de champs en une requête. [[02](docs/02-python-orm.md)] |
| **SQL (odoo.tools.SQL)** | Objet de composition SQL sûre (17+). [[01](docs/01-architecture.md), [04](docs/04-security.md)] |
| **sudo()** | Mode superutilisateur ignorant ACL et record rules. [[04](docs/04-security.md)] |
| **Tagged tests** | `@tagged('post_install', '-at_install')` : moment d'exécution des tests. [[06](docs/06-testing-performance.md)] |
| **tracking** | Suivi des modifications d'un champ dans le chatter. [[05](docs/05-advanced-development.md)] |
| **TransactionCase** | Classe de test standard, rollback par test (savepoint). [[06](docs/06-testing-performance.md)] |
| **TransientModel** | Modèle temporaire (wizards). [[02](docs/02-python-orm.md)] |
| **Widget** | Composant d'affichage d'un champ dans une vue (`many2many_tags`, `statusbar`…). [[03](docs/03-views-xml.md)] |
| **Wizard** | Assistant en popup basé sur un TransientModel. [[05](docs/05-advanced-development.md)] |
| **with_context / with_user / with_company** | Copie du recordset avec un environnement modifié. [[02](docs/02-python-orm.md)] |
| **wkhtmltopdf** | Outil de conversion HTML → PDF utilisé pour les rapports. [[05](docs/05-advanced-development.md)] |
| **Workers** | Processus HTTP/cron en mode multi-process (`workers > 0`). [[01](docs/01-architecture.md)] |
| **XPath** | Langage de sélection d'éléments XML utilisé dans l'héritage de vues. [[03](docs/03-views-xml.md)] |

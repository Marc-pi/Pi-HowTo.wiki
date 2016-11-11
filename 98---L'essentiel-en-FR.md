
=====

**Un site Pi-Engine = le core + modules + themes**

* siteweb = core + plusieurs modules avec templates admin/front/blocks + (1,n) themes avec surchages templates
* Il est multi-rôles avec granulométrie
* MultiSGBD / multi-cache (plusieurs drivers)
* multi-instance/multi-site possible
* ZF + jquery + Bootstrap + CKEditor + lib tierces (ex: geoip, plugin jquery, etc.)
* connexion admin

> Doc générale
* Pas mal d'éléments de base sont là https://github.com/Marc-pi/Pi-HowTo/wiki
* Côté dev, plusieurs éléments techniques là https://github.com/pi-engine/pi/wiki (dev module, Route, DB, Permissions, etc.) mais aussi les conventions de Nommage et Standards de Dev

==> Le mieux c'est d'installer le package Pi-Engine pour comprendre avec l'aide des modules Core (System/Article/Demo) et les thèmes Core

=====

**Mode Debug**
var/config/engine.php

````
// Run mode. Potential values:
        // production - for production;
        // debug - for users debugging;
        // development - for developers
````

Cela permet d'afficher les logs sql et messages erreurs PHP
laisser vide pour production

=====

**GitHub**

* Il faut forker le module et pousser un PR depuis ton répertoire local
* cdes essentielles GitHub Cheat Sheet voir https://github.com/Marc-pi/Pi-HowTo/wiki/8-GitHub-Cheat-Sheet

======

**Repositories GH Pi-Engine**

* github.com/pi-engine/pi => core
* github.com/pi-module => modules publics
* + répertoires personnels pour les themes

======

**Intéraction Core vs Modules**

Tout est module dans le Core, yc le module System : les modules, mais aussi les thèmes
* /lib : librairies Zend et Pi Core, et quelques librairies complémentaires qui n'ont pas besoin d'accès web
* / usr : pour stocker les modules et les thèmes
* / var : variables statiques du site, /var/config/ est très important
* /www : webroot, comprend aussi les librairies front (ex: js), et les images (/upload)

C'est ainsi que dans une configuration multi-site : 
* /lib et /usr sont partagés
* /var et /www sont spécifiques au site

======

**Intéraction Pi Web vs iOS/Android App**

* fichiers json
* module smartlogin


=====

**Core Lib & Helper**

* Core pi engine : https://github.com/pi-engine/pi/tree/develop/lib/Pi/
* View/Helper : https://github.com/pi-engine/pi/tree/develop/lib/Pi/View/Helper

====

**Spécificités modules**

* Chaque module a ses propres paramètres (cf onglet config)
* Un certain nombre de fichiers minimaux sont indispensables pour qu'un module puisse s'installer, cela permet au core de générer les panneaux d'admin minimaux, et de le lister dans la liste des modules
* Chaque module s'installe et s'upgrade (script upgrade à créer dans le module si DB doit être modifiée)
* On peut cloner un module

> Doc modules
* voir readme ici https://github.com/pi-engine/pi/tree/develop/usr/module
* voir module demo (cf pi-engine/pi/usr/module)
* voir un module simple (ex: contact, comment, etc.
* voir un module plus évolué : news
* voir un module récent pour apprendre pas à pas (ex : Guestbook https://github.com/pi-module/guestbook)

**Structure module**
* /usr/module/config.php (required)
* /usr/module/config/ (required)
* /usr/module/src/ (required)
* /usr/module/asset/
* /usr/module/template/
* /usr/module/sql/
* /usr/module/public/
* /usr/module/locale/

=====

**Theme vs Templates**

> Doc Themes
* voir readme ici https://github.com/pi-engine/pi/tree/develop/usr/theme


* un theme apporte la structure du design, ensuite ce sont les templates des modules qui agissent
* Il y a un système de blocks avec positions prédéterminées où l'on décide d'y placer un block (dans l'admin système)
* Chaque module a des templates admin, front et blocks
* Chaque module a ses propres templates, mais il est possible de les surcharger via le theme du site (usr/theme/mytheme/module/xxxxx)
* Les templates utilisent des Variables gettext pour la traduction
* Ils sont en .phtml

====

**Mise à jour cache modules**

* quand un module est installé, les fichiers utiles sont copiés dans le webroot/asset/module-mymodule
Sont concernés les fichiers css, js, etc. spécifiques au module
* le cache est mis à jour à chaque update de version, ou si on clear/regenere le cache (module système)

**Versioning module**

On change de version à chaque fois 
* qu'on modifie les fichiers de mymodule/config
* ou qu'on modifie la structure de la DB (i.e. une modif majeure / script d'upgrade à construire, qu'il faut mettre dans mymodule\src\Installer\Action\update.php)

**Gestion du Cache**
* plusieurs systèmes de cache sont gérés au setup/install du site. ensuite si on veut modifier c'est dans les /var/config (voir $ dédié dans les Pi-How-To)
* modules / on peut clearer le cache et le regenerer : 2 onglets dans le module système
* themes / il y un bouton mettre à jour dans l'onglet theme du module système (sous onglet themes installés)

**Variables gettext**
* le fichier default.po est le fichiers des variables communes au front et à l'admin (cela est configuré dans `var/config/application.admin.php` >> cf Inherit from `application.front.php`)
* on ajoute dans admin.po les variables spécifiques à l'admin, pas nécessaire de dupliquer
* l'anglais est bien sûr la langue de base des variables
Informations :

- Les outils artenium sont regroupés dans une extension Wordpress, et sont nécessaires au bon fonctionnement du système de cache sur un Wordpress hébergé chez artenium.
- Ces outils sont les suivants :
  - un bouton de purge OPCache/Varnish/Redis remplaçant le bouton de l'extension [Redis Object Cache](https://wordpress.org/plugins/redis-cache)
  - la conversion des images JPG, BMP et PNG en WebP lors de l'upload
  - l'insertion du nom de l'image dans les champs "Titre", "Texte alternatif", "Description" et "Légende" de Wordpress
  - le renommage de l'image webP en slug safe pour le web
  - Badges donnant le type d'item dans les résultats de recherche (Article, Page, Média) via shortcode [post_type_badge] avec CSS dynamique
  - Gestion d'un système d'exclusion de pages, articles, etc. par champ ACF Vrai/Faux "relevanssi_exclure_page"

Installation :

- Le plugin doit _toujours_ être installé à partir d'une release. Si le bouton de téléchargement sur la page principale est utilisé, le répertoire à l'intérieur du zip voit son nom modifié par Github (artenium-wp-tools-main) et le système de mises à jour ne marchera pas. Voir la partie **Release** plus bas.
- Les outils artenium fonctionnent avec l'extension [Redis Object Cache](https://wordpress.org/plugins/redis-cache) (doit être installée et activée dans `/wp-admin/options-general.php?page=redis-cache`) sur les serveurs artenium qui font tourner Varnish + Redis + OPcache.
- La base de données Redis et le préfixe pour éviter les collisions de données sont à éditer dans wp-config.php à la racine de Wordpress :
  ```
  // REDIS CACHE
  define( 'WP_REDIS_DATABASE', 2 );
  define( 'WP_REDIS_PREFIX', 'prefixedusite' );
  ```
- La configuration Varnish propre au site web doit être créée dans le fichier .vcl de Varnish chez INFOMANIAK.
- OPcache n'a pas besoin de configuration spécifique.

Release :

- Lors de la création d'une release, penser à bien mettre à jour le numéro de version dans `artenium-wp-tools.php` vers une version supérieure (ex: 1.0.2 > 1.0.3) mais aussi dans le tag de la release.
- Une release doit être accompagnée du zip téléchargé à la racine du Github, renommé `artenium-wp-tools.zip`. Le répertoire de l'extension `artenium-wp-tools-main` à l'intérieur de ce zip doit être renommé `artenium-wp-tools` sinon les mises à jour automatiques ne marcheront pas.

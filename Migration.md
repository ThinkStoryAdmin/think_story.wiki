# Descr. et choix de la méthode de migration
Afin de faciliter la migration et l'intégrité des données, il y a un SQL dump pour chaque site, et les fichiers du site à importer. 

Il faut quand-même installer Concrete5 comme qui est décrit sur la page [d'installation](https://gitlab.unige.ch/securit/thinkaboutit/-/wikis/Installation), mais il n'est pas nécessaire d'installer le package ThinkStory.

Au début, il était prévue de faire la migration complètement depuis le package ThinkStory, mais à la fin, la migration va se faire par des SQL dumps et l'importation des fichiers. Ce choix a été fait largement à cause des limites de l'outil de Migration, un package officiel de Concrete5 qui permet d'exporter le contenu d'un site dans un format standard XML (qui s'appelle Concrete Interchange Format, ou CIF), afin de le réimporter. Ce package, par contre, n'est pas fait pour les sites multilingue, et l'exportation et l'importation de diverses pages multilingue, leur relations, les Localized Global Areas, etc. ne sont pas supportés. * ils sont supportés, mais cause fréquemment des erreurs irrécupérables *

Ce choix réduit aussi le temps de développement, puisque le temps nécessaire pour configurer et développer les parties manquantes pour importer un site multilingue sont maintenant plus nécessaire.

En plus, depuis la documentation Concrete5, il semble aussi être plus une bonne pratique de suivre la documentation de migration d'un site, qui n'utilise pas le package Migration Tool, mais fait avec des SQL dumps & le transfert des fichiers.

Ce document est largement influencé par:
- https://documentation.concrete5.org/developers/introduction/installation/moving-a-site
- https://www.concrete5.org/community/forums/installation/move-site-to-new-server
- https://websitemigrationguides.com/guide.php?migrate=9

# Netoyyer le cache
Il faut netoyer le cache de Concrete5, et supprimer les fichiers dans application/files/cache/*.

# Les fichiers
Toutes les fichiers de /web (qui contient /application, /concrete, etc) doivent être copiés vers la nouvelle hôte.

# SQL
Il faut faire un dump mysql avec la commande suivante:

mysqldump --host=your_MySQL_server -u your_ MySQL_user --password=password_of_MySQL_user database_name > save.sql

Il faut créer une nouvelle DB sur le système auquel vous voulez migrer, et ensuite importer le dump dans le nouveau système avec une commande du genre:
```
 mysql -u db_user -p database_name < old_database.sql
```
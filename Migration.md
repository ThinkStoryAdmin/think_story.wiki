Afin de faciliter la migration et l'intégrité des données, il y a un SQL dump et les fichiers à importer.

Il faut quand-même installer Concrete5 comme qui est décrit sur la page [d'installation](https://github.com/ThinkStoryAdmin/think_story/wiki/Installation), mais il n'est pas nécessaire d'installer le package ThinkStory.

Ce document est largement influencé par:
- https://documentation.concrete5.org/developers/introduction/installation/moving-a-site
- https://www.concrete5.org/community/forums/installation/move-site-to-new-server
- https://websitemigrationguides.com/guide.php?migrate=9

# Netoyer le cache
Il faut netoyer le cache de Concrete5, et supprimer les fichiers dans application/files/cache/*.

# Copier les fichiers
Toutes les fichiers de /web (qui contient /application, /concrete, etc) doivent être copiés vers la nouvelle hôte.

Vous pouvez cependant ingorer les dossiers /update et /application/files/cache/*.

# Copier le BD
En fonction de votre solution d'hébergement web, il se peut que vous pouvez facilement exporter votre BD (i.e. avec Infomaniak: https://www.infomaniak.com/en/support/faq/2128/exporting-a-mysql-database).

Sinon, il faut faire un dump mysql avec la commande suivante (remplacez avec vos identifiants):
```
mysqldump --host=your_MySQL_server -u your_ MySQL_user --password=password_of_MySQL_user database_name > save.sql
```

Il faut créer une nouvelle DB sur le système auquel vous voulez migrer, et ensuite importer le dump dans le nouveau système avec une commande du genre:
```
 mysql -u db_user -p database_name < old_database.sql
```

Ensuite il faut que vous metiez à jour votre configuration DB dans Concrete (application/config/database.php)
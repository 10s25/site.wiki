# Apache

Chez la plupart des hébergeurs, vous n'avez RIEN À FAIRE : le SSI (Server-Side Includes) est déjà activé.

Sinon, ou pour l'activer en local, il vous faut:

- vérifier que le module `mod_include` est actif

- éventuellement, ajouter ça dans un .htaccess à la racine :

```ApacheConf
Options -Indexes +FollowSymLinks +Includes
AddType text/html .shtml
AddOutputFilter INCLUDES .shtml
AddHandler server-parsed .html
```

- si votre Apache local est plus récent que celui de votre hébergement, vous pouvez aussi avoir besoin de rajouter ceci dans 
un fichier `/local/ssi/.htaccess` :
 
```ApacheConf
SSILegacyExprParser on
```

# Nginx
(à venir)
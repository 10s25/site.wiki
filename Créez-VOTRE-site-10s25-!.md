# Rejoignez la _**manif numérique**_ du 10 septembre !

Pour celà, vous pouvez choisir :

## Télécharger et installer la dernière version vous-même

Rien de simple : il vous suffit télécharger la [dernière release](https://github.com/10s25/site/releases/download/last/release.zip) et de la copier à la racine de votre site. 

Pour ajouter votre site à la liste des sites mis à jour automatiquement, vous pouvez faire une PR depuis votre fork en modifiant le fichier https://github.com/10s25/site/blob/main/global/sites.html

Si vous ne savez-pas faire, contactez-nous, et quelqu'un le fera pour vous. 

> [!NOTE]
> Un script de mise à jour automatique déclenché par un CRONJOB est en projet : https://github.com/10s25/site/issues/95

> [!NOTE]
> Si vous rencontrez des difficultés avec la config du SSI (peu probable, c'est actif de base chez la plupart des  hébergeurs, mais ça peut arriver si vous installez sur un VPS ou un serveur et que votre config Apache n'a pas ```mod_include```), il y a [une page de ce wiki](Configuration-SSI) avec les lignes de ```.htaccess``` qui vont bien. 


## La mise à jour automatique
Nous avons aussi mis en place une procédure "push" de mise à jour automatique déclenchée poar une action Github, mais celle-ci sera sans doute abandonnée quand le script "pull" sera écrit et téléchargeable. En attendant, elle fonctionne encore. Si vous souhaitez vous en servir, il faut nous communiquer EN PRIVÉ un accès sftp. Vous pouvez voir le code source de cette action github [ici](https://github.com/10s25/site/blob/main/.github/workflows/init.yml) et [là](https://github.com/10s25/site/blob/main/.github/workflows/update_global_only.yml).



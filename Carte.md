La carte interactive est sur [umap](https://umap.openstreetmap.fr/fr/): 

- https://umap.openstreetmap.fr/fr/map/10s25-indignons-nous_1261654#6/47.421/3.713

**Il n'y a pas besoin d'accès à umap pour mettre à jour les données**: [elles](https://github.com/10s25/site/tree/main/src/data) sont dans le repository du projet, où elles servent sur la carte et à la page du site listant les groupes.

Une mise en cache de 24h est effectuée sur umap.

Pour proposer une mise à jour des données de la carte, faite un fork du code du site, modifiez les données d'un ou plusieurs fichiers de /src/data, puis demandez une pull request.

Pour modifiez également les pages du site, exécutez le script /src/update_groups.php, puis faites une PR du fichier /global/ssi/groupes.shtml.

Ces procédures pourront être simplifiées ultérieurement, par exemple pour utiliser des [framacalc](https://docs.framasoft.org/fr/ethercalc/fonctionnalites.html)s et récupérer automatiquement leur contenu ici, ou pour déclencher une exécution automatique du script php à chaque modification des fichiers de données. 



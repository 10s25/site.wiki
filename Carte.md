La carte interactive est sur [umap](https://umap.openstreetmap.fr/fr/): 

- https://umap.openstreetmap.fr/fr/map/10s25-indignons-nous_1261654#6/47.421/3.713

**Il n'y a pas besoin d'accès à umap pour mettre à jour les données**: [elles](https://github.com/10s25/site/tree/main/src/data) sont dans le repository du projet, où elles servent sur la carte et à la page du site listant les groupes.

Une mise en cache de 24h est effectuée sur umap.

Les personnes chargées de la mise à jour de ces données ont accès à cette interface:

<img width="1413" height="699" alt="Screenshot 2025-08-21 at 06-31-00 On est là !" src="https://github.com/user-attachments/assets/1915437a-9f52-4711-a280-e64bf1313413" />

Pour l'édition :
* Il ne doit pas y avoir de lignes vides
* Pour Régions et Départements : Le classement est par ordre alphabétique du nom
* Groupes locaux : D'abord l'ordre du département puis l'ordre alphabétique du nom de groupe local
* Pour info j'utilise ce site pour la géolocalisation : https://www.coordonnees-gps.fr/conversion-coordonnees-gps

Lorsque ces données sont mises à jour, une action Github permet la [mise à jour de listes de groupes](https://github.com/10s25/site/wiki/Actions-Github#r%C3%A9cup%C3%A9rer-des-framacalcs) stockées dans 
```
/src/data
```
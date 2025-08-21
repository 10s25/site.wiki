La CSS /global/global.css a vocation a contenir tout ce qui doit être identique sur toutes les pages ET RIEN D'AUTRE. Tout ce qui se trouve dans /local PEUT charger une seconde CSS, mais ce n'est **pas obligatoire** ! (c'est mieux de s'en passer)

Les tags CSS récents (exemple: clamp() ) doivent être précédés d'un falbback: on veut que le site reste propre même sur de "vieux tromblons".
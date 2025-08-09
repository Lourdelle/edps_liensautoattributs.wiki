Problème :

Dans un bloc dynamique avec plusieurs visibilités, on veut afficher plusieurs attributs “miroirs” (RENVOI, TENSION, …) sans ressaisie quand on change d’état. Avec les attributs “simples”, on duplique et on perd la synchro.

Principe :

On encode, dans les attributs “affichés”, des placeholders au format £NOM_ATTRIBUT£. Un programme AutoLISP remplace ces tokens par des champs (FIELD) référencés sur le TextString de l’AttributeReference source NOM_ATTRIBUT. Quand la valeur source change, tous les affichages se mettent à jour.

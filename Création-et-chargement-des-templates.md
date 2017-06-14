# Création des templates

# Chargement des templates

La convention est de les ranger dans un répertoire templates/ puis dans un répertoire du nom de l'application auxquels ils sont destinés.

Django possède un ordre de recherche particulier pour trouver un template, si un template foo.html est présent dans une app mais aussi dans la webapp, c'est celui de la webapp qui sera utilisé.

Parfois, on utilise un template par inclusion, c'est à dire qu'on l'apelle directement depuis le template sans que la vue en ait connaissance.

En général dans ce cas on nomme ce template d'inclusion d'une façon particulière, par exemple _item.html (le caractère _ en premier), ou bien on le ranger dans un répertoire spécifique tel que includes/item.html.
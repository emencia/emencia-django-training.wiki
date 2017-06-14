Django possède un système de traduction à partir de fichiers (*.po).

Il extrait des morceaux de textes qu'on lui indique dans les templates et en produit un fichier *.po qui est un dictionnaire à remplir pour chaque langue, le dictionnaire contiendra l'équivalent entre le texte à traduire et la traduction.

Lors de la génération HTML d'un template, Django y remplacera les textes marqués à traduire par la traduction selon la langue en cours.

Pour utiliser ces tags dans un template, on doit auparavant y charger son module nommé i18n au moyen du tag de chargement de modules {% load i18n %}.

- Pour marquer un texte simple à traduire on utilise le tag simple `{% trans 'MON TEXTE' %}`;
- Pour marquer un texte long à traduire on utilise le tag `{% blocktrans %}MON TEXTE{% endblocktrans %}`;

Les deux sont équivalents sauf que lorsqu'un texte contient des sauts de lignes ou du HTML, on doit toujours utiliser le second (blocktrans).
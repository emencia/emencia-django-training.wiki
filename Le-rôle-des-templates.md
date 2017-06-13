Un template modélise comment doit être généré une page ou une de ses parties. Grossièrement, Django ouvre le template et remplace ses variables et ses blocs avec le contenu dont il dispose depuis sa view, puis renvoi le HTML produit.

Généralement les templates servent à produire du HTML, mais ils sont en fait capable de produire n'importe quel format de fichier texte.

Les vues fournissent toujours un context à leur template, ce contexte contient les variables disponibles (texte, chiffres, etc..), d'une vue à l'autre le contexte peut être différent.
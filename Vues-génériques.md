# Vues génériques ou Class Based Views

Nous avons déjà aborder les vues dites fonctionnelles ou simples. Je vous rassure tout de suite, il n'y a pas de vue "compliquées". Cependant, il y a certains cas d'utilisation qui sont suffisamment courant pour pouvoir bénéficier de petits raccourcis au sein de django.

Plutôt qu'utiliser une approche fonctionnelle, nous pouvons définir les vues comme étant des classes.

"Mais c'est impossible, nous avons appris qu'une vue **est une fonction** !!"

C'est tout à fait vrai. L'astuce va être d'écrire nos vues comme des classes pour pouvoir bénéficier d'héritage, de mixin et de découplage de notre logique dans différentes méthodes mais au moment de lier nos classes de vues aux URLS, nous utiliserons une méthode de la classe qui permet d'utiliser cette dernière comme une fonction. Cette méthode magique s'appelle `as_view`.

## Un premier exemple

Prenons un exemple concret :

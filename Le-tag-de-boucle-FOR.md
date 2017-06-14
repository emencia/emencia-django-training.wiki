Le principe de boucler est de parcourir une liste d'éléments d'une variable et d'appliquer le contenu de la boucle pour chaque élément de la liste.

Dans l'instruction de la boucle, on indique que l'élément sera assigné sous un nom de variable temporaire à l'intérieur de la boucle pour pouvoir l'utiliser.

Il est possible d'imbriquer plusieurs boucles dans le cas ou des éléments d'une liste contiennent d'autres listes.

Par exemple avec une variable ma_liste qui contient une liste d'éléments "foo, meuh, plop, coin, bar", on instruit la boucle que l'élément courant doit être positionnée dans une variable nommée item :

```html
{% for item in ma_liste %}
  <li>{{ item }}</li>
{% endfor %}
```

Et cela produira le HTML suivant :

```html
<li>foo</li>
<li>meuh</li>
<li>plop</li>
<li>coin</li>
<li>bar</li>
```

Parfois on ouvre une boucle mais la variable dont elle dépend est une liste vide, du coup la boucle ne produira rien alors que l'on veut qu'elle produise quand même un élément neutre. C'est un peu comme la partie {% else %} d'un tag IF. Par exemple la boucle suivante :

```html
{% for item in ma_liste %}
    <li>{{ item }}</li>
{% empty %}
    <li>Je suis tout vide</li>
{% endfor %}
```

Si ma_liste est effectivement une liste vide, cela produira le HTML suivant :

```html
<li>Je suis tout vide</li>
```

Une boucle possède aussi une variable spéciale nommée forloop, cette variable contient des propriétés sur l'état de la boucle, les plus utilisés sont :

`{{ forloop.counter }}` qui renvoi la position de l'élément courant dans la liste, il commence toujours à 1;
`{{ forloop.first }}` qui est vrai si l'élément courant est le premier de la liste;
`{{ forloop.last }}` qui est vrai si l'élément courant est le dernier de la liste;
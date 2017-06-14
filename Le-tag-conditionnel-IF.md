Le tag IF est un tag à fermeture, il permet de conditionner l'utilisation d'une partie selon que son expression soit vraie ou non :

```html
{% if EXPRESSION %}
  Foo !
{% endif %}
```

Génère Foo ! uniquement si l'expression est vraie. On peut aussi avoir deux parties, la première étant utilisée si l'expression est vraie et la seconde si elle est fausse :

```html
{% if EXPRESSION %}
  Foo !
{% else %}
  Bar !
{% endif %}
```

Génère Foo ! uniquement si l'expression est vraie, sinon si elle est fausse ce sera Bar !.

On peut aussi avoir plusieurs parties, chacune conditionnée avec leur propre expression :

```
{% if EXPRESSION_1 %}
  Foo !
{% elif EXPRESSION_2 %}
  Meuh !
{% elif EXPRESSION_3 %}
  Plop !
{% elif EXPRESSION_4 %}
  Coin !
{% else %}
  Bar !
{% endif %}
```
Les expressions sont parcourus dans l'ordre naturel (EXPRESSION_1, EXPRESSION_2, etc..), la première qui est vraie sera utilisée et si aucune n'est vraie, ce sera la dernière (après le {% else %}) qui sera finalement utilisée.
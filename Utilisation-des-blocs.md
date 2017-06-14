Un bloc est une partie d'un template que l'on nomme et que l'on délimite avec un tag de sorte qu'un template enfant peut écraser cette partie sans écraser tout le reste et devoir alors en recopier des parties. On délimite un bloc avec le motif `{% block NOM_DU_BLOC %}ICI MON CONTENU{% endblock %}` où `NOM_DU_BLOC` est le nom du bloc, il ne doit contenir aucun caractères spéciaux ou caractères accentués, seulement des lettres et chiffres et le caractère _.

Par exemple on peut faire un template de base très simple, qu'on appellera skeleton.html :

```html 
<!DOCTYPE html>
  <head>
    <title>Une page HTML</title>
  </head>
  <body>
    {% block content %}{% endblock %}
  </body>
</html>
```

Ce sera le squelette de base des templates des pages dont elles hériteront et dont elles pourront remplir la partie délimitée par le bloc nommé content. Par exemple le template foo.html suivant :

```html 
{% extends "skeleton.html" %}
{% block content %}
  <h1>Hello World!</h1>
{% endblock %}
```

Produira le HTML suivant :

```html 
<!DOCTYPE html>
  <head>
    <title>Une page HTML</title>
  </head>
  <body>
    <h1>Hello World!</h1>
  </body>
</html>
```

Un bloc peut aussi récupérer le contenu de son parent sans l'écraser, pour ajouter des informations mais en conservant le HTML généré par le template parent.

Par exemple le template bar.html suivant hérite de foo.html (et donc par cascade aussi de skeleton.html) :

```html 
{% extends "foo.html" %}
{% block content %}
  {{ block.super }}
  <p>This is SPARTAAAAA!</p>
{% endblock %}
```

Produira le HTML suivant :

```html 
<!DOCTYPE html>
  <head>
    <title>Une page HTML</title>
  </head>
  <body>
    <h1>Hello World!</h1>
    <p>This is SPARTAAAAA!</p>
  </body>
</html>
```

Celà se fait avec le motif `{{ block.super }}` qu'on insère dans le bloc dont on veut récupérer le contenu de son parent, on peut placer ce motif n'importe où dans le bloc mais jamais en dehors.

Attention il y a plusieurs choses à savoir sur les blocs :

Le nom d'un bloc est unique à chaque template, c'est à dire qu'un même bloc ne peut se représenter plusieurs fois dans le même template, sinon Django renverra une erreur;
L'héritage d'un bloc est récursif, si un bloc hérite d'un bloc parent qui lui même hérite d'un autre bloc parent, le contenu des trois blocs est généré dans le HTML, l'héritage ne s'arrête pas juste au parent direct;
Un bloc n'est pas forcément à remplir, si il est définit dans un template parent mais que vous ne l'utilisez pas dans un template enfant, il n'y aura aucune erreur de Django;
Tout comme les variables, un bloc utilisé dans un template enfant mais qui n'existe pas dans un de ses templates parents ne provoquera aucun message d'erreur;

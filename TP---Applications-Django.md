Lors du [premier TP](https://github.com/emencia/emencia-django-training/wiki/TP---Introduction), nous avons initialisé notre projet.

Pour rappel, la page d'accueil du site nous indiquait:

```
Next, start your first app by running python manage.py startapp [app_label].

You're seeing this message because you have DEBUG = True in your Django settings file and you haven't configured any URLs. Get to work!
```
Nous allons pouvoir créer notre première application !

## Minute papillon ! Où sont les tests ?

Mais pour ne pas aller trop vite en besogne, nous allons commencer par ajouter des tests. Pourquoi donc ? Notre application est vide ! Et elle marche !

Dans ce cas, cela devrait être rapide, n'est-ce pas ? Pourquoi se priver de moyens automatisés qui vérifie le bon état de notre application ? De plus, nous n'avons pas de moyen de vérifier que l'application marche sans la voir, cela reste quelque peu fastidieux... En prenant l'excuse de la découverte, nous nous sommes permis de commencer notre projet et d'éditer quelques fichiers sans avoir écrit un seul test, c'est une faute grave. A partir de maintenant, nous allons nous assurer au maximum de ne plus ajouter de code sans tests.

On peut distinguer dans un premier temps deux types de tests, les tests *unitaires* et les tests *fonctionnels*. 

- Un test unitaire vérifie une fonction/méthode, parfois même une simple ligne de code de manière très précise et succincte : on teste la plus petite unité de code possible, en isolation du reste du projet/module.

_Exemple : Quand j'appelle la fonction `add_integer` avec les argument `1` et `2`, le résultat est `3`. Avec les argument `None` et `'foo'` , une exception est levée._

- Un test fonctionnel, à l'inverse, teste le projet ou l'application de manière plus globale. Un test fonctionnel ressemble plus au parcours d'un réel utilisateur sur le site.

_Exemple: Chloé se connecte sur notre site via l'url www.foo.bar et la page d'accueil est affichée. Le titre doit alors être 'Bienvenue'. Le test fonctionnel va reprendre ce parcours, l'effectuer et vérifier son bon fonctionnement._

En utilisant correctement ces deux types de test, nous pouvons nous assurer de couvrir une grande majorité des problèmes que nous pouvons rencontrer.

Nous allons ajouter un répertoire `tests` dans `todoz` pour accueillir les tests. N'oublions pas le fichier `__init__.py` et ajoutons un fichier `tests_functionnal.py` et `tests.py`

```shell
cd todoz
mkdir tests
cd tests
touch __init__.py
touch tests_functionnal.py
touch tests.py
```

En se replaçant à la racine du projet, la commande `tree` devrait donner :

```
.
├── db.sqlite3
├── manage.py
└── todoz
    ├── __init__.py
    ├── settings.py
    ├── tests
    │   ├── __init__.py
    │   ├── tests_functionnal.py
    │   └── tests.py
    ├── urls.py
    └── wsgi.py
```

## Premier test fonctionnel

Écrivons notre premier test fonctionnel ! Pour cela, nous allons lancer un navigateur Firefox via les tests. Pour ce faire, nous avons besoin d'une nouvelle bibliothèque : [`selenium`](http://selenium-python.readthedocs.io/).

Éditons le fichier `requirements.txt` et ajoutons `selenium`. Utilisons ensuite la commande `pip install -r requirements.txt`

_requirements.txt_
```
Django>=1.11
selenium
``` 

Notre premier test sera juste de vérifier que l'on arrive bien à se connecter à notre serveur et qu'il affiche la page telle que l'on s'en souvient. ("It worked...")

```python
from selenium import webdriver

browser = webdriver.Firefox()
browser.get('http://localhost:8000')

assert 'Django' in browser.title
```
Vous pouvez exécuter ce fichier avec `python todoz/tests/tests_functional.py` et observer une erreur dans votre console. En effet, on suppose ici que le serveur est en train de tourner sur le port 8000 de notre machine mais nous ne l'avons pourtant pas lancé !

`python manage.py runserver` et nous devrions avoir un serveur opérationnel qui tourne sur le port 8000.
En lançant à nouveau notre fichier de test, nous devrions obtenir cette fois un succès !

A ce stade, nous pouvons avoir plusieurs remarques :

- Un navigateur est lancé à chaque fois (ce qui peut devenir un peu lent mais garde certains avantages)
- Nous n'utilisons pas la commande django pour les tests (??)
- Le test semble "idiot"

Les tests cachent rarement une complexité hors norme et il vaut mieux de nombreux tests simplistes, qui soient facilement compréhensible et maintenable.

A ce stage, nous n'avons pas d'url qui soit définie au sein de notre application. Nous utiliserons très prochainement les classes de tests de Django pour réaliser nos tests.


Nous allons gagner du temps et utiliser directement une classe de Django (`LiveServerTestCase`) qui permet d'interagir avec le client de test. 

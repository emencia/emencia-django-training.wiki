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


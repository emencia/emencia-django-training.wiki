# Creation de nos modèles

Le but de notre projet ToDoz est de pouvoir gérer une simple liste de to-do. Nous allons créer deux modèles :

- Un modèle pour une catégorie de la todo `Category`
- Un modèle pour un élément de la todo `ToDoEntry`

`ToDoEntry` et `Category` seront représentés par son nom.

Avant d'aller implémenter nos modèles... Retour aux tests !! Nous pouvons commencer par le test simple des méthodes `__str__`. Dans `tasks/tests/tests_models.py` :

```python
from django.test import TestCase


class TestCategory(TestCase):
    def setUp(self):
        # Create one category instance
        pass

    def test_str(self):
        pass
```

Ici, pour créer une instance de category, il va falloir instancier le modèle. Cette tache va être répétitive et il serait bien de pouvoir automatiser les créations d'objets, et pouvoir générer des données pseudo-aléatoires dans nos modèles.


## Factories

Pour ce faire, nous allons utiliser `factory_boy`. Installons-le !

`pip install factory_boy` et ajoutons le à notre fichier de `requirements.txt`

```
Django>=1.11
selenium
factory_boy
```


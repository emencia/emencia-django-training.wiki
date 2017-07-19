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

Ici, pour créer une instance de `Category`, il va falloir instancier le modèle.

Nous allons implémenter le modèle. Puis nous verrons comment automatiser la création d'instance côté tests.

Cette tâche va être répétitive et il serait bien de pouvoir automatiser les créations d'objets, et pouvoir générer des données pseudo-aléatoires dans nos modèles.

`tasks/models.py`:

```python
from django.db import models


class Category(models.Model):
    name = models.CharField(max_length=255)

    def __str__(self):
        return self.name
```

Ne pas oublier d'executer la commande

`python manage.py makemigrations tasks` puis `python manage.py migrate tasks`


## Factories

Pour automatiser la création d'instance, nous allons utiliser `factory_boy`. Installons-le !

`pip install factory_boy` et ajoutons le à notre fichier `requirements.txt`.

```
Django>=1.11
selenium
factory_boy
```

Créons un fichier dans `tasks/tests/factories.py` :

```python
import factory
import faker

from ..models import Category


faker = faker.Factory.create()


class CategoryFactory(factory.django.DjangoModelFactory):
    name = factory.lazy_attribute(lambda o: 'Category ' + faker.first_name())

    class Meta:
        model = Category
```

Cette factory aura pour but de créer des instances du modèle `Category` et à chaque appel, il fabriquera une catégorie avec pour nom "Category <prenom>". C'est un nom un peu étrange mais c'était pour vous montrer l'usage de faker qui permet de créer des données avec une certaine vraisemblance.

Actualisons notre test tout de suite :

```python
from django.test import TestCase

from .factories import CategoryFactory


class TestCategory(TestCase):
    def setUp(self):
        self.category = CategoryFactory()

    def test_str(self):
        assert self.category.name == str(self.category)
```

De cette manière, nous ne sommes pas obligé pour chaque test de créer l'instance à la main via `Category.objects.create(name="foo")`. La factory s'en charge pour nous. Dans un cas aussi simple, cela semble superflue, mais quand les tests commencent à s'accumuler avec des modèles ayant de nombreux champs, on comprend rapidement l'intérêt d'une telle approche.

Et voilà ! Premier modèle terminé !

Ajoutons les tests pour le modèle `ToDoEntry`.

`tasks/tests/tests_models.py`:
```python
...
from .factories import CategoryFactory, ToDoEntryFactory


class TestCategory(TestCase):
    ...


class TestToDoEntry(TestCase):
    def setUp(self):
        self.todo_entry = ToDoEntryFactory()

    def test_str(self):
        assert self.todo_entry.name == str(self.todo_entry), \
            'Wrong implementation of __str__'

    def test_ordering(self):
        bug_year = datetime(2000, 1, 1)
        few_years_ago = datetime(2010, 1, 1)
        todo_entry2 = ToDoEntryFactory()
        todo_entry2.creation_date = bug_year
        todo_entry2.save()
        todo_entry3 = ToDoEntryFactory()
        todo_entry3.creation_date = few_years_ago
        todo_entry3.save()

        todos = list(ToDoEntry.objects.all())
        expected = [todo_entry2, todo_entry3, self.todo_entry]
        assert todos == expected, \
            '{todos} différent de {expected}'.format(
                todos=todos, expected=expected)

    def test_verbose_name(self):
        assert 'Elément' in self.todo_entry._meta.verbose_name
        assert 'Eléments' in self.todo_entry._meta.verbose_name_plural
```
`tasks/models.py` :

```python

class ToDoEntry(models.Model):
    name = models.CharField(max_length=255)
    description = models.TextField(blank=True)
    category = models.ForeignKey(Category, on_delete=models.CASCADE)
    done = models.BooleanField(default=False)
    creation_date = models.DateField(auto_now_add=True)
    last_modified = models.DateField(auto_now=True)

    class Meta:
        verbose_name = 'Elément de la todo'
        verbose_name_plural = 'Eléments de la todo'
        ordering = ['creation_date', ]

    def __str__(self):
        return self.name
```

NB: ne pas oublier à nouveau `makemigrations` et `migrate`

`tasks/tests/factories.py` :

```python
from ..models import Category, ToDoEntry

...

class CategoryFactory(factory.django.DjangoModelFactory):
    ..


class ToDoEntryFactory(factory.django.DjangoModelFactory):
    name = factory.lazy_attribute(lambda o: 'Task ' + faker.first_name())
    category = factory.SubFactory('tasks.tests.factories.CategoryFactory')

    class Meta:
        model = ToDoEntry
```

On fait tourner les tests `python manage.py test`... et Youpi!

```
Creating test database for alias 'default'...
System check identified no issues (0 silenced).
............
----------------------------------------------------------------------
Ran 12 tests in 3.716s

OK

```
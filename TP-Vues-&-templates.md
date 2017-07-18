# Création de notre page d’accueil

## Une URL

Une fois n'est pas coutume, nous allons commencer avec un test. Nous avons déjà vu la pratique, il ne reste donc plus qu'à mettre la théorie en pratique et nous pouvons donc écrire les tests connaissant le fonctionnement attendu.

Nous allons utiliser la méthodologie Test Driven Development (TDD). Reprenons la base de code du précédent TP.
Dans notre application `tasks`, supprimons le fichiers `tests.py` et créons un dossier `tests` (ne pas oublier le fichier `__init__.py`). Créons notre premier fichier de tests : `tests_views.py`

```python
from django.core.urlresolvers import resolve
from django.test import TestCase

from tasks.views import home_page


class HomePageTest(TestCase):
    def test_root_url_resolve_to_home_page_view(self):
        root_view = resolve('/')
        assert root_view.func == home_page
```

Ce test vérifie que l'url racine de notre site web appelle bien la vue `home_page`.
On peut alors lancer ce test avec la commande `python manage.py test`. Vous devriez obtenir l'erreur suivante :
`ImportError: cannot import name 'home_page'`

Voilà donc nos tests qui nous indiquent les étapes à suivre !

Allons éditer notre fichier `views.py`.

```python
home_page = None
```
Vous vous dîtes sûrement que je me moque de vous. On a vu dans la partie théorique à quoi doit ressembler une vue, cette étape semble idiote et une vrai perte de temps. Faîtes moi un petit peu confiance. Laissons nous guider par notre test.

En relançant les tests, nous avons maintenant l'erreur suivante :
```
django.urls.exceptions.Resolver404: {'tried': [[<RegexURLResolver <RegexURLPattern list> (admin:admin) ^admin/>]], 'path': ''}
```
Cela nous indique qu'il n'y a pas d'URLs qui semblent correspondre à l'URL demandée (`'/'`).
Effectivement nous n'avons pas créé d'URL. C'est parti ! Créons un fichiers `urls.py` dans notre application `tasks`.

```python
from django.conf.urls import url

from . import views


urlpatterns = [
    url(r'^$', views.home_page, name='home'),
]
```
Cette fois, notre URL existe ! Relançons les tests.
Nous obtenons la même erreur que précédemment. Que se passe-t-il ? Nous avons correctement ajouté un fichier d'url pourtant.

Il se trouve que ce fichier d'url n'est pas utilisé par notre projet Django. Pour cela, nous allons éditer le fichier `urls.py` de notre dossier `todoz` et inclure les URLs définies dans notre application `tasks`.

```python
from django.conf.urls import include, url
from django.contrib import admin

urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url(r'', include('tasks.urls')),
]
```

Relançons les tests et nous obtenons une nouvelle erreur, youpi ! Nous avons progressé !

```
TypeError: view must be a callable or a list/tuple in the case of include().
```

Cette erreur nous explique qu'une vue doit être "_callable_", autrement dit, on doit pouvoir appeler une vue. Il me semble avoir déjà insister sur la nature d'une vue... Une vue est une fonction !

Editons à nouveau notre fichier `tasks/views.py`

```python
def home_page():
    pass
```

En exécutant les tests, nous observons que le test précédemment en échec passe. Victoire !
Nous avons créé une URL qui est bien associé à la vue voulue !

Vous devez avoir remarqué en revanche que notre test fonctionnel est en échec. Quel enfer me direz vous !

Bien au contraire, nous devons nous réjouir. En effet, nous savons pertinemment qu'une vue est une fonction qui prend en entrée une requête et retourne une réponse. Notre vue ne prend actuellement rien en entrée et ne retourne rien.

Cependant, nous n'avons pas écrit de tests spécifiques à ces comportements mais nous avions un précédent test qui casse. Regardons en détail. Le test fonctionnel se rend sur l'URL `'/'` et vérifie que la page initiale de Django s'affiche bien. Il se trouve que nous avons défini une nouvelle URL correspondant à `'/'`, Django n'a plus de raison de nous afficher sa page par défaut. Ainsi, le test se rend sur notre page d’accueil et lève immédiatement une erreur car notre vue n'est pas correcte.

Plutôt que d’essayer de réparer ce test immédiatement qui est un test d'intégration, nous allons ajouter d'autres tests plus spécifiques à la page d'accueil et écrire notre première vue !

## Une vue

Dans `tasks/tests/tests_views.py`:

```python
...
from django.http import HttpRequest
...

...
    def test_home_page_html(self):
        request = HttpRequest()
        response = home_page(request)
        content = response.content
        assert content.startswith(b'<html>'), 'Le contenu ne commence pas par <html>'
        assert b'<title>ToDoz</title>' in content, 'Le contenu ne contient pas Todoz en title'
        assert content.endswith(b'</html>'), 'Le contenu ne se termine pas par </html>'
```

En faisant tourner les tests, nous obtenons :
```
TypeError: home_page() takes 0 positional arguments but 1 was given
```
Exactement ce que nous attendions. Nous allons pouvoir écrire notre première vue. Éditons `tasks/views.py` 

```python
def home_page(request):
    pass
```
Vous devez penser que je suis fou, je n'ai ajouter qu'un argument à ma fonction. L'intérêt est ici pédagogique mais pas seulement. Cela nous montre comment avancer pas à pas tout en étant toujours assurer d'avoir écrit du code qui est **testé** et dont on est assuré du bon fonctionnement. Si le test est toujours en échec, ce n'est pas grave, on saura alors quelle est la prochaine étape. Si l'exemple semble idiot dans ce cas précis, suivre cette démarche lors de vues très compliqué peut faire une grosse différence.

Lançons les tests: 
```
AttributeError: 'NoneType' object has no attribute 'content'
```
Très bien, en effet, notre vue ne retourne rien (`NoneType`) et n'a donc pas de contenu.
Éditons notre fichier de vues :

```python
from django.http import HttpResponse


def home_page(request):
    return HttpResponse()
```

Voilà qui devrait faire l'affaire. Tests :

```
AssertionError: Le contenu ne commence pas par <html>
```
Nous pouvons maintenant passer à la rédaction de notre premier contenu !

```python
from django.http import HttpResponse


def home_page(request):
    return HttpResponse(
        "<html><title>ToDoz</title><h1>Hello World!</h1></html>"
    )

```

Les tests unitaires nous indiquent que tout est bon maintenant ! Nous allons mettre à jour notre test fonctionnel (`todoz/tests/tests_functionnal.py`) :

```python
...
        # Chloe has a sharp eye and notice the title !
        self.assertIn('ToDoz', self.browser.title)
```
Si nous éxecutons les tests à nouveau, nous obtenons la réponse tant attendu :
```
Creating test database for alias 'default'...
System check identified no issues (0 silenced).
....
----------------------------------------------------------------------
Ran 4 tests in 3.627s

OK
```

Vous pouvez vous rendre à l'URL `127.0.0.1:8000/` et observer votre première page. Nous y sommes arrivé !

# Notre premier template & variables

Nous allons faire évoluer notre template mais avant d'ajouter quoi que ce soit en contenu, nous allons extraire le html dans un fichier dédié.

Créons le fichier `tasks/templates/tasks/home.html`: 
```html
<html>
    <title>ToDoz</title>
    <h1>Hello World!</h1>
</html>
```

et notre vue devient alors

```python
from django.shortcuts import render


def home_page(request):
    return render(request, 'tasks/home.html')
```

Nous avons utiliser la fonction `render` qui nous permet de passer en argument la requête et le chemin du template sans avoir à charger le template et fabriquer la réponse à la main. En faisant tourner les tests, nous devons avoir le même résultat qu'avant : 'OK' !


Nous allons utiliser une variable pour se familiariser avec le concept des templates. Ajouter la date du jour.
Commencons par ajouter un test pour s'assurer qu'une date est bien ajoutée au contexte.

Dans `tasks/tests/tests_views.py`:

```python
...
class HomePageTest(TestCase):
    ...
    def test_today_in_context(self):
        response = self.client.get('/')
        assert 'today' in response.context, 'Le contexte ne contient pas la variable "today"'

```

Tests:
```
AssertionError: Le contexte ne contient pas la variable "today"
```

Nous allons donc ajouter une variable au contexte de notre vue :

```python
from datetime import datetime

from django.shortcuts import render


def home_page(request):
    today = datetime.today()
    return render(request, 'tasks/home.html', {'today': today})
``` 


# Utilisation de fichiers statiques et du tag `url`

# Emballé c'est pesé

# Conclusion
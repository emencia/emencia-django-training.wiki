Il est important d'avoir des urls bien définies et structurées pour une application web de qualité.

Django vous permet de choisir très précisément vos urls, sans limitation ou ajout intempestif de suffixes (pas de `.php` à la fin de l'url par exemple)

## Le chemin d'une requête en Django

Quand un utilisateur veut afficher la page d'un site réalisé avec Django, le système suit le mécanisme suivant pour déterminer quelle vue sera utilisée.

- Django détermine le module de base pour la configuration des urls. Le nom du module en question se trouve dans les settings (`ROOT_URLCONF`) mais peut également être modifié par un middleware. Ce cas un peu particulier dépasse le cadre de cette introduction et nous pouvons considérer pour l'instant que la racine de vos urls se trouve donc dans le fichier `urls.py` du dossier portant le nom de votre projet.

- Django charge alors ce module et cherche la variable `urlpatterns` qui doit être une liste d'instances de `django.conf.urls.url()`. Une instance comporte au minimum une url écrit sous forme d'expression régulière (regex) et une vue associée. D'autres arguments peuvent être utilisés comme un nom pour pouvoir

- Django parcourt une à une les urls, dans l'ordre et s'arrête à la première url qui correspond à celle demandée par l'utilisateur

- Une fois l'url trouvée, Django importe et appelle la vue associée qui est une fonction.
La fonction prend en entrée une instance de `HttpRequest`
Au sein de l'url peuvent être défini des groupes (avec les expressions régulières)        If the matched regular expression returned no named groups, then the matches from the regular expression are provided as positional arguments.
        The keyword arguments are made up of any named groups matched by the regular expression, overridden by any arguments specified in the optional kwargs argument to django.conf.urls.url().
    If no regex matches, or if an exception is raised during any point in this process, Django invokes an appropriate error-handling view. See Error handling below.

Example

Here’s a sample URLconf:

from django.conf.urls import url

from . import views

urlpatterns = [
    url(r'^articles/2003/$', views.special_case_2003),
    url(r'^articles/([0-9]{4})/$', views.year_archive),
    url(r'^articles/([0-9]{4})/([0-9]{2})/$', views.month_archive),
    url(r'^articles/([0-9]{4})/([0-9]{2})/([0-9]+)/$', views.article_detail),
]

Notes:

    To capture a value from the URL, just put parenthesis around it.
    There’s no need to add a leading slash, because every URL has that. For example, it’s ^articles, not ^/articles.
    The 'r' in front of each regular expression string is optional but recommended. It tells Python that a string is “raw” – that nothing in the string should be escaped. See Dive Into Python’s explanation.

Example requests:

    A request to /articles/2005/03/ would match the third entry in the list. Django would call the function views.month_archive(request, '2005', '03').
    /articles/2005/3/ would not match any URL patterns, because the third entry in the list requires two digits for the month.
    /articles/2003/ would match the first pattern in the list, not the second one, because the patterns are tested in order, and the first one is the first test to pass. Feel free to exploit the ordering to insert special cases like this. Here, Django would call the function views.special_case_2003(request)
    /articles/2003 would not match any of these patterns, because each pattern requires that the URL end with a slash.
    /articles/2003/03/03/ would match the final pattern. Django would call the function views.article_detail(request, '2003', '03', '03').

INCLUSION


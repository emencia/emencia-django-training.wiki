# Comment Django détermine la langue de l'utilisateur

Pour utiliser correctement  l'internationalisation et permettre à chaque utilisateur d'utiliser une langue différente, il vous faudra activé le middleware "LocaleMiddleware" (situé ici : ` django.middleware.locale.LocaleMiddleware`).

Par défaut, ou si aucune autre méthode ne permet de définir la langue, le paramètre `settings.LANGUAGE_CODE` sera utilisé pour déterminer la langue. Ce paramètre définit la langue par défaut à utiliser sur toute l'application.

Avec le middleware `LocaleMiddleware`, la résolution de la langue s'effectue dans l'ordre suivant :

- Préfixe de langue dans l'url
- Langue indiqué en session
- `ACCEPT-LANGUAGE` header
- `settings.LANGUAGE_CODE`

## Préfixe de langue

Django fournit une fonction qui permet d'ajouter un préfixe avec le code de la langue aux URLs : 

`i18n_patterns(*urls, prefix_default_language=True)`

Cette fonction peut être utilisé dans un fichier d'url racine et Django préfixera automatiquement toutes les URLs définies au sein de cette fonction avec la langue courante activée.

`prefix_default_language=False` permet de ne pas ajouter de préfixe dans le cas de la langue par défaut. Cela peut être utile lorsqu'on ajoute des traductions à un site et que l'on veut garder toutes les URLs d'origine pour la langue par défaut.

Example URL patterns:

```python
from django.conf.urls import include, url
from django.conf.urls.i18n import i18n_patterns

from .views import AboutView, HomeView, LegalView

urlpatterns = [
    url(r'^legal/$', LegalView.as_view(), name='legal'),
]

urlpatterns += i18n_patterns(
    url(r'^about/$', AboutView.as_view(), name='about'),
    url(r'^$', include(HomeView.as_view(), namespace='home')),
)
```

Avec ces URLs, nous pouvons maintenant vérifier avec `reverse` les URLs générées :

```python
from django.urls import reverse
from django.utils.translation import activate

activate('en')
reverse('about')
# '/en/about/'
reverse('legal')
# '/legal/'

activate('fr')
reverse('home')
# '/fr/'
```

## Langue en session

## Header

# La vue de redirection après un choix de langue
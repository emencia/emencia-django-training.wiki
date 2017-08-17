# Comment Django détermine la langue de l'utilisateur

Pour utiliser correctement  l'internationalisation et permettre à chaque utilisateur d'utiliser une langue différente, il vous faudra activé le middleware "LocaleMiddleware" (situé ici : ` django.middleware.locale.LocaleMiddleware`).

Par défaut, ou si aucune autre méthode ne permet de définir la langue, le paramètre `settings.LANGUAGE_CODE` sera utilisé pour déterminer la langue. Ce paramètre définit la langue par défaut à utiliser sur toute l'application.

Avec le middleware `LocaleMiddleware`, la résolution de la langue s'effectue dans l'ordre suivant :

- Préfixe de langue dans l'url
- Langue indiqué en session
- `ACCEPT-LANGUAGE` header
- `settings.LANGUAGE_CODE`

## Préfixe de langue


## Langue en session

## Header

# La vue de redirection après un choix de langue
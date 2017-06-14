De base, une seule langue est activée sur une application. 
Pour en activer une autre, il faut se rendre dans le fichier project/settings/base.py

Ce fichier contient notamment ces quelques lignes :

```
LANGUAGES = (
    # ("en-au", gettext(u"Australia")),
    # ("de", gettext(u"Deutschland")),
    # ("es", gettext(u"España")),
    ("fr", gettext(u"France")),
    # ("zh-hk", gettext(u"Hong Kong")),
    # ("it", gettext(u"Italia")),
    # ("nl", gettext(u"Nederland")),
    # ("pl", gettext(u"Polska")),
    # ("ru", gettext(u"Россия")),
    # ("en-gb", gettext(u"United Kingdom")),
    # ("en", gettext(u"USA")),
    # ("ja", gettext(u"日本")),
    # ('zh-cn', gettext(u'中国')),
    # ("ko-kr", gettext(u"한국")),
)
```

Sur cet exemple, uniquement la langue FR est activée. Pour en activer une autre, il suffit de retirer le caractère # en début de ligne (décommenter la ligne).

Exemple, si je veux activer FR, EN et ES :

```
LANGUAGES = (
    # ("en-au", gettext(u"Australia")),
    # ("de", gettext(u"Deutschland")),
    ("es", gettext(u"España")),
    ("fr", gettext(u"France")),
    # ("zh-hk", gettext(u"Hong Kong")),
    # ("it", gettext(u"Italia")),
    # ("nl", gettext(u"Nederland")),
    # ("pl", gettext(u"Polska")),
    # ("ru", gettext(u"Россия")),
    # ("en-gb", gettext(u"United Kingdom")),
    ("en", gettext(u"USA")),
    # ("ja", gettext(u"日本")),
    # ('zh-cn', gettext(u'中国')),
    # ("ko-kr", gettext(u"한국")),
)
```
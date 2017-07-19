# Configurer sa base

La première étape avant d'interagir avec les modèles est de disposer d'une base de donnée où les stocker.

A la création d'un projet Django, le fichier `settings.py` contient la configuration suivante :

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    }
}

```

# Les modèles en Django

# Les différents types de champ
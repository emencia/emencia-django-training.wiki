# Configurer sa base

La première étape avant d'interagir avec les modèles est de disposer d'une base de données où les stocker.

A la création d'un projet Django, le fichier `settings.py` contient la configuration suivante :

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    }
}

```

Cette configuration nous fait utiliser par défaut sqlite3 qui est une base de donnée très légère et rapide. Un fichier `db.sqlite3` sera créé et pourra même être facilement copié, exporté etc...

Cependant, il est souvent déconseillé en production. Si dans la majorité des cas, le trafic d'utilisateurs ne justifie pas une grosse base de données, dès que votre site décolle, il vaut mieux passer sur une base plus solide et éprouvé comme PostgreSQL par exemple. A noter, une base comme PostgreSQL apporte quelques fonctionnalités supplémentaire qu'il peut être intéressant à exploiter avec Django (ex: `JSONField`)

Pour configurer PostgreSQL, ce n'est pas vraiment plus compliqué. Il faut bien sur installer les dépendances sur votre machine :

```shell
sudo apt-get update
sudo apt-get install postgresql postgresql-contrib

# Au sein de notre virtualenv
pip install psycopg2
```

NB : `psycopg2` serait à ajouter dans notre fichier `requirements.txt`

Il faut ensuite mettre à jour notre fichier `settings.py`.

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'mydatabase',
        'USER': 'mydatabaseuser',
        'PASSWORD': 'mypassword',
        'HOST': '127.0.0.1',
        'PORT': '5432',
    }
}
```
Mais ce n'est pas tout, il faut également créer la base avec un utilisateur et un mot de passe :

```shell
# Connexion en tant qu'utilisateur postgres
sudo -i -u postgres
# Ouverture d'une console postgres
psql

# Le prompt devrait indiquer: postgres=#
CREATE USER <nom_utilisateur>;
ALTER ROLE <nom_utilisateur> WITH CREATEDB;
CREATE DATABASE <nom_base_de_donnee> OWNER <nom_utilisateur>;
ALTER USER <nom_utilisateur> WITH ENCRYPTED PASSWORD 'mon_mot_de_passe';

# Quitter la console
\q

# Déconnecter l'utilisateur postgres
exit
```

Par simplicité, nous considérerons que nous sommes sur sqlite3 pour la suite mais les exemples sont valides dans les deux cas.

# Les modèles en Django

# Les différents types de champ
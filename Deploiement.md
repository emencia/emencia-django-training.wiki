Nous avons vu beaucoup de choses dans les chapitres précédents ainsi que leur travaux pratiques mais nous avons éviter un des points les plus essentiels : le **déploiement** !

Il est insensé d'essayer de devenir un bon développeur Django sans pouvoir déployer son projet sur un serveur en production. Tout l'intérêt d'un site est d'être disponible par tous. Par ailleurs, il y a nombre de difficultés qui ne se rencontrent qu'à partir du moment ou le site est en ligne. La première difficulté rencontrée étant en général... l'utilisateur lui-même qui se comporte rarement comme prévu initialement !

# Quelques pré-requis

Il existe une commande Django qui permet de vérifier un certain nombre de paramètre avant la mise en production `python manage.py check --deploy`

Il faut notamment d'assurer d'avoir une clé secrète (`settings.SECRET_KEY`) qui soit suffisamment aléatoire, longue et bien entendue **confidentielle**. 

Il faut également s'assurer que `settings.DEBUG = False`. Laisser l'option de debug en production peut être catastrophique.

Une checklist plus exhaustive de paramètre à vérifier est disponible... sur [la documentation officielle](https://docs.djangoproject.com/fr/1.11/howto/deployment/checklist/)

# Les points de friction

On retrouve souvent les mêmes problèmes lors des premières mises en production :

- La gestion des fichiers statiques (on peut utiliser directement nginx ou apache pour ce point)
- La base de données (permissions et problème de chemin) et bien entendu... Persistance de la base entre les déploiements
- Dépendances : il faut s'assurer que nous avons les bonnes versions pour chaque bibliothèque

# Déployer

Il est possible de déployer un projet django de mille manières différentes selon vos envies et besoin.

Django propose dans sa documentation 4 méthodes différentes pour le déploiement :

- [Django avec Apache et mod_wsgi](https://docs.djangoproject.com/fr/1.11/howto/deployment/wsgi/modwsgi)
- [Authentification sur la base de données des utilisateurs de Django depuis Apache](https://docs.djangoproject.com/fr/1.11/howto/deployment/wsgi/apache-auth)
- [Déploiement de Django avec Gunicorn](https://docs.djangoproject.com/fr/1.11/howto/deployment/wsgi/gunicorn/)
- [Déploiement de Django avec uWSGI](https://docs.djangoproject.com/fr/1.11/howto/deployment/wsgi/uwsgi/)

Il vous faudra très certainement, en plus de Django et d'une solution parmi celles proposées ci-dessus configurer Apache ou Nginx sur votre serveur.

## Un exemple complet avec Nginx et Gunicorn

### Choisir un serveur

Ce choix reste personnel, vous pouvez avoir votre propre serveur, en louer un à OVH, Amazon, Rackspace, utiliser un Raspberry Pi etc...

Cela a peu d'importance. Dans le cadre de cet exemple, nous supposons :

Le serveur tourne sous Ubuntu 16
- Vous avez un accès root sur la machine
- Vous pouvez accéder à la machine via SSH
- Il est accessible sur Internet

Je vais faire l'hypothèse par la suite que vous utilisez un utilisateur non root mais avec les droits "sudo".

Pour créer le votre depuis le serveur :

```
# Ces commandes doivent être lancées en tant qu'utilisateur root
useradd -m -s /bin/bash ad # Ajoute un utilisateur appelé ad, crée un répertoire home (-m) et utilise bash par défaut
usermod -a -G sudo ad # add ad to the sudoers group
passwd ad # set password
su - ad # Changer d'utilisateur pour ad
## On doit avoir alors quelque chose comme : "ad@server $"
```

Vous pouvez dès à présent ajouter votre clé ssh pour pouvoir vous connecter à cette machine rapidement depuis votre machine de développement. 

### Installer `Nginx`
### Récupérer le code depuis le dossier `git`
### Installer un `virtualenv`
### Installer les dépendances
### `migrate` et `collectstatic`
### Configurer `Nginx`
### Installer `Gunicorn`
### Lancer `Gunicorn`
### Servir les fichiers statiques avec `Nginx`
### Utilisation de "socket unix" pour déployer plusieurs sites
### DEBUG, ALLOWED_HOSTS et SECRET_KEY
### Utilisation de upstart
### Dernière tache
Automatiser toutes les taches précédentes  !

# Automatisation

Le déploiement est une chose qui peut devenir très rébarbative, en particulier quand on commence à mettre en production de manière régulière. L'automatisation du déploiement permet de se concentrer sur ce qui fait des applications une plus-value pour nos utilisateurs.

Notons ici que nous n'avons pas aborder la configuration (et son automatisation) de la machine (ou des machines) qui sert de serveur de production.

Il existe de nombreux outils d'automatisation tels que [`Fabric`](http://www.fabfile.org/) ou encore [`Ansible`](https://www.ansible.com/) qui vous feront gagner un temps précieux.
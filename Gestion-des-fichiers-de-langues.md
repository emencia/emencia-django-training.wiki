La gestion des fichier de langue (.po) s'effectue en 3 temps :

# Génération du premier fichier .po d'une langue (cette étape n'est donc à effectuer que la première fois)

Se rendre dans le dossier /project puis entrer la commande suivante :

```
django-instance makemessages -l [code de langue]
```

Exemple pour le premier fichier de langue FR :

```
django-instance makemessages -l fr
```

# Mettre à jour le PO

Lorsque des blocs de traductions ont été ajoutés ou modifiés et que vous souhaitez mettre à jour les fichiers .po afin de les traduire, vous devrez vous rendre dans le dossier /project et entrer la commande suivante :

```
django-instance makemessages -a
```

# Compiler les PO

Une fois les modifications effectuées dans les .po il vous faudra les compiler. Pour cela, placez vous à la racine du projet et entrez la commande suivante :

```
django-instance compilemessages
```
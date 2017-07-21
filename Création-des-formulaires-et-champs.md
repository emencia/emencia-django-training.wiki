Un "Form" ou un "ModelForm" sont des classes django qui héritent respectivement de `forms.Form` et `forms.ModelForm`.

Par convention, les formulaires sont souvent stockés dans un fichier `forms.py`.

# Les champs

Ils possèdentalors en attribut un certain nombre de champs ("Field") et sont accessible via `forms`. On retrouve la même logique dans les formulaires qu'avec les modèles.

Exemple :
- `models.Model` et `models.CharField`
- `forms.Form` et `forms.CharField`

La liste de champs disponibles est accessible sur la [documentation officielle](https://docs.djangoproject.com/en/1.11/ref/forms/fields).

# forms.Form

Commençons avec un exemple, un formulaire simple de contact :

```python
from django import forms


class ContactForm(forms.Form):
    email = forms.EmailField(required=True)
    message = forms.CharField(widget=forms.Textarea)
```

Ici nous créons un formulaire avec un email et un message. Il existe alors déjà une certaine validation qui est inhérente aux champs utilisés.

# forms.ModelForm

Un `ModelForm` est un outil précieux. Prenons un exemple simple

`my_app/models.py` :

```python
from django.db import models 


class Person(models.Model):
    name = models.CharField(max_length=255)
    birth_date = models.DateField()
```

Pour créer une nouvelle instance de ce modèle via l'interface, on s'attend très probablement à remplir un formulaire avec `name` et `birth_date`. On peut alors créer un formulaire avec ces deux champs. En réalité, Django propose de créer un formulaire **à partir** d'un modèle. Il suffit de préciser les champs voulus et tous les champs sont déduits du modèle.

`my_app/forms.py` :

```python
from django import forms

from .models import Person


class PersonForm(forms.ModelForm):
    class Meta:
        model = Person
        fields = '__all__'
```
C'est un gain de temps incroyable. La logique étant déjà présente dans les modèles, pas de répétition.

C'est cette méthode qui est utilisée par les Class-Based-View ou encore dans l'admin de Django.


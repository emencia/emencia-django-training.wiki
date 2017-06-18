Les projets écrit avec Django s'articulent en général autour de plusieurs modules ou application.

Une application représente en général une fonctionnalité ou un ensemble de fonctionnalités. Une application reste autant que possible indépendantes des autres applications. Par exemple, votre moteur de blog n'a pas besoin de savoir comment fonctionne votre facturation. Chaque application a un but précis et peut être utilisée et testée de manière autonome.

Exemples : authentication, blog, api...

Cela représente plusieurs intérêts :

- Une même application peut être utilisée pour plusieurs projets Django
- Une application peut être publiée sur [PyPI](https://pypi.org/) pour être utilisée par tout le monde 
- Une application peut facilement être remplacée par une application similaire
- Une application peut facilement être activée/désactivée
- Des équipes différentes peuvent travailler en parallèle, une équipe par application par exemple
- La séparation des différentes fonctionnalités en application permet une organisation plus saine

Cette approche n'est pas particulière à Django et on la retrouve dans de nombreux frameworks.

S'il est possible de créer une application unique au sein de son projet Django, cela reste fortement déconseillé.
Nous verrons à travers les exemples en travaux pratiques comment créer son application avec Django.
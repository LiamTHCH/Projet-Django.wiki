## Python en HTML

### Les Boucles
```html
{% for item in list %}

{% endfor %}
```
puis il faut injecter la list dans views.py de la sorte:

```py
render(request, 'file.html', {"lise":list}) #avec "liste" ce qui sera injecter dans le l'HTML
```
### if, elif et else
if, elif et else sont possible grâce a django
tout fonctionne comme dans pyton
Ex:

```html
{% if value == "1" %}
<-- Action en HTML -->
{% elif value == "2" %}
<-- Action en HTML -->
{% else %}
<-- Action en HTML -->
{% endif %}
```
### Filtres
Vous pouvez modifier l’affichage des variables en utilisant des filtres

Par example on peut mettre valeur par default:

´´´html
{{ value|default:"nothing" }}
´´´

Ou alors avoir la longueur d'une liste

´´´html
{{ value|length }}
´´´



## Pour crée la base du squelette

Cree un fichier HTML standart

puis ajouter: 
```html
<title>{% block title %}BDD{% endblock %} </title> <-- Pour le Titre -->
```
et enfin ajouter:
```html
{% block content %}
<-- La ou le contenu sera ajouter -->
{% endblock %}
```


## Pour ajouter du contenu au squelette
```html
{% extends "base_generic.html" %} <-- Avec base_generic.html la base du squelette -->

{% block title %}TITRE {% endblock %} <-- Pour changer le Titre -->

{% block content %}

<-- Contenu a ajouter au squelette -->

{% endblock %}
```
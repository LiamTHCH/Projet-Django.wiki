## Python en HTML:

### Les Boucles:
```html


{% for item in list %}

{% endfor %}
```
puis il faut injecter la list dans views.py de la sorte:
```py
render(request, 'show_avm_id.html', {"lise":list}) #avec "liste" ce qui sera injecter dans le l'HTML
```


## Pour crée la base du squelette:

Cree un fichier HTML standart :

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


## Pour ajouter du contenu au squelette:
```html
{% extends "base_generic.html" %} <-- Avec base_generic.html la base du squelette -->

{% block title %}TITRE {% endblock %} <-- Pour changer le Titre -->

{% block content %}

<-- Contenu a ajouter au squelette -->

{% endblock %}
```
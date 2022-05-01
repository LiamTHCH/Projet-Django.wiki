## Pour crée la base du squelette:

Cree un fichier HTML standart :

puis ajouter: 
<title>{% block title %}BDD{% endblock %} </title> <-- Pour le Titre -->

et enfin ajouter:

{% block content %}
<-- La ou le contenu sera ajouter -->
{% endblock %}



## Pour ajouter du contenu au squelette:
{% extends "base_generic.html" %} <-- Avec base_generic.html la base du squelette -->

{% block title %}TITRE {% endblock %} <-- Pour changer le Titre -->

{% block content %}

<-- Contenu a ajouter au squelette -->

{% endblock %}

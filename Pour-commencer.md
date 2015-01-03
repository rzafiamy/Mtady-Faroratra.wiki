# Installation
Une fois sûr d'avoir installé Perl5 et le module LWP de perl:
* Copier le module Mfrequest.pm dans le repertoire où  se trouve votre librairie perl5. Sachant que ce dernier peut être affiché en tapant la commande "perl -V".

# Creer votre premier script 
Nous allons réaliser un script qui permet de récupérer des liens vidéos sur youtube.

Voici ce que doit ressembler votre en-tête:<br>
`#!/usr/bin/perl`<br>
`use Mfrequest;`<br>
`use strict;`<br>

[Télécharger script exemple ici](https://github.com/rzafiamy/Mtady-Faroratra/blob/master/getplaylist.pl)
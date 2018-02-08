**Ce module est conçu comme une aide à la préparation des données [pour le module d'alignement](https://github.comhttps://github.com/Transition-bibliographique/alignements-donnees-bnf/wiki/2-%5BBlanc%5D-:-alignement-des-donn%C3%A9es-bibliographiques-avec-la-BnF).**

Dans le module d'alignement, les données attendues sont différentes selon le type de notice (bibliographique / autorité) et selon le type de document.

**Attention** : Il n'est pas encore développé pour générer des données valides pour l'alignement des autorités

![Répartition des notices par type dans des fichiers distincts](https://raw.githubusercontent.comhttps://github.com/Transition-bibliographique/alignements-donnees-bnf/master/img/marc2tables_mecanisme.png)

Vous pouvez disposer dans votre SIGB d'une fonction d'extraction qui vous permet de générer les tableaux voulus par le programme d'alignement.

Dans le cas contraire, ce module "marc2tables" prend en entrée un fichier extrait d'un catalogue, en format Unimarc (iso2709 ou XML), et va générer autant de fichiers (tables) qu'il y a de types de documents, aevc les métadonnées attendues par le module d'alignement.


**Par exemple la colonne "Identifiant commercial"** ne sera générée que pour le fichier qui récupèrera les notices de type audiovisuel (CD, DVD, VHS, etc.)

**La colonne Auteur** est l'agrégation des zones auteur et co-auteurs personnes et collectivités. Si aucune zone 7XX n'est trouvée, le logiciel récupère l'information de la zone 200$f (transcription de la mention d'auteur telle qu'apparaissant sur le document).


Ce n'est pas un outil d'extraction des métadonnées du catalogue que vous pourriez utiliser à d'autres fin : ce module en profite pour nettoyer les données au passage : il retire la ponctuation, les accents, etc. 

(ce nettoyage est aussi repris de toute façon dans le module d'alignement : donc si vous avez fait directement une extraction de votre catalogue sans nettoyer les virgules, le programme d'alignement s'en chargera de toute façon)
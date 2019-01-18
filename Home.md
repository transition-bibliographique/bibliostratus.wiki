# Bibliostratus : Stratégie d'alignement d'URIs pour la Transition bibliographique

**[Télécharger et installer Bibliostratus](https://github.com/Transition-bibliographique/bibliostratus/tree/master/bin)**

Cet espace sert à diffuser un logiciel (et son code source) ainsi que la documentation pour l'utiliser, composé de 3 briques supposant le besoin suivant :
1. A partir d'un fichier iso2709 (export d'un catalogue de bibliothèque) en Unimarc, constitution d'autant de fichiers tabulés qu'il y a de types de documents (fichier [marc2tables](https://github.com/Transition-bibliographique/bibliostratus/blob/master/marc2tables.py))
2. A partir d'un fichier tabulé de notices bibliographiques, opération d'alignement avec les notices de la BnF (fichier [noticesbib2arkBnF](https://github.com/Transition-bibliographique/bibliostratus/blob/master/noticesbib2arkBnF.py))
3. A partir d'une liste d'ARK BnF, extraction des notices biblio, et au besoin des notices d'autorité liées  (fichier [ark2records](https://github.com/Transition-bibliographique/bibliostratus/blob/master/ark2records.py))

Ce logiciel est principalement conçu pour les bibliothèques municipales qui souhaitent récupérer les données de la BnF, pour enrichir leur catalogue.
Il prévoit donc un certain processus de traitement (cf. ci-dessous). Mais par ailleurs rien n'empêche d'utiliser ses fonctionnalités pour des projets distincts.

![Schéma d'alignement et de récupération des notices BnF à partir d'un catalogue de bibliothèque](https://raw.githubusercontent.com/Transition-bibliographique/bibliostratus/master/img/processus_transbiblio.png)

# Documentation technique

* [Documentation sur les mécanismes des algorithmes](https://github.com/Transition-bibliographique/bibliostratus/blob/master/doc/BiblioStratus%20-%20documentation%20technique.docx)
* [Mémo à destination des DSI](https://github.com/Transition-bibliographique/bibliostratus/blob/master/doc/Memo_Bibliostratus%20_%20DSI.pdf)
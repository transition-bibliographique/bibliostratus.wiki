![Formulaire d'alignement des données avec la BnF](https://raw.githubusercontent.com/Transition-bibliographique/alignements-donnees-bnf/master/img/noticesbib2arkBnF_form.png)
(fichier Python correspondant [noticesbib2arkBnF](https://github.com/Transition-bibliographique/alignements-donnees-bnf/blob/master/noticesbib2arkBnF.py))

**Ce formulaire prend en entrée un fichier tabulé contenant des informations bibliographiques**, généralement :
* des identifiants (ARK BnF, FRBNF, ISBN, EAN, etc)
* des chaînes de caractères (titre, auteur, date)

**A partir de ces informations, le programme réalise :**
1. un nettoyage des données
2. un ordre de priorité entre les informations en entrée pour identifier la notice BnF correspondante
3. une interrogation systématique du catalogue BnF (via son web service SRU) jusqu'à trouver au moins une notice (ou pas...)
4. un contrôle de validité de la notice trouvée

**et il génère en sortie**
1. un ou plusieurs fichiers proposant un alignement entre notices en entrée et notices BnF
2. un rapport statistique
3. un rapport explicitant, pour chaque notice, sur quelle source d'information (ISBN, Titre/Auteur/Date) il s'est appuyé pour trouver l'ARK
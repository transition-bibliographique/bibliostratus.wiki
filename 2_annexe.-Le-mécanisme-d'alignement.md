Le programme d'alignement avec les notices BnF est assez complexe, et implémente au fur et à mesure de son développement  un certain nombre de règles métier (de nettoyage, d'interrogation, de vérification).

Pour faciliter (en partie) la compréhension de ce programme, voici comme les fonctions sont imbriquées les unes dans les autres.
Il faut ensuite se reporter à chaque fonction dans le code (et aux commentaires qui la décrivent) pour comprendre à quoi elle sert



## Principes

A chaque fois le programme fera des tests d&#39;alignement :

- d&#39;abord sur les identifiants internes BnF (avec contrôle sur le titre ou sur l&#39;auteur)
- si vide ou renvoyant 0 résultat, sur les identifiants internationaux (avec contrôle sur le titre ou sur l&#39;auteur)
- si vide ou 0 résultats, sur les métadonnées en texte libre

## 1. Alignement à partir d&#39;identifiants BnF

### 1.1. ARK

Le programme recherche l&#39;ARK dans le catalogue. Si celui-ci a changé, c&#39;est le nouvel ARK qui est renvoyé. Sinon, c&#39;est l&#39;ancien.

### 1.2. FRBNF

Le programme identifie au sein du FRBNF le numéro de notice ou ancien numéro de notice, et lance des recherche successives jusqu&#39;à trouver la notice qui contient à la fois ce FRBNF comme numéro (ancien ou actuel) avec un contrôle sur le titre ou à défaut sur l&#39;auteur.

Voir le mécanisme complet sous forme du schéma ci-dessous.

## 2. Alignement à partir d&#39;identifiants internationaux

ISBN, EAN, ISSN, numéro commercial : selon le type de document, l&#39;algorithme procède successivement à un ou plusieurs de ces alignements.

**Pour l&#39;ISBN ou EAN, à chaque fois, si la colonne Titre du fichier en entrée est renseignée** , il vérifie

- soit que le titre Bibliothèque est identique au titre BnF (chaînes de caractères nettoyées, sans accents, sans ponctuation, sans majuscules, sans espaces)
- soit que la comparaison fonctionne sur la moitié des titres
- soit que le titre Bibliothèque est compris à l&#39;intérieur du titre BnF
- u l&#39;inverse

Et à chaque fois, la comparaison va porter (jusqu&#39;à ce que ça marche) sur le titre principal, ou le complément de titre, ou le titre de partie, ou un titre alternatif présent dans la notice BnF.

**Si la vérification sur le titre a renvoyé un résultat faux, et si l&#39;auteur est renseigné** , la recherche ISBN + Auteur, ou EAN + Auteur

Sur la recherche par n° commercial (CD/DVD) et par ISSN, il n&#39;y a pas de contrôle pour le moment

### 2.a Cas particulier des ISBN : alignement sur les ISBN "convertis"

* Le programme cherche d'abord dans le catalogue BnF l'ISBN tel que mis dans la colonne ISBN (nettoyé de ses "imperfections : lettres, ponctuations, etc.". S'il y a plusieurs ISBN, il ne prendra que le premier)
* S'il ne le trouve pas, il converti l'ISBN13 en ISBN10 (si l'ISBN commence par 978) ou l'inverse
* S'il ne le trouve pas, il va interroger le Sudoc sur l'ISBN initial comme sur l'ISBN converti. Il peut alors le trouver dans le Sudoc, soit parce que le Sudoc signale un document absent des collections de la BnF, soit parce que le Sudoc a connaissance d'un ISBN de réimpression différent de celui déposé à la BnF au titre du Dépôt légal. Et dans ce second cas, il y a des chances pour que la notice Sudoc signalé le FRBNF correspond : auquel cas l'algorithme remonte à l'ARK de cette notice BnF.

Conséquence importante : la notice BnF alignée est la bonne, mais contient un ISBN différent du vôtre. Cela peut être gênant si vous récupérerez ensuite la notice BnF sans protéger la zone locale contenant votre ISBN correspondant à l'exemplaire présent dans vos collections.

Ces cas sont signalés dans la colonne "Méthode d'alignement" du fichier de résultats en sortie

## 4. Alignement par Titre-Auteur-Date

Selon la manière dont sont renseignées ces colonnes, le programme sera plus ou moins fiable. Il est capable de lancer une requête sur Titre seul (si Auteur et date ne sont pas renseignées). C&#39;est assez risqué !

Si la colonne &quot;Tome/Volume&quot;  est renseignée, elle sert de contrôle dans les notices trouvées

Pour le moment, les informations de type Editeur ne sont pas exploitées.

## 5. Périodiques : Titre + lieu de publication

Pour les périodiques, il y a un mécanisme complémentaire, jugé plus pertinent, à savoir une recherche par titre et lieu de publication dans le catalogue BnF

# Imbrication des fonctions

**(généré à partir du code de la version 0.92 du 22/12/2017)**

<pre>formulaire_noticesbib2arkBnF
             |--launch
                  |--create_reports
                           |--create_reports_1file
                           |--create_reports_files
                  |--monimpr
                        |--row2file
                        |--row2files
                        |--nettoyageIsbnPourControle
                                      |--nettoyage
                                      |--nettoyage_lettresISBN
                        |--nettoyage_isbn
                        |--nettoyageIsbnPourControle
                                      |--nettoyage
                                      |--nettoyage_lettresISBN
                        |--nettoyage_isbn
                        |--nettoyageTitrePourControle
                                       |--nettoyage
                        |--nettoyageAuteur
                                  |--nettoyage
                        |--nettoyageDate
                        |--ark2ark
                              |--testURLetreeParse
                        |--frbnf2ark
                              |--testURLetreeParse
                              |--frbnf2arkoldfrbnf2ark
                        |--isbn2ark
                              |--isbn2sru
                                    |--testURLetreeParse
                                    |--testURLetreeParse
                                    |--comparaisonTitres
                                              |--comparaisonTitres_sous_zone
                                                              |--nettoyage
                                              |--comparaisonTitres_sous_zone
                                                              |--nettoyage
                                              |--comparaisonTitres_sous_zone
                                                              |--nettoyage
                                              |--comparaisonTitres_sous_zone
                                                              |--nettoyage
                              |--isbn2sru
                                    |--testURLetreeParse
                                    |--testURLetreeParse
                                    |--comparaisonTitres
                                              |--comparaisonTitres_sous_zone
                                                              |--nettoyage
                                              |--comparaisonTitres_sous_zone
                                                              |--nettoyage
                                              |--comparaisonTitres_sous_zone
                                                              |--nettoyage
                                              |--comparaisonTitres_sous_zone
                                                              |--nettoyage
                              |--conversionIsbn
                                       |--conversionIsbn1013
                                                  |--check_digit_13
                                       |--conversionIsbn1310
                                                  |--check_digit_10
                              |--isbn2sru
                                    |--testURLetreeParse
                                    |--testURLetreeParse
                                    |--comparaisonTitres
                                              |--comparaisonTitres_sous_zone
                                                              |--nettoyage
                                              |--comparaisonTitres_sous_zone
                                                              |--nettoyage
                                              |--comparaisonTitres_sous_zone
                                                              |--nettoyage
                                              |--comparaisonTitres_sous_zone
                                                              |--nettoyage
                              |--ean2ark
                                    |--url_requete_sru
                                    |--testURLetreeParse
                                    |--ark2recordBNF
                                            |--url_requete_sru
                                            |--testURLetreeParse
                                    |--comparaisonTitres
                                              |--comparaisonTitres_sous_zone
                                                              |--nettoyage
                                              |--comparaisonTitres_sous_zone
                                                              |--nettoyage
                                              |--comparaisonTitres_sous_zone
                                                              |--nettoyage
                                              |--comparaisonTitres_sous_zone
                                                              |--nettoyage
                              |--ean2ark
                                    |--url_requete_sru
                                    |--testURLetreeParse
                                    |--ark2recordBNF
                                            |--url_requete_sru
                                            |--testURLetreeParse
                                    |--comparaisonTitres
                                              |--comparaisonTitres_sous_zone
                                                              |--nettoyage
                                              |--comparaisonTitres_sous_zone
                                                              |--nettoyage
                                              |--comparaisonTitres_sous_zone
                                                              |--nettoyage
                                              |--comparaisonTitres_sous_zone
                                                              |--nettoyage
                              |--isbn_anywhere2sru
                                        |--testURLetreeParse
                                        |--testURLetreeParse
                                        |--comparaisonTitres
                                                  |--comparaisonTitres_sous_zone
                                                                  |--nettoyage
                                                  |--comparaisonTitres_sous_zone
                                                                  |--nettoyage
                                                  |--comparaisonTitres_sous_zone
                                                                  |--nettoyage
                                                  |--comparaisonTitres_sous_zone
                                                                  |--nettoyage
                              |--isbn_anywhere2sru
                                        |--testURLetreeParse
                                        |--testURLetreeParse
                                        |--comparaisonTitres
                                                  |--comparaisonTitres_sous_zone
                                                                  |--nettoyage
                                                  |--comparaisonTitres_sous_zone
                                                                  |--nettoyage
                                                  |--comparaisonTitres_sous_zone
                                                                  |--nettoyage
                                                  |--comparaisonTitres_sous_zone
                                                                  |--nettoyage
                              |--isbn2sudoc
                                     |--testURLretrieve
                                     |--testURLetreeParse
                                     |--ppn2ark
                                           |--testURLetreeParse
                                           |--frbnf2ark
                                                 |--testURLetreeParse
                                                 |--frbnf2arkoldfrbnf2ark
                                     |--testURLretrieve
                                     |--testURLetreeParse
                                     |--ppn2ark
                                           |--testURLetreeParse
                                           |--frbnf2ark
                                                 |--testURLetreeParse
                                                 |--frbnf2arkoldfrbnf2ark
                        |--ean2ark
                              |--url_requete_sru
                              |--testURLetreeParse
                              |--ark2recordBNF
                                      |--url_requete_sru
                                      |--testURLetreeParse
                              |--comparaisonTitres
                                        |--comparaisonTitres_sous_zone
                                                        |--nettoyage
                                        |--comparaisonTitres_sous_zone
                                                        |--nettoyage
                                        |--comparaisonTitres_sous_zone
                                                        |--nettoyage
                                        |--comparaisonTitres_sous_zone
                                                        |--nettoyage
                        |--tad2ark
                              |--nettoyageTitrePourRecherche
                                              |--nettoyage
                                              |--nettoyageAuteur
                                                        |--nettoyage
                              |--testURLetreeParse
                              |--testURLetreeParse
                              |--testURLetreeParse
                              |--comparaisonTitresnettoyageTitrePourControle
                        |--tad2ark
                              |--nettoyageTitrePourRecherche
                                              |--nettoyage
                                              |--nettoyageAuteur
                                                        |--nettoyage
                              |--testURLetreeParse
                              |--testURLetreeParse
                              |--testURLetreeParse
                              |--comparaisonTitresnettoyageTitrePourControle
                        |--ark2metadc
                               |--ark2metas
                                     |--testURLetreeParse
                        |--row2file
                        |--row2files
                  |--cddvd
                      |--row2file
                      |--row2files
                      |--nettoyageIsbnPourControle
                                    |--nettoyage
                                    |--nettoyage_lettresISBN
                      |--nettoyage_isbn
                      |--nettoyage_no_commercial
                      |--nettoyageTitrePourControle
                                     |--nettoyage
                      |--nettoyageAuteur
                                |--nettoyage
                      |--nettoyageDate
                      |--ark2ark
                            |--testURLetreeParse
                      |--frbnf2ark
                            |--testURLetreeParse
                            |--frbnf2arkoldfrbnf2ark
                      |--ean2ark
                            |--url_requete_sru
                            |--testURLetreeParse
                            |--ark2recordBNF
                                    |--url_requete_sru
                                    |--testURLetreeParse
                            |--comparaisonTitres
                                      |--comparaisonTitres_sous_zone
                                                      |--nettoyage
                                      |--comparaisonTitres_sous_zone
                                                      |--nettoyage
                                      |--comparaisonTitres_sous_zone
                                                      |--nettoyage
                                      |--comparaisonTitres_sous_zone
                                                      |--nettoyage
                      |--no_commercial2ark
                                |--url_requete_sru
                                |--testURLetreeParse
                                |--ark2recordBNF
                                        |--url_requete_sru
                                        |--testURLetreeParse
                                |--controleNoCommercial
                                            |--extract_metanettoyage_no_commercial
                      |--tad2ark
                            |--nettoyageTitrePourRecherche
                                            |--nettoyage
                                            |--nettoyageAuteur
                                                      |--nettoyage
                            |--testURLetreeParse
                            |--testURLetreeParse
                            |--testURLetreeParse
                            |--comparaisonTitresnettoyageTitrePourControle
                      |--tad2ark
                            |--nettoyageTitrePourRecherche
                                            |--nettoyage
                                            |--nettoyageAuteur
                                                      |--nettoyage
                            |--testURLetreeParse
                            |--testURLetreeParse
                            |--testURLetreeParse
                            |--comparaisonTitresnettoyageTitrePourControle
                      |--ark2metadc
                             |--ark2metas
                                   |--testURLetreeParse
                      |--row2file
                      |--row2files
                  |--fin_traitements
                            |--stats_extraction
                            |--url_access_pbs_report
                            |--typesConversionARK
             |--annuler</pre>


# Alignement par FRBNF : mécanisme

![Schéma d'alignement à partir d'un FRBNF](https://raw.githubusercontent.com/Transition-bibliographique/alignements-donnees-bnf/master/img/frbnf2ark_mecanisme.png)


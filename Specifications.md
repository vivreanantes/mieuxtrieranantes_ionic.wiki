# Description de la Solution

## Caractéristiques de la Solution

L’application repose sur un socle, et des parties spécifiques
(spécifique à une collectivité territoriale).

Voici le contenu du logiciel déployé (pour le site Internet ou pour les
applications) :

## Historique de la Solution
La version 1 de l’application était écrite en Sencha Touch.
La version 2 est écrite en AngularJS.

## Acteurs du projet

## Documentation Référencée

## Lexique / Glossaire

# Généralités fonctionnelles

## Acteurs

## Cas d’utilisations

### Cas d’utilisation « Trouver comment trier un déchet »

### Cas d’utilisation « Trouver un lieu »

### Cas d’utilisation « s’informer sur la filière tri »

# Règles Métier

## Règles métiers sur les recherches

### Élément recherché

RM-RE_ELT-RECH_01 : Un élément recherché possède au moins les attributs suivants : un code, des mots clés, un nom.

RM-RE_ELT-RECH_02 : Un code est unique, mais on ne tient pas compte de la casse.
_Exemple : les 2 identifiants sont identiques "Reem01" "reem01"_

RM-RE_ELT-RECH_03 : Un code est du texte.

RM-RE_ELT-RECH_04 :
Un nom est du texte.

RM-RE_ELT-RECH_05 :
Un élément recherché a si possible une image.

RM-RE_ELT-RECH_06 : Un élément recherché a une source, qui contient la date.

### Mots clés

RM-RE_MOTS-CLES_01 : 
Les mots clés sont séparés par le caractère ",".
_Exemples corrects : ",pomme","pomme,", "pomme"_

RM-RE_MOTS-CLES_02 :
Il n'y a pas de caractères "espace" inutile.
_Exemple correct : "orange,pomme,"_
_Exemple incorrect : "orange ,pomme,"_

RM-RE_MOTS-CLES_03
Il n’y a pas d’accents dans les mots clés.
_Exemple : 'dechet'_

### Modes de recherche

RM-RE_MODE-RECH_01
Il existe 2 modes de recherche : les recherches exactes et les recherches partielles

RM-RE_MODE-RECH_02
Dans les recherches partielles, une partie du mot peut être fourni.
_Exemple : « ya » renvoie « pot de yaourt »_

RM-RE_MODE-RECH_03
Dans le cas des recherches exactes, le mot complet doit être fourni par l’utilisateur pour renvoyer le bon résultat .
_Exemple : « yaourt » renvoie « pot de yaourt »_

RM-RE_MODE-RECH_04
Pour les recherches exactes, des mots approchants (prévus manuellement) renvoie aussi les résultats.
_Exemple : mot clé « yaourt », mot approchant « yahourt »_

### Recherche centralisée

RM-RE_CENTR-RECH_01
Sur la première page, l’utilisateur a possibilité de trouver directement ce qu'il cherche concernant le tri : une association, un déchet…
_Exemple : Jean cherche comment trier une bouteille de vin : il tape « vin ». L’application fournit une liste comportant « bouteille de vin », « bouchon de liège », « impasse du vin »._

### Recherche intelligente

RM-RE_RECH_INT_01 **not_implemented**
Si on saisit plusieurs termes dans une recherche, les résultats sont  la somme de tous les résultats. Les éléments correspondant à plusieurs termes sont affichés en premier.
_Exemple : “voiture” et “huile” renvoie “huile végétale”, “huile de friture”, “bouteille d’huile”, “batterie de voiture”._

RM-RE_RECH_INT_02 **not_implemented**
Si on fait une recherche, on peut mettre au singulier ou au pluriel. Dans une première phase, on retirera uniquement le “s” à la fin des mots, même si cela n’est pas toujours pertinent (exemple “sens” équivaut à “sen”).

RM-RE_RECH_INT_03
Pour une recherche, les accents ne sont pas pris en compte.
_Exemple “lamoricière” équivaut à “lamoriciere”._

RM-RE_RESULT_REC_01
Pour les lieux, on présente par les lieux présentés en fonction de la distance vis à vis de la localisation actuelle.

RM-RE_RESULT_REC_02
Sur les recherches par adresse, on ne garde que le nom.
_Exemple “rue de Lamoricière” correspond à la recherche “lamoricière”._

## Règles métiers sur les remontées d'information

### Commentaires

RM-UP_COMMENT_01 : **à_faire**
Un élément commentable possède obligatoirement un code.

RM-UP_COMMENT_02 : **not_implemented**
Un élément commentable peut avoir plusieurs commentaires.

## Règles métiers sur les déchets

![Diagramme de classe déchets](https://raw.githubusercontent.com/vivreanantes/VivreANantes_Complements/master/doc/export/DiagClasse_Dechets.png)

### Déchets

RM-DE_DECHET_01
Un déchet est une sorte d’éléments recherchés (voir règles RM-RE_ELT-RECH_XX)

RM-DE_DECHET_02
Un déchet est une sorte d’éléments commentables (voir règles RM-UP_COMMENT_XX)

RM-DE_DECHET_03
Un déchet possède (en plus des attributs d’un élément recherché) la notion de recyclable, une catégorie usuelle, des conseils.

RM-DE_DECHET_04
Il y a 3 valeurs possible pour recyclable :
OUI,
NON,
NON mais ne pas mettre à la poubelle.

RM-DE_DECHET_05
Un déchet est rattaché à une (et une seule) catégorie usuelle.

## Catégories usuelles

RM-DE_CATUS_01
Les catégories usuelles sont destinées à permettre à un utilisateur de retrouver naturellement son déchet.
Exemple : le déchet « cannette » est dans la catégorie « Métal »

RM-DE_CATUS_02
Les catégories usuelles sont définies dans le tableur.
_Exemple de catégories :_
_Plastique Brique_
_Papier Carton_
_Métal_
_Déchet vert Bois_
_Verre Vaisselle_
_Vêtement Tissu_
_Encombrant Électronique_
_Divers_
_Médicament_
_Toxique_

## Règles métiers sur les lieux

![Diagramme des classes lieux](https://github.com/vivreanantes/VivreANantes_Complements/blob/master/doc/export/DiagClasse_Lieux.png)

### Emplacements

RM-LI_EMPLACEMENT_01
Chaque lieu possède une latitude et une longitude

RM-LI_EMPLACEMENT_02
Les structures possèdent en plus une adresse, qui est une chaîne de caractères.
_Exemple : "adresseTemp" : "Avenue du Professeur Jean Rouxel 44470 Carquefou"_

RM-LI_EMPLACEMENT_03
Une adresse est découpée en 9 parties : adresse 1, adresse 2, adresse 3, 
code postal, ville, pays, latitude, longitude, zone, sous-zone.

RM-LI_EMPLACEMENT_04
Pour Nantes Métropole, les zones sont : Nantes, "Hors Nantes Nord Loire", "Hors Nantes Sud Loire".

RM-LI_EMPLACEMENT_05
Pour Nantes Métropole, les sous-zones sont les quartiers administratifs pour la zone Nantes, le nom de la ville pour les zones "Hors Nantes Nord Loire", "Hors Nantes Sud Loire" : 
_L'ensemble des valeurs est donc : Bellevue/Chantenay/Sainte-Anne , Breil/Barberie , Centre Ville 
Dervallières/Zola , Doulon/Bottière , Hauts Pavés/Saint Félix ,Ile De Nantes 
Malakoff/Saint-Donatien , Nantes Erdre , Nantes Nord , Nantes Sud , Basse-Goulaine , Bouaye , Bouguenais , Brains , Carquefou , Couëron , Indre , La Chapelle-sur-Erdre , La Montagne , Le Pellerin , Les Sorinières , Mauves-sur-Loire ,  , Orvault , Rezé , Saint-Aignan de Grand Lieu , Saint-Herblain , Saint-Jean-de-Boiseau , Saint-Léger-les-Vignes , Saint-Sébastien-sur-Loire , Sainte-Luce-sur-Loire , Sautron , Thouaré-sur-Loire , Vertou_

### Horaires

RM-LI_HORAIRES_01
Plages horaire est une chaîne de caractères, qui est la concaténation de plusieurs plages horaires séparés par une virgule. 
_Exemples :_
_150115_je_14h30-19h00,210515_je_14h30-19h00,011015_je_14h30-19h00_
_0101-3112_lu+ma+me+je+ve_10h00-12h30+14h00-19h00,0101-3112_sa_10h00-2h30,sauf_ferie_

RM-LI_HORAIRES_02
Les différentes parties de la plage horaires sont séparés par le caractère « _ ».

RM-LI_HORAIRES_03
Par partie, on concatène des infos via le caractère « + ».
_Exemple :  lu+ma+me+je+ve_

RM-LI_HORAIRES_04
La première partie d’une plage horaire est le jour exact, ou les jours de début et de fin.
_Exemples : 150115, 0101-2305_

RM-LI_HORAIRES_05
La deuxième partie est les jours de la semaine (lu, ma, me, je, ve, sa et di).
_Exemples : lu+ma+me+je+ve_

RM-LI_HORAIRES_06
La deuxième partie est les horaires de début et de fin.
_Exemples : 10h00-12h30+14h00-19h00_

RM-LI_HORAIRES_07
Dans le cas où il n’y a pas de plage horaire, on affiche l’horaire (on ne peut pas calculer "ouvert aujourd’hui et demain).
_Exemple : "Le premier samedi de chaque mois de 8h à 12h"_

## Règles métiers images

### Images

RM-TR_IMAGE_01
Les images affichées sont soit avec transparence au format PNG, soit en JPEG, soit en vectoriel (format SVG).

RM-TR_IMAGE_02
Les images PNG mesurent 100 par 100.

RM-TR_IMAGE_03
Les images communes sont mises dans le répertoire images.

RM-TR_IMAGE_04
Les images spécifiques à une version sont mises dans le sous-répertoire images/<NOM_SPECIFIQUE>.
_Exemple : images/montpellier._

RM-TR_IMAGE_05
Les photos ont la plus grande largeur ou la plus grande hauteur de 1240.

RM-TR_IMAGE_06
Les photos originales sont sauvées.
_Exemple : VivreANantes_Complements\resources\lieux\originales_

RM-TR_IMAGE_07
Les fichiers sources (montage) sont sauvés.
_Exemple : Gimp dans VivreANantes_Complements\resources\images\originales_

### Originaux

RM-TR_ORIGINA_01
On conserve l’original de l’image ayant permis de générer une image.

RM-TR_ORIGINA_02
On conserve une version grande (si possible 1240x1240) des images PNG.

RM-TR_ORIGINA_03
On conserve une version SVG du logo (permettant de le modifier facilement)

## Règles métiers transverses

RM-TR_CHAINE_01
Une “chaîne de données” ne peut pas contenir le caractère ", sauf s’il est précédé du caractère d’échappement \ .
_Exemple OK : L’association 'Aremacs’._
_Exemple OK : L’association \"Aremacs\"._
_Exemple KO : L’association "Aremacs"._

RM-TR_CHAINE_02
Une “chaîne de données sans accents” respecte la règle des chaînes de données (CHAINE_01) et ne peut contenir aucun accent.

RM-TR_LIBELLES_01
Certains textes ne sont pas spécifiés dans les JSON, mais sont remplacés par l’application.
_Exemple : le texte détaillant un conteneur (ce qu’il peut accueillir) – qui correspond à 'descr' – est remplacé au moment de l’affichage, selon le mode de collecte._

RM-TR_LIBELLES_02
Les libellés communs à l’application sont regroupés dans « libelles_commun »

RM-TR_LIBELLES_03
Les libellés spécifiques sont regroupés dans « libelles_specifiques ». Ils proviennent des tableurs.

RM-TR_LIBELLES_04 **not_implemented**
Les libellés peuvent correspondre à des templates.
_Exemple : La structure {nom} est situé à {adresse}._

## Règles métiers navigation

RM-TR_NAVIG_01
Le bouton “y aller” permet de lancer l’application associée aux itinéraires, ou sur un PC d’ouvrir le site google maps.

RM-TR_NAVIG_02
Le bouton “appeler” permet de lancer l’application associée aux itinéraires, ou sur un PC d’ouvrir le site google maps.

RM-TR_NAVIG_03
Le bouton “écrire” permet de lancer l'application associée aux emails, ou sur un PC est un mailto.

RM-TR_NAVIG_04 **not_implemented**
Il est possible d’accéder à une page particulière avec une url spécifique (ceci est nécessaire aux réseaux sociaux).

RM-TR_NAVIG_05
Le bouton 'retour' du téléphone permet de quitter l’application si il est appelé depuis la page d’accueil. Il demande cependant une confirmation.

RM-TR_NAVIG_06 **not_implemented**
Le bouton 'retour' du téléphone permet de revenir à la page supérieure s’il est appelé en dehors de la page d’accueil.
`« page supérieure » correspond au schéma de navigation.

## Règles métiers pages

RM-TR_PAGE_01
La barre de boutons permet d'accéder aux pages principales : accueil, trier, carte, lieux, infos.

RM-TR_PAGE_02
Le bouton de menu permet d'accéder aux pages secondaires, qui changent selon la version du logiciel.
_Exemple : pour Nantes : zéro déchets, perturbations, jeux, configuration, à propos._

## Règles métiers interactions avec le téléphone

RM-TR_TELEPHONE_01 **not_implemented**
L’application ne nécessite pas les droits de connexion internet : les formulaires sont remplacés par des liens mailto, les actualités ne sont pas récupérées.

RM-TR_TELEPHONE_02 **not_implemented**
Durant le chargement de l’application, on affiche le logo et un texte qui décrit les dernières évolutions.

### Règles métiers gestion des langues

RM-LA_LANGUE_01
L’application fonctionne au démarrage en français.

RM-LA_LANGUE_02
L’application peut être utilisée dans d’autres langues, définies au départ : anglais actuellement.

RM-LA_LANGUE_03
Si sa traduction n’existe pas, on affiche le mot en français.

RM-LA_LANGUE_04 **not_implemented**
Le drapeau représente la langue courante.

RM-LA_LANGUE_05 
On bascule dans une autre langue en cliquant sur un bouton.

RM-LA_LANGUE_06
Les recherches s’effectuent sur les mots clés dans la langue courante.

RM-LA_LANGUE_07
Les données présentées sont celles de la langue courante.

RM-LA_LANGUE_08
Si la langue courante n'est pas définie, on prend le français.

## Règles métiers accessibilité

RM-PA_ACCESSI_01 **not_implemented**
L’application respecte le niveau d’accessibilité WCAG2.0 AA.

## Règles métiers Neutralité du net

RM-PA_NEUTRALITE_01
Le même contenu est présenté pour les versions « application » ou la version « site internet »

## Règles métiers paramétrage

RM-PA_LANGUE_01
On peut sauver la langue de l'utilisateur

RM-PA_LANGUE_02
Si un paramètre est n'est pas sauvé, on prend celui défini dans le fichier de paramétrage.
_Exemple : Le fichier ParamsDatas.js définit la clé "defaultlanguage" qui faut "fr"._

RM-PA_ADRESSE_02
On peut sauver l’adresse du domicile dans le paramétrage, pour donner des résultats plus précis.

RM-PA_SAUVE_01
Le paramétrage de l'application est conservé si on quitte l'application et que l'on relance.

RM-PA_SAUVE_02 **not_implemented**
L'utilisateur peut supprimer le paramétrage de l'application.

RM-PA_BOUTON_01
Un bouton permet d'accéder à la page de paramétrage.

RM-PA_BOUTON_02
Un bandeau clignotant est visible si le paramétrage n'a pas été réalisé.

RM-PA-ADAP_01
On peut basculer le code source de l'application (passer de la version 'Nantes' à la version 'Montpellier') en modifiant quelques chaînes de caractère. Les endroits de cette modification sont spécifiés avec l'identifiant de cette règle métier.
_Exemple : voir index.html_

RM-PA-VERSAPPLI_01
On modifie la version de l'application en modifiant certains fichiers de configuration. Les endroits de cette modification sont spécifiés avec l'identifiant de cette règle métier.

## Format JSON

Les informations présentées dans l'application sont sauvegardées au format JSON

![Diagramme de classe déchets](https://raw.githubusercontent.com/vivreanantes/VivreANantes_Complements/master/doc/export/DiagClasse_JSON.png)

Ces JSON sont issus des exportations via macro

![Diagramme de classe déchets](https://raw.githubusercontent.com/vivreanantes/VivreANantes_Complements/master/doc/export/DiagClasse_Macros.png)

## Quiz

RM-QZ_OPTIONS_01
Les options du quiz permettent de filtrer (retirer) des questions et des réponses.

RM-QZ_OPTIONS_02
Le niveau est une option du quiz.

RM-QZ_OPTIONS_03
Le mode de tri est une option du quiz.

RM-QZ_RESULT_01
Lors de l'affichage des résultats, on donne une note et un rappel des questions avec ppur chacune des questions l'information "reponses correctes ou incorrectes.

RM-QZ_RESULT_02
Si on clique sur une réponse, on ouvre une modale "réponse corrigée".

RM-QZ_RESULT_03
La modale "réponse corrigée" présente la question et sa correction (description).

RM-QZ_RESULT_04
Le rappel "réponse correcte ou incorrecte" correspond à la couleur verte et rouge.

RM-QZ_QUESTION_01
Il existe plusieurs réponses correctes possibles par questions.

RM-QZ_QUESTION_02
Les modes de collecte possibles correspondent à un code, un titre, un résumé, une image.

RM-QZ_QUESTION_03
Les questions correspondent à un code, un titre, un titre en anglais, un résumé, un résumé en anglais, une description (la "correction de la question), une description en anglais, une liste de codes de modes de collecte.

RM-QZ_QUESTION_04
La correction correspond à la réponse (description de la question) et à l'information "réponse correcte ou incorrecte".

RM-QZ-NAVIG_01
Le temps d'affichage de la réponse dépend du nombre de mots de la réponse (description) de la question.

RM-QZ-NAVIG_02
La première question est affichée des l'arrivée sur le quiz (pas de choix d'options).

RM-QZ-NAVIG_03
Il existe 3 étapes au quiz : l'affichage des questions, le changement des options, l'affichage du résultat.

RM-QZ-NAVIG_04
On peut changer les options durant l'affichage du quiz.

RM-QZ-NAVIG_05
Lorsque l'on clique sur une option durant l'affichage des questions, la modale "changement option" s'ouvre.

RM-QZ-CHANGOPT_01
La modale "changement option" montre le titre, la description et les différentes valeurs possibles de l'option, un bouton ok, un bouton annuler.

RM-QZ-OPTIONS_04
Une option correspond à un code, un titre, un titre en anglais, une description, une description en anglais.

RM-QZ-OPTIONS_05
???? Option par défaut ?????

RM-QZ-NAVIG_06
Lorsque l'on change les options on recharge un nouveau jeu de questions.

RM-QZ_QUESTION_06
Le jeu de question est un tirage aléatoire des questions après l'application des filtres des options.

RM-QZ_QUESTION_05
Le nombre de questions du jeu de questions est paramétrable.

RM-QZ_RESULT_07
Lors de l'affichage du résultat on affiche le niveau.

# Annexes

## Annexe 1

`ceci est une méthode, il y a plusieurs chemins vers Rome`


# Registration statut financier dans MediSpring
Chaque dossier en dehors forfait a un code. À ce moment, ce code est mis dans la note administrative sur la première ligne. Dans le futur, un 'statut financier alternatif' sera disponible. 
Le code pour les AMU est simplement [AMU].
> Les [ ] nous permets de rechercher après et exclurer des dossiers ou on parler d'AMU dans l'historique mais qui ne sont plus amu. 



# lister des AMU's actuels
## dans MediList
* charger tous les patients actifs
* filtrer sur code [AMU] 
* cacher les colonnes non nécessaires comme genre, email, tel pour éviter qu'ils sont exportés. > GDPR demande de toujours minimaliser les données exportées. 
* exporter comme CSV vers un dossier sous 'EXPORTS TRIMESTRIELS'

## prépare la liste des AMUs:
  - ferme tous les excels ouverts (pour éviter un bug sur l'encodage des caractères en Excel)
  - ouvre le CSV export de Medilist dans Notepad.
  - copie tout le contenu (ctrl+A, CTRL+C)
  - dans un nouveau excel, col les données dans A1.
  - convertir en colonnes :
    - Sélectionne la colonne A et fait dans la barre en haut 'Données' > 'Convertir'
    - délimité et [suivante]
    - point-virgule et [suivante]
    - dans le troisième onglet, tu peux indiquer le type de données pour chaque colonne. Je mets tout sur 'texte' et les dates sur date AMJ, mais c'est optionnelle.
  - tout à gauche, comme première colonne A, Insert une colonne 'Nom complet': dedans, tu colles le nom et prénom ensemble avec une formule comme `=E2&" "&F2`
  - enregistre comme fichier xlsx.


# exporter RDV depuis MediSpring
* Dans Outils > Rapports > Statistiques > Agenda 
* Sélectionner les options :
![image](https://github.com/KoenLeNoyer/Facturation-/assets/150908102/d11e22c6-2875-4585-82d9-7876e92c3fb2)
* [Télécharger]
* enregistre l'Excel aussi dans le dossier sous 'EXPORTS TRIMESTRIELS'


# Nettoyer la liste des RDV
## Nettoyage vite vite
* ouvre l'Excel, active la modification, 
* efface colonne A 'Patient ID' 
* *Optionnellement : efface autres colonnes inutiles : 'Créateur du RDV', 'heure du RDV', 'Durée', 'En retard', 'Présent en salle d'attente',  'En cours de consultation'*
* enregistre, ferme et rouvre le fichier (cela diminue la taille du fichier bcp, après Excel sera plus responsive).

## bug spécialité
* **efface la colonne 'Spécialité'** car cette colonne est **fausse**, elle est liée au créateur de la place dans l'agenda, pas au présentateur qui fait le RDV! *Ce bug a été signalé déjà multiple fois à MediSpring depuis juin 2022, mais reste malheureusement non résolu.*  

* Rajoute une nouvelle colonne 'Spécialisme' à côté de la colonne 'agenda'

* dans la nouvelle colonne 'Spécialisme', met M, K, I ou AS basé sur la colonne 'agenda'
    * méthode simple : utiliser les filtres en haut, sélectionne d'abord tous les médecins et met M, après fait le même pour autres disciplines
    * méthode avancée : fait un tableau / lookup table dans un deuxième onglet avec tous les prestateurs et le code M, K ou I derière. Utilise la formule RECHERCHEV.
    * l'avantage du méthode avancé est que tu peux réutiliser le tableau / lookup table la fois prochian. 

## netoyage avec filtres
* met les auto-filtres sur les données 'Données > Filtrer'

* enlever les 'type de RDV' non-consultations : par exemple réunion interne, tâche, renouvellement ordonnance, etc.

* enlever les RDV annulés ou non venus:
    * méthode A (le plus simple, mais prend plus de temps)
        * filtre la liste sur 'Annulé par le patient' = oui => efface ces lignes
        * filtre la liste sur 'Annulé par le patient tardivement' = oui => efface ces lignes
        * filtre la liste sur 'Annulé par le médecin' = oui => efface ces lignes
        * filtre la liste sur 'Pas venu' = oui => efface ces lignes
    * méthode B (avancé)
        * remplace (ctrl+h) tous les OUI par 1. *fait attention de ne pas remplacer 'oui' dans les noms (louis > l1s)*
        * Insérez une colonne après colonne 'pas venu' et dedans fait la somme des **4** colonnes devant *(Annulé par le patient, Annulé par le patient tardivement, Annulé par le médecin, Pas venu)*
        * filtrer sur cette nouvelle colonne : si la somme est plus que 0, c'est un rendez-vous à ne pas facturer. 
        * efface les lignes à ne pas facturer. 

## Nettoyage final
* *Optionnellement* : efface tous les colones sur le statut du rendez-vous (oui/non)
* en idéal, tu n'as que 5 colonnes restantes : Patient id, Date de naissance, Date de rendez-vous, Type de consultation, Agenda


# Joindre la liste des RDV avec la liste des AMU
La liste des RDV sera la base, la liste des AMU le 'lookup table' pour la fonction [RechercheV](https://www.excel-pratique.com/fr/fonctions/recherchev). Ouvre les deux listes en excel. 

## ajouter status AMU dans liste des RDV
  - Dans la liste des RDV, ajoute une colonne 'AMU'
  - dans la colonne 'AMU' fait un rechercheV vers la colonne avec les noms complets dans la liste des AMU (dans l'autre excel!)
  - exemple de la formule: `=RECHERCHEV(A2;'[liste patients AMU.xlsx]Feuil1'!$A:$I;1;FAUX)`
  - les arguments de la formule RECHERCHEV:
    - **A2** = valeur à rechercher (donc le nom complet dans le fichier RDV)
    - **'[liste patients AMU.xlsx]Feuil1'!$A:$I** = La zone de recherche : donc les colonnes dans le fichier AMU ou on trouve le nom complet et éventuellement des colonnes en plus si on veut retourner des autres colonnes que la colonne de recherche.)
    - **1** = colonne de retour: dans les colonnes à rechercher, le numéro (donc chiffre) de la collone à retourner
    - **FAUX** = recherche exacte, jamais oublier le faux, si non les résultats sont _non fiable_

  - Filtre la liste des RDV sur colonne 'AMU' (il faut enlever et réappliquer l'auto-filtre)
    - les lignes avec un noms, sont des RDVs d'un AMU
    - les lignes avec #N/A sont des RDV des autres patients > efface tous ces lignes avec #N/A

Après cettes étapes, la liste des RDV sera beaucoup plus courte. Sur les >6000 RDV dans un trimestre, je terminera avec 170 RDV AMU. D'ont 100 chez les Médecins. 

Enregistre l'excel, ferme-le et reouvre-le. 

## ajoutez données administratives à la liste des RDV
Pour ajouter des données administratives aux lignes des RDV, vous pouvez utiliser maintenant cette colonne AMU et simplement changer le troisième argument de la formule Recherchev. Cet argument est le numéro de la colonne à retourner.  

2 pour numéro dossier du patient:
```
=RECHERCHEV(A2;'[liste patients AMU.xlsx]Feuil1'!$A:$I;2;FAUX)`
```

8 pour le code postal : _(très utile pour séparer la liste par CPAS!)_
```
=RECHERCHEV(A2;'[liste patients AMU.xlsx]Feuil1'!$A:$I;8;FAUX)
```
Ce numéro peut être différent chez vous ! selon les manipulations faites avant sur les colonnes.

## Trier la liste
N'oublie pas de trier la liste sur Date de RDV et/ou Présentateur selon les besoins de votre équipe/CPAS. 

Pour faire des attestations sur papier:
- dans les auto-filtres : je trie d'abord sur date de RDV et après prestateur. 
- j'ajoute une colonne code INAMI et une colonne montant (basé sur la colonne type de RDV) => diminue largement les erreurs sur les attestations ! 
  - 101076 pour consultation normal
  - 103132 pour visite à domicile
  - 101732 pour téléconsultation (post-covid)
  - [Nomensoft INAMI](https://webappsa.riziv-inami.fgov.be/Nomen/fr/search)

Pour envoyer vers le CPAS: 
- dans les auto-filtres: je trie d'abord sur date de RDV et après sur Nom du patient. 
 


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
  — Insert une colonne 'Nom complet' après Firstname et colle le nom et prénom ensemble.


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


# Filtrer la liste des RDV sur AMU


 


ceci est une méthode, il y a plusieurs chemins vers Rome 


# Registration statut financier dans MediSpring
Chaque dossier en dehors forfait a un code. À ce moment, ce code est mis dans la note administrative sur la première ligne. Dans le futur, un 'statut financier alternatif' sera disponible. 
Le code pour les AMU est simplement [AMU].
> Les [ ] nous permets de rechercher après et exclurer des dossiers ou on parler d'AMU dans l'historique mais qui ne sont plus amu. 



# exporter liste des AMU's dans MediList
* charger tous les patients actifs
* filtrer sur code [AMU] 
* cacher les colonnes non nécessaires comme genre, email, tel pour éviter qu'ils sont exportés. > GDPR demande de toujours minimaliser les données exportées. 
* exporter comme CSV vers un dossier sous 'EXPORTS TRIMESTRIELS'

# exporter RDV depuis MediList
* Dans Outils > Rapports > Statistiques > Agenda 
* Sélectionner les options :
![image](https://github.com/KoenLeNoyer/Facturation-/assets/150908102/d11e22c6-2875-4585-82d9-7876e92c3fb2)
* [Télécharger]
* enregistre l'Excel aussi dans le dossier sous 'EXPORTS TRIMESTRIELS'

# Nettoyer la liste des RDV
* ouvre l'Excel, active la modification, 
* efface colonne A 'Patient ID' (et éventuellement efface aussi les colonnes 'Créateur du RDV', 'heure du RDV', 'Durée')
* **efface la colonne 'Spécialité'** car cette colonne est **fausse**, elle est liée au créateur de la place dans l'agenda, pas au présentateur qui fait le RDV! *Ce bug a été signalé déjà multiple fois a Medispring depuis juin 2022, mais reste malheureusement non résolu.*  
* enregistre et rouvre le fichier (cela diminue la taille du fichier bcp, après Excel sera plus responsive).

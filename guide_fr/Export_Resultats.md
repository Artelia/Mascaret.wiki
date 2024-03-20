## 5.9 Exportation des résultats pour les Profils, Outputs,ou Stations
L'option d'exportation de résultats vise à simplifier le processus d'exportation global des données pour tous les événements ou scénarios-runs à une position spécifique, principalement une station (c'est-à-dire une section définie dans la table des sorties avec une observation associée). Cependant, il est également possible d'extraire des données pour d'autres points de sortie ou pour même un profil.

---

:bulb: **Astuce :**
<ul>

_Le format OTAMIN est accéssible seulement pour les stations._

</ul>

---

Cette option se trouve dans le menu "Post-Treatment" -> "Export Results"

![export_res.PNG](images/windows/export_res0.png)

###  Étapes d'exportation:

**1. Choix des run et des scénario à exporter.**
- Sélectionnez les runs et les scénarios dont vous souhaitez exporter les données.
- Vous pouvez choisir d'exporter tous les runs et scénarios ou sélectionner des éléments spécifiques.

**2. Choix du type de données à exporter.**

- Vous pouvez choisir d'exporter des profils, des sorties (outputs) ou des stations.
- Les stations sont des sorties avec des observations associées.

![export_res.PNG](images/windows/export_res.PNG)

**4. Choix des variables à exporter.**
- Sélectionnez le format de sortie, si il y a plusieur choix
- Les format disponible:
  - Le format CSV : 
    - il faudra alors sélectionner les variables que vous souhaitez exporter.
    - Un fichier par position
  - Le format OTAMIN (format possible seulement lors de l'exportation de station) :
    -  les variables seront adpatées aux observations disponibles.
    -  Un fichier par station par variable et scénario
  
![export_res2.PNG](images/windows/export_res2.PNG)

### Formats d'exportation:


Le fichier CSV contient les données suivantes  :
- Run
- Scénario
- Variables
- Dates
- Valeurs

Exemple de fichier CSV:
```
# Run;Scenario;Variables;Dates;Values 
Unsteady;Janv09;Z;01-15-2009 00:00;5.85
Unsteady;Janv09;Z;01-15-2009 01:00;5.85
.
.
.
```

Le fichier OTAMIN contient les données suivantes :
- Stations (en-tête)
- Grandeurs(en-tête)
- Modèles(en-tête)
- Dates
- Observations
- Prévisions

Exemple de fichier OTAMIN:
```
Stations;J850231001	
Grandeurs;H	
Modeles;Unsteady-Janv09	
# JJ-MM-AAAA HH:MM;OBS;PREV
01-15-2009 00:00;6.248;5.85
01-15-2009 01:00;6.248;5.85
01-15-2009 02:00;6.238;5.837
.
.
.
```


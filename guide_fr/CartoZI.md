## 5.10 Export CartoZI
L'option Export CartoZI est une fonctionnalité du plugin qui permet d'exporter les résultats de simulation vers des formats SIG adaptés pour le plugin cartoZI cf. <a href="http://wikhydro.developpement-durable.gouv.fr/index.php/CartoZI">http://wikhydro.developpement-durable.gouv.fr/index.php/CartoZI</a>.

Deux types de couches géométriques peuvent être créées :

-	Profils : cette couche contient des profils, avec pour attributs la cote d’eau (ou la charge) et son abscisse.
Vous pouvez choisir d'exporter la valeur maximale, minimale ou à un pas de temps spécifique.
-	Casiers ("Basins"): Cette couche contient des polygones des « basins » avec la valeur de la cote d'eau (ou charge) associée. Vous pouvez choisir d'exporter la valeur maximale, minimale ou à un pas de temps spécifique.

L'option CartoZI se trouve dans le menu "Post-Treatment" -> "Export CartoZi"

![uicartoZI.png](images/windows/cartoZI_0.png)

## Interface graphique:

L'interface graphique de Export CartoZI est divisée en plusieurs sections :

**1. Choix du run, du scénario et des paramètres:**

- **Run**: Sélectionnez le run dont vous souhaitez exporter les résultats.
- **Scenario**: Sélectionnez le scénario à partir duquel les données seront extraites.
- **Parameter**: Choisissez les variables à exporter :
  - Hauteur d'eau ("water level")
  - Charge ("hydraulic head")

**2. Options de création des profils:**

- Choisir d'exporter la couche profil 
  - Ajout de profils supplémentaires: cochez la case pour ajouter des profils supplémentaires.
  - Sélectionnez une couche de profil à ajouter
  - Choisissez le champ de la couche qui sera utilisé pour nommer les nouveaux profils.

- Choisir d'exporter la couche Casier ("basins"), s'il y a des casiers existants.

**3. Répertoire d'exportation:**
- Choisissez le répertoire où vous souhaitez exporter les fichiers shapefile.  
  
**4. Exécution de l'exportation:**

- Cliquez sur le bouton "_Export Shapefiles_" pour lancer l'exportation des données.
- Formats d'exportation des données vers des fichiers shapefile (.shp) 
  
![uicartoZI.png](images/windows/cartoZI.png)
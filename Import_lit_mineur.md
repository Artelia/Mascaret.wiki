## Importation du lit mineur/majeur à partir de layer Qgis

Importation du lit mineur/majeur à partir d'un layer QGIS
L'importation du lit mineur/majeur à partir d'un layer QGIS permet de définir le lit mineur et majeur de manière géométrique et géoréférencée. Cette fonctionnalité est décomposer en plusieurs étapes :
- l'importation des lignes "**Import Beds limit polyline**"
  - cela revient à calculer les intersections avec les profils et à ajouter l’information dans la table profil "_rightminbed_g_", "_leftminbed_g_", "_rightstock_g_", "_leftstock_g_"
  - Lors de la validations, les limites lit mineur et majeur importées sont visibles dans l’édition du profil. 
- L'application sur les profils "**Apply Bed limits imported**"
  -  Cela permet d'appliquer de manière automatique sur l’ensemble des profils ou sur un ensemble de profils sélectionnés, les limites lit mineur ou majeur
- "**Update River minor bed geometries**"
  - cette dernière mes seuelement à jours la visualisation

Ces trois nouvelles  fonctionnalités  se trouvent sous le menu :**Tools**> **Profils Tools**

![impor_prof_geo.png](images/windows/impor_prof_geo.png)


### GUI

#### Import Beds limit polyline
![impor_prof_geo3.png](images/windows/impor_prof_geo3.png)

**1. Selection de la branche**
- Selection de la branche 
- Dans le cas de profils selectionné, il est possible de faire l'importation seulement sur ces profils selectionnées.
**2. Selection du layer à importer**
- Selection du layer à importer
- Si des objets géométriques sont selectionnés dans le layer, il est alors possible d'importer seulement la selection
**3. Selection de la limite associée**
- Selection du type de limite:
  - lit mineur
  - lit majeur
**4. Lancement de l'analyse**
- Lancer "_Start Analysis_"
  - Une analyse est faites pour vérifier pour chaque profil si l'importation est valide
- Il est alors possible de visualiser :
  - les polylignes valides,  
  - celles utilisable mais avec une remarque(Warning),
  - celles erreur
  
![impor_prof_geo4.png](images/windows/impor_prof_geo4.png)

**5. Enregister**
- Avant d'enregistrer les limites au profils associé, vous pouvez choisir de decocher les profils que vous voulez ignorer à cause de warning par exemple.
  

**6. Visualisation dans l'edition de profil**
- Les polylignes importés sont visibles dans l'edition de profil par des ligne pointillé de couleur :
  - rouge pour le lit mineur
  - vert pour le lit majeur

![impor_prof_geo2.png](images/windows/impor_prof_geo2.png)

- Il y a des différent bouton permettant de supprimer où de définir les zone en ce basant sur les lignes pointillées.

### Apply Bed limits imported
Ce second menu permet d'appliquer de manière automatique sur l'ensemble d'une branche les limites du lit mineur ou majeur en fonction des polylignes importées préalablement.

**1. Selection de la branche**
- Selection de la branche 
- Dans le cas de profils selectionné, il est possible de faire l'importation seulement sur ces profils selectionnées.
  
**2. Selection de la limite associée**
- Selection du type de limite:
  - lit mineur
  - lit majeur droit
  - lit majeur gauche
  - limite de la zone de stockage droit
  - limite de la zone de stockage gauche

![aply_prof_geo.png](images/windows/aply_prof_geo.png)

**4. Lancement de l'analyse**
- Lancer "_Start Analysis_"
  - Une analyse est faites pour vérifier pour chaque profil si l'application est valide
- Il est alors possible de visualiser :
  - les polylignes valides,  
  - celles utilisable mais avec une remarque(Warning),
  - celles en erreur
  
![aply_prof_geo2.png](images/windows/aply_prof_geo2.png)

**5. Enregister**
- Avant d'enregistrer les limites au profils associé, vous pouvez choisir de decocher les profils que vous voulez ignorer à cause de warning par exemple.

### Update River minor bed geometries
- Ce dernier menu permet de mettre à jours la visualisation des lits mineur et majeur sur la fenêtre géographique. 
  
![updat_prof_geo2.png](images/windows/updat_prof_geo2.png)

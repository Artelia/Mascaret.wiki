# 4.10. Qualité d'eau 
Plusieur étapes sont à effectuer lors de l'utilisation de l'un des modules de qualité d'eau:
- l'onglet **Water Quality** de la table **extremities**
- la table **tracer_lateral_inflows** dans le cas d'un apport.
 - Ainsi que de compléter les deux menus  :
    - le menu de paramètre ![parameterWQ.png](images/icones/parameterWQ.png)
    - le menu de création des lois ![lawWQ.png](images/icones/lawWQ.png)



## 4.10.1. Menu de création des lois 
 - Cliquer sur le menu ![lawWQ.png](images/icones/lawWQ.png)

Le menu permet d'éditer, de supprimer, ou de créer de nouvelles lois ainsi que de les visualiser.

![law1_wq.png](images/windows/law1_wq.png)

- En cliquant sur "**Edit Law**", un menu d'édition de la loi selectionnée s'ouvre.

![law2_wq.png](images/windows/law2_wq.png)

- Il est alors possible d'ajouter les lignes une par une, ou bien d'importer un fichier au format suivant :
-  Si la ligne commence par '**#**' alors la ligne est ignorée
 - les  colonnes sont séparées par des '**;**' 
 
Exemple dans le cas du module thermique où il n'y a que la variable température comme traceur:
```
# loi_test
#temps en s; T ; 
0 ; 20 ; 
1843200 ;  25; 
[...]
```

## 4.10.2. Table de création de lois
Pour associer les lois avec des extrémités, il faut se rendre dans l'onglet '**Water Quality**' lorsque vous ouvrez la table '**extremities**' ou lorsqu'une nouvelle extrémité est créée. 

![table_wq.png](images/windows/table_wq.png)

Il est également possible de créer des apports pour les traceurs. La table correspondante est la table
'**tracer_lateral_inflows**'. 

![table1_wq.png](images/windows/table1_wq.png)


## 4.10.3. Menu de paramètres  

### 4.10.3.1. Choix du module de qualité d'eau

Dans ce premier onglet, il faut choisir le module de qualité d'eau qui sera ajouté au modèle. 

![param1_wq.png](images/windows/param1_wq.png)

Les différents modules de qualité d'eau à disposition sont:
- Thermic
- Micropol
- EUTRO
- Biomass
- O2
- Transport de traceur pur, sans réaction (ajout de traceur par l'utilisateur)


---

:warning: **Attention :**
<ul>

_Cocher bien la case d'activation du module de qualité d'eau pour qu'il soit pris en compte. Si non le module sera ignoré pendant le calcul._

</ul>

---

### 4.10.3.2. Initialisation pour la qualité d'eau 

L'onglet '**Initial Concentrations**' permet d'ajouter l'initialisation des biefs si besoin. 
L'édition s'effectue comme la création de loi. Cependant, au lieu d'avoir le temps dans la première colonne, il y a le numero de la branch (1er colonne) et l'abscisse du Pk (2nd colonne) avant les valeurs des traceurs.

![param2_wq.png](images/windows/param2_wq.png)

---

:warning: **Attention :**
<ul>

_Cocher la case de l'initialisation voulue._

</ul>

---




### 4.10.3.3 Paramètres générales
Dans cet onglet, on choisit les différents paramètres pour le module choisi comme :
- la fréquence de calcul des traceurs.
- la méthode de convection
- l'option de diffusion
- les processus pris en compte pour chaque traceur (convection, diffusion)


![param5_wq.png](images/windows/param5_wq.png)

- le bouton '**Physical parameters**' : permet de choisir les différentes grandeurs physiques des traceurs. Les variables dans le menu dépendent du module choisi (voir l'exemple de la biomass ci-dessous).
    - le bouton '**Default Values**' permet de mettre les valeurs par defaut.

![param7_wq.png](images/windows/param7_wq.png)

- le bouton '**meteo parameters**' : est utilisé seulement dans le cas du module thermic, pour prendre en compte la variation des conditions météo dans le temps.
    - Le menu des paramètres météorologique permet de choisir le choix de la météo en la cochant dans la liste.

    ![meteo_wq.png](images/windows/meteo_wq.png)

    - De plus, il est possible dans ce menu de d'éditer/ supprimer ou créer une météo.
        - Pour la création d'une météo, il faut cliquer sur le bouton '**New Setting**'.
        - Puis ajouter les données météorologiques. 
        - Dans le cas d'une modélisation d'évènement, il est possible d'ajouter une date de référence pour dater les données.
        - Enfin, un fichier météo peut être importer avec le bouton '**Import**' lors de la création d'une météo. Exemple de fichier:
        ```
        # Test
        #Time ; Air temp. ; Saturatinon vapor pres. ; Wind velo.  ;  Nebulosity ; Solar rad. ; Atmo Pres. 
        0 ; 19.28 ; 14.87 ; 0.57 ; 0.95 ; 897.80 ; 992.58
        86400 ;  22.30 ; 17.76 ; 1.97 ; 4.95 ; 678.41 ; 991.06
        172800 ; 19.36 ; 20.02 ; 1.72 ; 7.23 ; 422.26 ; 991.51
        259200 ; 17.96 ; 17.01 ; 1.06 ; 5.58 ; 613.37 ; 992.07
        [...]
        ```
![meteo1_wq.png](images/windows/meteo1_wq.png)

### 4.10.4. Onglet '**Results**'

Le choix pour les sorties du modèle se font dans l'onglet '**Results**'.

![param6_wq.png](images/windows/param6_wq.png)



## 4.4. Apports intermédiaires
La couche '**lateral_inflows**' contient sous forme de points les apports latéraux (par exemple les différents affluents).
Le champ '**method**' est remplit selon le même formalisme que pour la couche '**extremities**'. [§ 4.1.1](Creation_model#411-Extrémités)


### 4.5. Sortie
Dans Mascaret, deux possibilités pour les sorties de résultats (voir [§ 4.9](#49-Paramètres-de-calcul)) :
- l'ensemble des points de calcul
- des points définis par l'opérateur

La couche '**outputs**' contient sous forme de points les sorties souhaitées par l'opérateur.
L'emplacement doit être très précis : l'abscisse du point doit correspondre exactement à l'abscisse d'un profil. Pour cela, utiliser l'accrochage des couches dans QGis (menu **Projet > Options d'accrochage**) pour sélectionner l'intersection d'une branche et d'un profil en travers.

Le code correspond au code site hydro.
Le champ '**zéro**' (zéro d'échelle de la station hydro en m NGF) permet de faire la correspondance entre les observations en cote locale et le modèle en NGF.


## 4.6. Casiers
Il est possible de représenter certaines zones du lit majeur par des casiers. Les casiers ('**basins**') peuvent avoir des liaisons ('**links**') avec n'importe quel bief ('**branch**') ou entre différents casiers.

Exemple modèle Oise :

![casier1.png](images/windows/casier1.png)

Les casiers sont pris en compte dans les calculs si le paramètre '**Presence of river basins**' est coché depuis le menu **Parameters > Physic model**.

![casier2.png](images/windows/casier2.png)


Il est également possible d'activer ou de désactiver les liaisons et/ou les casiers pour tester leur influence. Attention désactiver un casier conduit à désactiver automatiquement les liaisons associées au casier, le contraire n'est pas vrai!.

### 4.6.1. Couche Basins
#### 4.6.1.1. Création d'un casier
- Sélectionner la couche Basins et basculer en mode édition
- Ajouter une entité

![casier3.png](images/windows/casier3.png)

#### 4.6.1.2. Saisie d'un casier
Le casier est décrit par une loi hauteur – surface – volume. Chacun de ces paramètres doit être saisi sous forme d'une série régulière de nombres entiers séparés d'un espace. En particulier, l'écart entre les hauteurs doit être constant (ex : 1m).

La loi hauteur - surface - volume peut être saisie à la main :

![casier4.png](images/windows/casier4.png)

#### 4.6.1.3. Génération de la loi surface – volume

La loi hauteur - surface - volume peut également être générée automatiquement si un MNT décrivant ces casiers est chargé dans le projet. Les paramètres hauteur – surface - volume des casiers sélectionnés sont alors calculés tous les mètres à partir du point bas du casier.
- Charger le MNT dans le projet et le renommer DEM_basins.
- Sélectionner la couche basins
- Sélectionner un, plusieurs (**shift+**), ou la totalité des casiers (**Ctrl-A**)

![casier5.png](images/windows/casier5.png)

- Sélectionner l'action Generate water storage relationship

![casier6.png](images/windows/casier6.png)

- Cliquer sur le casier sélectionné pour exécuter l'action. Si plusieurs casiers sont sélectionnés, un seul clic suffit pour l'exécution de l'action sur l'ensemble des casiers.

A l'exécution de l'action, les messages suivants peuvent apparaître dans la fenêtre principale de QGis :
- Si la couche **DEM_basins** n'est pas présente, l'algorithme ne peut aboutir.

![casier7.png](images/windows/casier7.png)

- Si la couche **DEM_basins** est présente mais ne recouvre pas un des casiers sélectionnés, l'algorithme calculera la loi surface-volume uniquement pour les casiers recouverts par le MNT. Pour les casiers hors du MNT, les paramètres devront être saisis manuellement.

![casier8.png](images/windows/casier8.png)

- Si aucun casier n'est sélectionné.

![casier9.png](images/windows/casier9.png)

- Si la loi surface - volume a bien été générée pour un ou plusieurs casiers.

![casier10.png](images/windows/casier10.png)

![casier11.png](images/windows/casier11.png)

Il est possible de vérifier la loi hauteur - surface - volume ainsi générée pour un casier. En découpant au préalable le MNT sur le casier, l'algorithme **Grass7 r.lake.layer** permet de calculer la surface et le volume occupées par un lac dans le casier à une hauteur donnée. La loi surface volume du plugin mascaret et l'algorithme **r.lake.layer** s'accordent ainsi généralement à 0.1 % près.

### 4.6.2. Couche Links
#### 4.6.2.1. Création d'une liaison casier-casier et casier-bief
- Configurer les options d'accrochage dans le menu Préférences.

![casier12.png](images/windows/casier12.png)

- Sélectionner la couche Links puis basculer en mode édition ![edit.png](images/icones/edit.png) et ajouter une entité ![layer-vector-add.png](images/icones/layer-vector-add.png) (cercle rouge sur l'image ci-dessous)

![casier13.png](images/windows/casier13.png)

#### 4.6.2.2. Saisie d'une liaison

Le premier onglet concerne les informations générales de la liaison. Toutes ces informations doivent être saisies à l'exception de l'abscisse calculée automatiquement et du numéro de casier de fin de liaison s'il s'agit d'une liaison casier – bief.

![casier14.png](images/windows/casier14.png)

Les onglets suivants concernent le type de liaison choisie : respectivement seuil, chenal, siphon ou orifice.

![casier15.png](images/windows/casier15.png)

### 4.6.3. Désactivation de casiers et liaisons

Pour déterminer l'influence d'un ou plusieurs casiers sur la dynamique de crue, il est possible de les désactiver en fixant l'attribut active à False. Les liaisons associées sont automatiquement désactivées.

![casier16.png](images/windows/casier16.png)

Les casiers et liaisons désactivées n'apparaissent alors plus dans la zone d'informations du calcul.

![casier17.png](images/windows/casier17.png)



### 4.6.4.  Liaison Mobile (Movable Links)
Cette fonctionnalité permet de simuler des ouvrages hydrauliques de type vanne ou rupture de digue se trouvant sur les liaisons.

#### 4.6.4.1 Description des méthodes de régulation

Pour simuler le déplacement d’une vanne ou l’ouverture d’une rupture de digue, les API sont utilisées pour modifier les caractéristiques des orifices ou des seuils :

- **Orifices** : modification de la cote de radier et du tablier, en fonction de la position de la vanne et du temps ;
- **Seuils** : modification de la cote du seuil et sa largeur.


Trois méthodes de régulation sont disponibles :

- **Regulation by a time law** : cette méthode permet de décrire la manœuvre de la vanne en fonction du temps, en modifiant progressivement sa cote.

- **Regulation based on a value** : Cette méthode utilise une consigne pour ajuster la position de la vanne à partir d’une cote ou d’un débit mesuré à un point de contrôle. Elle est particulièrement utile pour simuler des vannes anti-inondation par exemple.

- **Fuse weirs** (Seuil Fusible): cette méthode permet de représenter la rupture d’une digue, en modifiant la largeur et la cote du seuil  à partir d'un temps ou à partir d’une cote ou d’un débit mesuré à un point de contrôle.

---

:warning: **Attention :**
<ul>

_Pour les méthodes "Regulation by a time law" et "Regulation based on a value", la rupture de l’ouvrage est possible. Elle est déclenchée lors que la cote de rupture (`Breaking value`) est supérieur à celle mesurée à l’abscisse de la liaison ou au niveau du casier de contrôle. La rupture consiste à supprimer la vanne et à modifier la cote du radier à la valeur finale définie (`Level after breaking`).
Les paramètres de rupture sont définis dans les interfaces graphiques correspondantes._

</ul>

---


#### 4.6.4.2. Menu du choix du seuil mobile

- Il faut dans un premier temps créer une liaison (links) de type «**Weirs**» ou «**Culvert**» , voir [§ 4.6.2 ](#462-Couche-Links).

- Par la suite, vous pouvez trouver le menu sous **`Tools> Movable Links`** pour que la liaison soit considerée comme mobile.

 ![struct_mob3.png](images/windows/mobil_lk_menu.png)

- Sélectionner la liaison pour pouvoir choisir entre les méthodes de régulation disponible. La sélection devrait se surligner en bleu comme dans la Figure ci-desssous.
 
![struct_mob4.png](images/windows/mobil_lk_main.png)

- Après avoir choisi la méthode, il faut cliquer sur **`Edit`** pour pouvoir éditer les paramètres. 

Notez enfin qu'il faut cocher la case pour activer la liaison mobile dans les calculs.

##### 4.6.4.3 Regulation by a time law

Cette méthode permet de piloter le déplacement de la cote du radier en fonction du temps pour les liaisons de type seuil, et la cote du radier ou celle du tablier pour les liaisons de type orifice.

![lk_mob3.png](images/windows/mobil_lk_temp.png)

L’interface est structurée autour de plusieurs types de paramètres :

**Paramètres de rupture** :
- `Breaking value` : cote d’eau à partir de laquelle la rupture est déclenchée (la cote de rupture est comparée à celle du point d'acroche de la liaison).
- `Level after breaking` : cote du radier après rupture.
- `Control breaking basin` : dans le cas d’une liaison casier-casier, sélectionner du casier qui sera le point de contrôle.

![lk_mob3.png](images/windows/mobil_lk_tmp.png)

**Paramètres numériques** :
- `Write results all N time steps` : fréquence d’enregistrement (par défaut, tous les pas de temps).

**Graphique temporel de pilotage** :
- Un tableau ayant deux colonnes : temps, cote de la vanne
- Boutons `Add Line` / `Delete Line` : ajout ou suppression de lignes.
- Bouton `Clear data` : efface les données du tableau.
- Bouton `Import` : permet d’importer un fichier CSV via le bouton correspondant :
    - Les lignes commençant par `#` sont ignorées (commentaires).
    - Le fichier CSV doit utiliser le séparateur `;` et respecter le format suivant :

    ```
    Time0 ; cote0
    Time1 ; cote1
    …
        ```
Une fois les modifications effectuées, cliquer sur **OK** pour valider.

##### 4.6.4.4 Regulation based on a value

Cette méthode permet une régulation de la vanne en fonction d'une valeur consigne, qui peut être soit une cote, soit un débit.

L'algorithme de régulation peut être décrit comme suit :
<blockquote > 

Début du calcul :

    Si l'option "Hold initial level until first opening" est cochée :
        → Maintien de la vanne à la position "Initial level of the gate" jusqu’à la première ouverture.
Sinon :

    Si (Valeur_fermeture ≤ valeur_régulation ≤ Valeur_ouverture) :
        → Maintien de la vanne dans son état actuel.

    Sinon si (valeur_régulation > Valeur_ouverture) :
        → Ouvrir la vanne jusqu’à la cote du radier ou la cote du tablier.

    Sinon si (valeur_régulation < Valeur_fermeture) :
        → Fermer la vanne jusqu’à la cote d’arrêt ("Movement stop elevation").
</blockquote > 


![lk_mob4.png](images/windows/mobil_w_regV.png)


**Paramètres de la vanne** :
- `Mobile part` : dans le cas d’une liaison de type orifice, il est possible de choisir si la vanne est située côté radier ou côté tablier.
- `Opening Velocity`, `Closing Velocity` : vitesses d’ouverture et de fermeture de la vanne.
- `Movement Stop` : cote à laquelle la vanne s’arrête.
- `Initial level of the gate` : cote initiale de la vanne.
- `Hold initial level until first opening` : option permettant de maintenir la cote initiale de la vanne jusqu’à sa première ouverture.

**Paramètres numériques** :

- `Step time criterion` : critère temporel d’application de la régulation.
  - `N Time step` : nombre de pas de temps entre deux mouvements de la vanne.
  - `Time step` : durée d’un pas de temps entre deux mouvements.
- `Regulation time step` / `N Regulation time step` : durée ou nombre de pas de temps entre deux régulations.
- `Write results all N steps` : fréquence d’écriture des résultats.
- `The max increment of each movement` : déplacement maximal autorisé entre deux itérations.

**Paramètres de régulation** :

- `Variable of regulation` : variable utilisée pour la régulation, soit le débit (`Flow rate`), soit la cote d’eau (`Water level`).
- `Control point` : pour les liaisons bief-casier, il est possiblde choisir soit l’abscisse du point de contrôle dans le bief soit le casier de contrôle (par défaut, l’abscisse de la liaison est utilisée). Pour les liaisons casier-casier, le choix du casier de contrôle est demandé. (Notez si un casier de contrôle est utilisé seul la variable de régulation `Water level` est disponible.)
- `Closing level value` : valeur de consigne pour la fermeture de la vanne.
- `Opening level value` : valeur de consigne pour l’ouverture de la vanne.

**Paramètres de rupture** :
- `Breaking value` : cote d’eau à partir de laquelle la rupture est déclenchée. Pour les liaisons bief-casier, cette cote est comparée à celle du point d’accroche de la liaison.
- `Level after breaking` : cote du radier après rupture.
- `Control breaking basin` : dans le cas d’une liaison casier-casier, sélectionner le casier qui servira de point de contrôle.

Un bouton permet également de réinitialiser les paramètres à leurs valeurs par défaut.

Une fois les modifications effectuées, cliquer sur **OK** pour valider.

##### 4.6.4.5 Seuils fusibles (Fuse weirs)

Cette méthode de régulation permet de représenter la rupture d’une digue en modifiant la largeur en fonction du temps et la cote du seuil à une valeur fixé. 
La rupture peut être déclenchée :
- soit à partir d’un temps (`Break at a time`) ;
- soit à partir d’une cote ou d’un débit mesuré à un point de contrôle (`Break at a value`).

L’interface graphique pour la méthode `Break at a value` est illustrée ci-dessous :

![lk_mob5.png](images/windows/mobil_lk_fus.png)

Pour la méthode `Break at a time`, seul le cadre des paramètres diffère :

![lk_mob5.png](images/windows/mobil_lk_fus2.png)

**Paramètres de rupture** :
- `Method` : choix de la méthode de rupture, soit en fonction d’une valeur (`Break at a value`), soit en fonction d’un temps donné (`Break at a time`).
- `Time of the break` : valeur du temps de simulation à partir duquel la rupture se produit.
- `Variable of regulation` : variable utilisée pour la régulation, soit le débit (`Flow rate`), soit la cote d’eau (`Water level`).
- `Control point` : pour les liaisons bief-casier, il est possible de choisir soit l’abscisse du point de contrôle dans le bief, soit le casier de contrôle (par défaut, l’abscisse de la liaison est utilisée). Pour les liaisons casier-casier, le choix du casier de contrôle est demandé.
- `Write results all N steps` : fréquence d’écriture des résultats.
- `Breaking value` : Valeur à partir de laquelle la rupture est déclenchée. Pour les liaisons bief-casier, cette cote est comparée à celle du point d’accroche de la liaison.
- `Level after breaking` : cote du radier après rupture.

**Graphique temporel de pilotage** :
- Tableau avec deux colonnes : temps et largeur du seuil (les largeurs < 0.05 m sont considérées comme égales à 0.05 m).
- Boutons `Add Line` / `Delete Line` : ajout ou suppression de lignes.
- Bouton `Clear data` : efface les données du tableau.
- Bouton `Import` : permet d’importer un fichier CSV :
    - Les lignes commençant par `#` sont ignorées (commentaires).
    - Le fichier CSV doit utiliser le séparateur `;` et respecter le format suivant :

    ```
    Time0 ; largeur0
    Time1 ; largeur1
    …
    ```

Une fois les modifications effectuées, cliquer sur **OK** pour valider.



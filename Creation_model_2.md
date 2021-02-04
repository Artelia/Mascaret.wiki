## 4.4. Apports intermédiaires
La couche '**lateral_inflows**' contient sous forme de points les apports latéraux (parexemple les différents affluents).
Le champ '**method**' est remplit selon le même formalisme que pour la couche '**extremities**'. [§ 4.1.1](Creation_model#411-Extrémités)

## 4.5. Casiers
Il est possible de représenter certaines zones du lit majeur par des casiers. Les casiers ('**basins**') peuvent avoir des liaisons ('**links**') avec n'importe quel bief ('**branch**') ou entre différents casiers.

Exemple modèle Oise :

![casier1.png](images/windows/casier1.png)

Les casiers sont pris en compte dans les calculs si le paramètre '**Presence of river basins**' est coché depuis le menu **Parameters > Physic model**.

![casier2.png](images/windows/casier2.png)


Il est également possible d'activer ou de désactiver les liaisons et les casiers pour tester leur influence. Attention à rester cohérent lors des désactivations : les liaisons ne sont pas désactivées automatiquement lorsqu'on désactive un casier.

### 4.5.1 Couche Basins
#### 4.5.1.1 Création d'un casier
- Sélectionner la couche Basin et basculer en mode édition
- Ajouter une entité

![casier3.png](images/windows/casier3.png)

#### 4.5.1.2 Saisie d'un casier
Le casier est décrit par une loi hauteur – surface – volume. Chacun de ces paramètres doit être saisi sous forme d'une série régulière de nombres entiers séparés d'un espace. En particulier, l'écart entre les hauteurs doit être constant (ex : 1m).

La loi surface - volume peut être saisie à la main :

![casier4.png](images/windows/casier4.png)

#### 4.5.1.3 Génération de la loi surface – volume

La loi surface - volume peut également être générée automatiquement si un MNT décrivant ces casiers est chargé dans le projet. Les paramètres hauteur – surface - volume des casiers sélectionnés sont alors calculés tous les mètres à partir du point bas du casier.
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

Il est possible de vérifier la loi surface volume ainsi générée pour un casier. En découpant au préalable le MNT sur le casier, l'algorithme **Grass7 r.lake.layer** permet de calculer la surface et le volume occupées par un lac dans le casier à une hauteur donnée. La loi surface volume du plugin mascaret et l'algorithme **r.lake.layer** s'accordent ainsi généralement à 0.1 % près.

### 4.5.2 Couche Links
#### 4.5.2.1 Création d'une liaison casiers-casiers et casiers-biefs
- Configurer les options d'accrochage dans le menu Préférences.

![casier12.png](images/windows/casier12.png)

- Sélectionner la couche Links puis basculer en mode édition ![edit.png](images/icones/edit.png) et ajouter une entité ![layer-vector-add.png](images/icones/layer-vector-add.png) (cercle rouge sur l'image ci-dessous)

![casier13.png](images/windows/casier13.png)

#### 4.5.2.2 Saisie d'une liaison

Le premier onglet concerne les informations générales de la liaison. Toutes ces informations doivent être saisies à l'exception de l'abscisse calculée automatiquement et du numéro de casier de fin de liaison s'il s'agit d'une liaison casier – bief.

![casier14.png](images/windows/casier14.png)

Les onglets suivants concernent le type de liaison choisie : respectivement seuil, chenal siphon ou orifice.

![casier15.png](images/windows/casier15.png)

### 4.5.3 Désactivation de casiers et liaisons

Pour déterminer l'influence d'un ou plusieurs casiers sur la dynamique de crue, il est possible de les désactiver en fixant l'attribut active à False. Les liaisons associées doivent également être désactivées.

![casier16.png](images/windows/casier16.png)

Ces casiers et liaisons désactivées n'apparaissent alors plus dans la zone d'informations du calcul.

![casier17.png](images/windows/casier17.png)

### 4.6 Sortie
Dans Mascaret, deux possibilités pour les sorties de résultats (voir [§ 4.9](#49-Paramètres-de-calcul)) :
- l'ensemble des points de calcul
- des points définis par l'opérateur

La couche '**outputs**' contient sous forme de points les sorties souhaitées par l'opérateur.
L'emplacement doit être très précis : l'abscisse du point doit correspondre exactement à l'abscisse d'un profil. Pour cela, utiliser l'aimantation des couches dans QGis (menu **Projet > Options d'accrochage**) pour sélectionner l'intersection d'une branche et d'un profil en travers.

Le code correspond au code site hydro.
Le champ '**zéro**' (zéro d'échelle de la station hydro en m NGF) permet de faire la correspondance entre les observations en cote locale et le modèle en NGF.

## 4.7 Lois et observations
Dans le plugin, deux possibilités pour définir les lois.
### 4.7.1 Dans la table '**laws**'
- Pour conserver le fonctionnement avec Fudaa, on peut encore travailler en temps relatif et créer les lois (hydrogrammes, etc...) manuellement pour chaque crue.
    * =>   Mais l'utilisation de la méthode 'event' est plus pratique
- Elle sert désormais surtout à définir la courbe de tarage aval le cas échéant
    - Le nom de la loi doit correspondre au nom de l'extrémité à laquelle elle s'applique.
    - Pour que la **courbe de tarage** soit utilisable en événementiel, il faut lui définir des dates de validité. Plusieurs courbes de tarage peuvent être renseignées avec des dates différentes.
### 4.7.2 À l'aide des observations
#### 4.7.2.1 Événements

#### 4.7.2.2  Observations

## 4.8 Laisses de crues

## 4.9 Paramètres de calcul
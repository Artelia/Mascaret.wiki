## 4.4. Apports intermédiaires
La couche '**lateral_inflows**' contient sous forme de points les apports latéraux (par exemple les différents affluents).
Le champ '**method**' est remplit selon le même formalisme que pour la couche '**extremities**'. [§ 4.1.1](Creation_model#411-Extrémités)

## 4.5. Casiers
Il est possible de représenter certaines zones du lit majeur par des casiers. Les casiers ('**basins**') peuvent avoir des liaisons ('**links**') avec n'importe quel bief ('**branch**') ou entre différents casiers.

Exemple modèle Oise :

![casier1.png](images/windows/casier1.png)

Les casiers sont pris en compte dans les calculs si le paramètre '**Presence of river basins**' est coché depuis le menu **Parameters > Physic model**.

![casier2.png](images/windows/casier2.png)


Il est également possible d'activer ou de désactiver les liaisons et/ou les casiers pour tester leur influence. Attention désactiver un casier conduit à désactiver automatiquement les liaisons associées au casier, le contraire n'est pas vrai!.

### 4.5.1. Couche Basins
#### 4.5.1.1. Création d'un casier
- Sélectionner la couche Basins et basculer en mode édition
- Ajouter une entité

![casier3.png](images/windows/casier3.png)

#### 4.5.1.2. Saisie d'un casier
Le casier est décrit par une loi hauteur – surface – volume. Chacun de ces paramètres doit être saisi sous forme d'une série régulière de nombres entiers séparés d'un espace. En particulier, l'écart entre les hauteurs doit être constant (ex : 1m).

La loi hauteur - surface - volume peut être saisie à la main :

![casier4.png](images/windows/casier4.png)

#### 4.5.1.3. Génération de la loi surface – volume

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

### 4.5.2. Couche Links
#### 4.5.2.1. Création d'une liaison casier-casier et casier-bief
- Configurer les options d'accrochage dans le menu Préférences.

![casier12.png](images/windows/casier12.png)

- Sélectionner la couche Links puis basculer en mode édition ![edit.png](images/icones/edit.png) et ajouter une entité ![layer-vector-add.png](images/icones/layer-vector-add.png) (cercle rouge sur l'image ci-dessous)

![casier13.png](images/windows/casier13.png)

#### 4.5.2.2. Saisie d'une liaison

Le premier onglet concerne les informations générales de la liaison. Toutes ces informations doivent être saisies à l'exception de l'abscisse calculée automatiquement et du numéro de casier de fin de liaison s'il s'agit d'une liaison casier – bief.

![casier14.png](images/windows/casier14.png)

Les onglets suivants concernent le type de liaison choisie : respectivement seuil, chenal, siphon ou orifice.

![casier15.png](images/windows/casier15.png)

### 4.5.3. Désactivation de casiers et liaisons

Pour déterminer l'influence d'un ou plusieurs casiers sur la dynamique de crue, il est possible de les désactiver en fixant l'attribut active à False. Les liaisons associées sont automatiquement désactivées.

![casier16.png](images/windows/casier16.png)

Les casiers et liaisons désactivées n'apparaissent alors plus dans la zone d'informations du calcul.

![casier17.png](images/windows/casier17.png)

### 4.6. Sortie
Dans Mascaret, deux possibilités pour les sorties de résultats (voir [§ 4.9](#49-Paramètres-de-calcul)) :
- l'ensemble des points de calcul
- des points définis par l'opérateur

La couche '**outputs**' contient sous forme de points les sorties souhaitées par l'opérateur.
L'emplacement doit être très précis : l'abscisse du point doit correspondre exactement à l'abscisse d'un profil. Pour cela, utiliser l'accrochage des couches dans QGis (menu **Projet > Options d'accrochage**) pour sélectionner l'intersection d'une branche et d'un profil en travers.

Le code correspond au code site hydro.
Le champ '**zéro**' (zéro d'échelle de la station hydro en m NGF) permet de faire la correspondance entre les observations en cote locale et le modèle en NGF.

## 4.7. Lois et observations
Dans le plugin, deux possibilités pour définir les lois.
### 4.7.1. La table '**laws**'
- Pour conserver le fonctionnement avec Fudaa, on peut encore travailler en temps relatif et créer les lois (hydrogrammes, etc...) manuellement pour chaque crue.
    * =>   Mais l'utilisation de la méthode '**event**' est plus pratique
- Elle sert désormais surtout à définir la courbe de tarage aval le cas échéant
    - Le nom de la loi doit correspondre au nom de l'extrémité à laquelle elle s'applique.
    - Pour que la **courbe de tarage** soit utilisable en événementiel, il faut lui définir des dates de validité. Plusieurs courbes de tarage peuvent être renseignées avec des dates différentes.

### 4.7.2. La table d'Événements ('**events**')
La table '**events**' permet de définir des événements.

---

:bulb: **Astuce :**
<ul>

_A priori il faut faire débuter les événements un pas de temps après le début des séries_

</ul>

---
Dans le plugin, on peut définir des événements (typiquement une crue) et travailler en temps absolu.
L'ensemble des données d'observations doivent alors être préalablement chargées dans la base. cf. Menu 'observation' décrit au chapitre [§ 4.7.3](#473-Observations) :

![param1.png](images/windows/param1.png)

Une fois les données chargées, on fait appel à ces données via des formules ('method', [§ 4.1.1](Creation_model#411Extrémités) et [§ 4.4](#44-Apports-intermédiaires)) qui font le lien entre les données à une station et l'hydrogramme d'entrée. Le code hydro (1 lettre et 7 chiffres pour le moment) de la station sert de clé.

Ouvrir la table d'attributs de la couche 'events', passer en mode édition, ajouter des lignes grâce au bouton 'ajouter une entité'. Renseigner les noms d'événements et les dates de début et fin des observations (attention à choisir des dates et 'heures :minutes' où les observations sont réellement disponibles sans quoi le calcul va planter). Ce sont sur ces périodes temporelles que seront effectués les calculs.

![event1.png](images/windows/event1.png)



Warning

---

:warning: **Attention :**
<ul>

_En cochant run (t comme true dans la colonne de droite), cela active la prise en compte de l'événement pour les lancements d'un run depuis la fenêtre principale._

![bar_tools_run.png](images/windows/bar_tools_run.png)

</ul>

---

### 4.7.3.  Observations

Le menu des observations ("**obs**" ![lawObs.png](images/icones/lawObs.png)) contient l'ensemble des données mesurées aux stations. Elle permet de comparer les résultats aux observations mais également de créer les fichiers lois pour les différents hydrogrammes et limnigrammes pour les conditions aux limites.
Le menu se décompose en 4 partie :
- Une partie graphique permettant la visualisation
- Une liste des stations
- Une liste de choix de la variable à visualiser ou à editer en fonction des stations
- Une zone rassemblant les actions disponible (edition, importation, suppression)

![obs1_fr.png](images/windows/obs1_fr.png)


#### 4.7.3.1. Ajout d'observation
Pour ajouter des observations. il y a pour cela 2 méthodes possibles. 

La première est d'utiliser le bouton '**Import**' permettant l'importation à partir d'un fichier.
Les fichiers doivent être au format Scores. Exemple:

![obs3.png](images/windows/obs3.png)

---

:warning: **Attention :**
<ul>

_Attention à ne pas avoir de lignes vides à la fin du fichier._

_Les données absentes sont indiquées par le code -99.9._

_Pour une condition limite aval de type limnigraph, il faut mettre les données des hauteurs en cote NGF._

</ul>

---
 
La seconde est d'utiliser le bouton '**New Station**', puis d'entrer le nom de la station et de choisir si la variable est H ou Q. 
Par la suite le menu d'édition s'ouvre où il est alors possible d'ajouter ou de supprimer des lignes.

![obs4.png](images/windows/obs4_fr.png)

---

:bulb: **Astuce :**
<ul>

_A priori il faut faire débuter les événements un pas de temps après le début des séries observées._

</ul>

---


#### 4.7.3.2. Editer des Observations
Pour editer des observations, il faut choisir la variable à editer si la station à 2 variables a disposition. Puis utiliser le bouton '**Edit H Values**' ou '**Edit Q values**' en fonction du choix de la variables.


![obs5.png](images/windows/obs5_fr.png)

#### 4.7.3.3. Suppression

Il est possible de supprimer soit la station soit l'une des variables de la station. Ce sont réspectivement les boutons '**Delete Sation**' et '**Delete H Values**'  ou '**Delete Q values**'.


## 4.8. Laisses de crues

Pour la création de laisses de crue, il y a deux méthodes possibles. La première consiste à ajouter un point géométrique:
- Selectionner '**Flood marks**'
- Passer en mode '**Edition**' ![edit.png](images/icones/edit.png)
- '**Ajouter une entirée ponctuelle**' ![point-create.png](images/icones/point-create.png)
- Remplir les champs demandés. 

Il faut noter que le champ '**branchnum**' sera rempli automatiquement lors de la projection du point (pointillé vert sur l'image ci-dessous). Il n'est donc pas necessaire de le remplir.

![lais1.png](images/windows/lais1.png)

---

:bulb: **Astuce :**
<ul>

_Après la projection l'abscisse du point projeté peut également être modifié à la marge_

</ul>

---

---

:warning: **Attention :**
<ul>

_Cependant cette correction doit être fait sur une même branche et zone pour une représentation visuelle._

</ul>

---


Il est possible également d'importer un fichier x, y, z de repères de crues représentatifs de l'enveloppe maximale d'un
événement.
- Sélectionner les laisses grâce aux fonctions de sélection de Qgis.
- Copier : **Ctrl+C** ou **Editer > Copier** les entités
- Sélectionner la couche '**flood_marks**' et passer en mode édition
- Coller : **Ctrl+V** ou **Editer > Coller** les entités.
- Ouvrir la table d'attributs renseigner le champ '**event**' avec exactement le même nom que le champ '**name**' dans la couche '**events**' pour faire le lien entre ces laisses de crues et les observations du même événement.

![lais2.png](images/windows/lais2.png)

- Désactiver le mode édition pour enregistrer les modifications.

---

:warning: **Attention :**
<ul>

_Avec cette méthode d'ajout, il faut préciser l'abscisse et le numero de branch 'branchnum' pour pouvoir creer l'objet géographique de laisse de cures._

</ul>

---


## 4.9. Paramètres de calcul
Après avoir rempli ces différentes couches qui permettent de renseigner les conditions géométriques, hydrauliques et limite du modèle, il est possible de paramétrer et effectuer des runs.
Dans le plugin Mascaret, **cliquez** sur le pictogramme '**Parameters**' ![parameter.png](images/icones/parameter.png) depuis la fenêtre principale.

![bar_tools_param.png](images/windows/bar_tools_param.png)

Définir le mode de calcul (permanent, fluvial ou transcritique)

![param1.png](images/windows/param2.png)

En fonction du mode de calcul, il faut préciser différentes informations dans les onglets de la fenêtre qui s'affiche.

Dans l'onglet **Configuration**, il faut renseigner les informations à mettre aux conditions limites.

Il peut s'agir de fichier .loi (qui vont être créé à partir de la couche loi remplies dans l'interface QGIS), ou d'événement pour lesquels il faut charger des fichiers d'observations.

Dans les autres onglets : **modèle physique**, **condition temporel**, **condition initiale**, **résultats** et **sorties**, il faut renseigner les champs en fonction de l'objectif poursuivi pour les différents critères de calcul.


---

:warning: **Attention :**
<ul>

_Le temps maximum de calcul n'est pas pris en compte lors du calcul sur les événements de la table '**events**' (= évènements)…_

</ul>

---

---

:bulb: **Astuce :**
<ul>

_En permanent, la logique voudrait que l'on utilise des conditions limites constante. Mais Mascaret offre la souplesse de pouvoir réaliser successivement plusieurs calculs permanent en faisant évoluer temporellement les conditions limites. Il est donc possible d'imposer un hydrogramme amont évolutif afin de disposer dans un seul run permanent des résultats pour différentes conditions de débit. Pratique pour l'étude des courbes de tarage !_

</ul>

---


## 4.9.1. Option de débordement progressif

**Extrait  du guide notice LIDO (CETMEF Février 2000):**
<blockquote align="center"> 

L'option _Type de débordement progressif en lit majeur_ permet de considérer qu'il n'y a pas d'écoulement dans le lit majeur tant qu'il n'y a pas eu de débordement au-dessus des limites lit mineur/lit majeur.

Avant débordement dans le lit majeur, l'écoulement se fait donc uniquement en lit mineur, même si le lit majeur est plus bas que la cote  de débordement lit mineur/lit majeur. 

A partir du moment où la cote d'eau dépasse le niveau du point de débordement, l'ensemble du lit majeur est en principe alors, mobilisé. Cependant pour éviter une surestimation des volumes écoulés dans le lit majeur, **Mascaret effectue un débordement progressif en lit majeur. C'est-à-dire que Mascaret va considérer qu'une partie seulement de l'écoulement en lit majeur participe à l'écoulement en lit majeur participe l'écoulement, l'autre partie étant considérée comme de la zone de stockage.**


Le graphique suivant va permettre d'illustrer le phénomène et d'expliquer quelle proportion de section de lit majeur va prendre en compte Mascaret dans ses calculs.



<img style="background: white;" src="images/notice_LIDO_CETMEF_2020/param1.png" alt="param1.png">

---
- Soit Zdeb la cote de débordement dans le lit majeur
- Soit Sl la section mouillée en lit majeur sous la cote Z de la surface libre
- Soit Sb la section mouillée de lit majeur située sous la cote de débordement
---

On va considérer que  <!-- $\alpha = (Sl-Sb)/Sl$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=%5Calpha%20%3D%20(Sl-Sb)%2FSl"> représente la proportion de la zone de lit majeur située au-dessus de la cote de débordement.
La section de lit majeur prise en compte dans les calculs est donc:
 <!-- $Ss = (Sl-Sb)+\alpha\times Sb$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=Ss%20%3D%20(Sl-Sb)%2B%5Calpha%5Ctimes%20Sb">

La section de lit majeur passera donc progressivement de la valeur nulle au début du débordement à la valeur Sl lorsque la valeur de Sb deviendra négligeable devant Sl.

La largeur au miroir réellement prise en compte en lit majeur Bs est alors donné par la formule :  <!-- $Bs = Bl- (1-\alpha)^2\times Bl$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=Bs%20%3D%20Bl-%20(1-%5Calpha)%5E2%5Ctimes%20Bl">.

Ici Bl est la largeur au  miroir à la cote 2 de la surface libre en lit majeur (valeur géométrique) et, en ce cas Bs=BL pour <!-- $\alpha = 1$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=%5Calpha%20%3D%201"> et <!-- $Bs=0$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=Bs%3D0"> pour <!-- $\alpha =0$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=%5Calpha%20%3D0"> .

L'avantage de cette fonctionnalité est de ne pas surestimer les volumes de stockés, par contre l'utilisateur doit rester vigilant quant à l'utilisation de cette option, puisqu'en cas de crue debordante où on ne se pose pas la question du débordement progressif, la prise en compte ou non de cette option ne donnera pas les mêmes résultats.

Pour information, cette fonctionnalité de débordement progressif ne semble pas exister sous le logiciel Hec Ras, c'est-à-dire que soit l'écoulement se fait entre digues, soit l'ensemble du lit majeur est mobilisé (excepté d'éventuelles zones de stockages).
 
NB : L'option _type de débordement progressif en zone de stockage_ fonctionne de la même manière que cette option.

</blockquote>


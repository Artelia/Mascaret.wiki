## 4.7. Lois et observations
Dans le plugin, deux possibilités pour définir les lois.
<!--### 4.7.1. La table '**laws**'
- Pour conserver le fonctionnement avec Fudaa, on peut encore travailler en temps relatif et créer les lois (hydrogrammes, etc...) manuellement pour chaque crue.
    * =>   Mais l'utilisation de la méthode '**event**' est plus pratique
- Elle sert désormais surtout à définir la courbe de tarage aval le cas échéant
    - Le nom de la loi doit correspondre au nom de l'extrémité à laquelle elle s'applique.
    - Pour que la **courbe de tarage** soit utilisable en événementiel, il faut lui définir des dates de validité. Plusieurs courbes de tarage peuvent être renseignées avec des dates différentes.
-->
### 4.7.1. Loi 
# TODO

Un menu permet la gestion des lois autre que celle venant d'observation ("**Hydro law**", ![lawHydro.png](images/icones/lawHydro.png)).
* Hydrograph Q(t)
* Limnigraph Z(t)
* Limnihydrograph Z,Q(t)
* Rating Curve Z=f(Q)
* Rating Curve Q=f(Z)
* Weir Zam=f(Q,Z)
* Floodgate Zinf,Zup=f(t)


Format loi:
Il y a deux type de format :
- celle de chroniques temporelles (Z(t), Q(t), (Zinf,Zsup)(t))
- celle de relation (Z(Q), Q(Z), ,Zamont(Q, Zaval))

Structure générale:
```
# commentaire
[Unité de temps]
[abscisse-1][ordonnée-1 1]...[ordonnée-n 1]
.
.
.
[abscisse-n][ordonnée-1 N]...[ordonnée-n N]
```
- [Unité de temps] : caractère (1) 
- [abscisse] : numérique
- [ordonnée] : numérique



---

:bulb: **Remarque :**
<ul>

_L'unitié de temps est seulement lorsque cette variable est présente dans le fichier.
L'unité de temps peut prendre les valeurs suivantes:_
<ul>
<li>"S" : seconde</li>
<li>"M" : minute</li>
<li>"H" : heure</li>
<li>"J" : jour</li>
</ul>
</ul>

---

---

:warning: **Attention :**
<ul>

_Dans le cas d'une loi rélationnelle, la ligne [Unité de temps] n'existe pas._

</ul>

---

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
# 4. Construction d'un modèle
## 4.1. Réseau
Les couches à remplir en priorité sont les couches **extremities**" puis "**branchs**". Les autres couches peuvent alors être remplies dans n'importe quel ordre.
### 4.1.1. Extrémités

Elle contient les conditions aux limites amont et aval et les noeuds du modèle en cas de confluence.
Elle doit être renseignée en priorité afin de définir les bornes des différents tronçons de rivière.

La couche est de type point. L'emplacement de ces points n'a pas besoin d'être exact, seules les infos contenues dans la table sont utiles.

Sur la couche "extremities", basculer en mode édition, cliquer sur « ajouter une entité », puis cliquer sur la carte pour ajouter un point à chaque extrémité et confluence.

![extremties1.png](images/windows/extremties1.png)


Compléter. Exemples : Hydrograph pour injecter des débits amont, Limnigraph pour des hauteurs aval, Taring curve =f(Z) pour les courbes de tarage en condition limite aval.

NB : Les extremités sont visibles sur la carte uniquement si l'on zoome suffisamment.

Toujours en mode édition, renseigner le champ "méthod" dans la table attributaire sous la forme :
```
coefficient*Code_SiteHydro[t-decalage] 
```
où "decalage" est un retard temporel en heure

Cela permet de prendre en compte le fait que les observations utilisées en condition limite ou pour les apports ne sont pas forcément localisées au lieu l'injection dans le modèle et qu'il faut parfois :
- les décaler temporellement (décalage = retard temporel)
- les multiplier par un coefficient pour prendre en compte certains apports ignorés dans la modélisation et faire transiter les bons volumes dans le modèle.

NB : Il est possible de complexifier la formule, par exemple en ajoutant les débits de 2 affluents :
```
a1*Code_SiteHydro1[t-decalage1]+a2*Code_SiteHydro2[t-decalage2]
```

![extremties2.png](images/windows/extremties2.png)
Désactiver le mode édition pour enregistrer les modifications.

### 4.1.2. Branches
Une branche (=bief sous Fudaa) est un tronçon de rivière. Chaque tronçon de rivière peut contenir plusieurs zones. Une zone a des paramètres hydrauliques et numériques homogènes (coefficient de
Strickler, maillage et planimétrage).

Chaque branche et chaque zone doivent être numérotées de manière croissante d'amont en aval.

Pour les confluences, numéroter le bief principal jusqu'à l'exutoire puis continuer par les affluents.

Exemple de numérotation :
- des branches   
![branch1.png](images/windows/branch1.png)
- des zones   
![branch2.png](images/windows/branch2.png)
    - Découper les axes (généralement lit mineur) des cours d'eau de l'étude.
        - Passer la couche des cours d'eau en mode édition, menu **Editer > Séparer** les entités et cliquer (gauche puis droit) pour tracer un limite entre deux zones à conserver/exclure.
        - Désactiver le mode édition pour enregistrer les modifications.
    - Sélectionner l'objet source grâce aux fonctions de sélection de Qgis : axe du cours d'eau
    - Copier : **Ctrl+C** ou **Editer Copier les entités**
    - Sélectionner la couche du projet mascaret et passer en mode édition (icône crayon jaune) : "**branchs**". Désactiver le mode édition pour enregistrer les modifications.

### 4.1.3. Zones de frottements, planimétrage, maillage
Dans une même branche, il est possible de définir différentes zones de frottement. Pour cela :
- Passer la couche "**branchs**" en mode édition
- Menu **Editer > Séparer les entités** et cliquer (gauche puis droit) pour tracer un limite entre deux zones de Ks différents.
- Ouvrir la table d'attributs
    - vérifier/corriger les champs **zoneabsstart** et **zoneabsend** (on doit avoir zoneabsend=zoneabsstart pour chaque transition entre deux "**zonenum**")
    - renseigner les champs **minbedcoef**, **majbedcoef** avec les coefficients de Strickler (Ks) du lit mineur et du lit majeur.
C'est également dans cette couche que l'on règle pour chaque zone :
- le **planimétrage** : "**planim**" découpage vertical, pas (en m) de discrétisation des profils
- le **maillage** : "**mesh**" découpage horizontal, distance (en m) entre deux profils lors du calcul.

Ces paramètres déterminent la façon dont Mascaret va prendre en compte les informations géométriques et la finesse de spatialisation des calculs.

![planim.png](images/windows/planim.png)
![planim2.png](images/windows/planim2.png)




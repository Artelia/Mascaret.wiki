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
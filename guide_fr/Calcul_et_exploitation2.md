## 5.11 "Mass Graphics for Outputs" Menu

Accédez au menu pour activer l'exportation.

![export_mass_graph](images/windows/export_mass_graph.png)

Ensuite, sélectionnez l'output (correspondant à la table associée) dont vous souhaitez extraire les données.

![export_mass_graph0](images/windows/export_mass_graph0.png)

Puis, sélectionnez le run.

![export_mass_graph1](images/windows/export_mass_graph1.png)

Ensuite, choisissez le répertoire où seront stockées les images.


L'option des seuils est accessible uniquement si les champs des seuils sont indiqués  dans la table "outputs".

![export_mass_graph2](images/windows/export_mass_graph2.png)

Il y a 6 champs possibles pour les seuils des cotes d'eau et des 6 champs pour les débits.

Les 6 champs possibles pour les cotes d'eau sont:
- Les deux champs du seuil jaune :
  - [jaune_bas, jaune_haut] ou [hyb, hyh]
  - [yellow_low, yellow_high] ou [hyl, hyh]
- Les deux champs du seuil orange :
  - [orange_bas, orange_haut] ou [hob, hoh]
  - [orange_low, orange_high] ou [hol, hoh]
- Les deux champs du seuil rouge :
  - [rouge_bas, rouge_haut] ou [hrb, hrh]
  - [red_low, red_high] ou [hrl, hrh]
  
Les 6 champs possibles pour les débits sont:

- Les deux champs du seuil jaune :
  - [qjaune_bas, qjaune_haut] ou [qyb, qyh]
  - [qyellow_low, qyellow_high] ou [qyl, qyh]
- Les deux champs du seuil orange :
  - [qorange_bas, qorange_haut] ou [qob, qoh]
  - [qorange_low, qorange_high] ou [qol, qoh]
- Les deux champs du seuil rouge :
  - [qrouge_bas, qrouge_haut] ou [qrb, qrh]
  - [qred_low, qred_high] ou [qrl, qrh]

Notez que les champs champs de seuils vont par deux, c'est à dire qu'il faut la limite haute et basse du seuil.

En fonction des colonnes existantes, vous pouvez choisir la variable à laquelle appliquer les seuils :
- H
- Q
- H et Q

![export_mass_graph3](images/windows/export_mass_graph3.png)

Lors de l'ajout des seuils, il vous sera demandé si vous souhaitez récupérer ceux des colonnes. Si vous répondez non, il vous sera demandé les seuils de chaque colonne en fonction du type de variable choisi, ce qui modifiera ceux dans les colonnes correspondantes.

![export_mass_graph4](images/windows/export_mass_graph4.png)

À la fin, un fichier CSV et un PDF seront générés. Le PDF contient l'ensemble des graphiques des différents scénarios du run, mais ignore les scénarios d'initialisation.

Le CSV contenant les données a pour séparateur ";" et le format est le suivant :
- une ligne d'en-tête
- Nom de la station (ou nom de l'output) ; type de variable (H ou Q) ; date ou temps ; valeur d'observation (si évènement) ; valeur du modèle

  
Par exemple, format:
```
station;type;date;obs;forcast
J820234001;H;2009-01-15 00:00:00;0.3;0.23
J820234001;H;2009-01-15 01:00:00;0.3;0.24
J820234001;H;2009-01-15 02:00:00;0.3;0.24
```
Notez si le calcul n'est pas basé sur un évènement la colonne obs, ne sera pas présente et la colonne "date" deviendra la colonne "time".

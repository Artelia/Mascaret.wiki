# 1. Présentation de la fenêtre principale du plugin 

Pour ouvrir le plugin en vue d'une utilisation, il faut :

- Cliquer sur le bouton ![icon_base.png](images/icones/icon_base.png) dans la barre d'outils
- Dans la fenêtre qui s'ouvre, choisir la base de donnée dans laquelle on veut travailler dans le déroulant situé en bas à gauche de la fenêtre.
- un message « connexion etablished » apparaît alors.

Ne pas fermer cette fenêtre tant qu'on travaille dans cette base de données.

![main_windows_fr.png](images/windows/main_windows_fr.png)

À ce stade, certains des différents onglets sont inactifs, mais ils contiennent les différents outils disponibles pour tout travail de modélisation.

- L'onglet **Database** permet d'interagir avec la base de données. On peut donc rafraîchir la connexion ![refreshConnections.png](images/icones/refreshConnections.png), créer ![dbCreateModel.png](images/icones/dbCreateModel.png), charger ![dbloadModel.png](images/icones/dbloadModel.png) ou encore supprimer un modèle ![dbDeleteModel.png](images/icones/dbDeleteModel.png), exporter ![dbExtractModel.png](images/icones/dbExtractModel.png) ou importer ![dbImportModel.png](images/icones/dbImportModel.png) un modèle.

---

:warning: **Attention :**
<ul>

_Si Postgres n'est pas en local, la fonctionnalité d'export ne sera pas disponible depuis le plugin. Il faudra passer par pgAdmin pour cela._

</ul>

---

- L'onglet **Tools** est relatif aux profils en travers et informations relatives 
- L'onglet **Run** permet quant à lui de définir les paramètres ![parameter.png](images/icones/parameter.png) de l'étude (fluvial, permanent ou transcritique), de créer un fichier .geo ![geo.png](images/icones/geo.png), .xcas ![xcas.png](images/icones/xcas.png), casier ![basin.png](images/icones/basin.png) ou  l'ensemble  des fichier du modèle ![Model.png](images/icones/Model.png)  (~~cf. 4.8 Fichiers~~ ~~Mascaret~~), puis de lancer des runs ![play.png](images/icones/play.png), d'exporter le dernier run ![repSav.png](images/icones/repSav.png) ou de supprimer un run ![croix.png](images/icones/croix.png).

- L'onglet **Post traitement** permet de voir les résultats des runs sur le site d'étude

Sans passer par les menus décrit juste avant, les différentes fonctions sont accessibles grâce à des raccourcis sous forme de pictogrammes dans la barre d'outils.

![bar_tools.png](images/windows/bar_tools.png)

En utilisant ces "outils" on peut modifier les différentes couches d'un modèle contenu dans un projet.
Les données nécessaires au modèle sont stockées dans la base :
- lors d'une modification de paramètre via le plugin
- lorsqu'on sort une couche du mode édition. Fenêtre Qgis « Arrêter l'édition : Voulez-vous enregistrer les modifications pour la couche …? »
    - **Save** pour sauver
    - **Discard** pour ne pas sauver
    - **Cancel** pour annuler la sortie du mode édition

L'enregistrement du projet QGis n'est pas obligatoire, sauf pour garder les couches externes à Mascaret comme le MNT, etc.


# 2. Les éléments d'un modèle
Que l'on crée ou ouvre un modèle déjà existant (voir plus bas), différentes couches s'affichent dans l'interface graphique de QGIS. 
Il s'agit de la couche :
- « **Mas_nomduprojet** » qui précise le mode de fonctionnement du modèle ( mode scénario ou avec des lois),
- les différentes singularités présentent sur le site (seuil, barrage) d'étude,
- les extrémités libres du modèle auxquelles doivent être renseignées les conditions limites du modèle,
- les laisses des crues qui peuvent être associés à un événement,
- les points de sorties qui sont des points de calculs où il est possible de comparer observations et prévisions
- les profils en travers réalisés sur le terrain pour renseigner la géométrie du site ainsi que les lits mineur et majeur du cours d'eau et zones de stockage
- la topographie qui renseigne les points de relevés topo et bathymétrique de géomètre
- les branches qui se différencient par les coefficients de Strickler
- les apports, actifs ou non
- les pertes de charges
- les casiers et leurs laisons

Ce sont donc les couches à remplir (ou modifier) lors de la création d'un nouveau projet ou de l'utilisation d'un projet existant.
# 3. Gestion des projets (modèles)
## 3.1. Ouverture d'un projet existant
On peut ouvrir un projet existant, par exemple le projet  _Masc_modele_oise_ contenant le modèle sur l'oise « _modele_oise_ » :  **Database -> ![dbImportModel.png](images/icones/dbImportModel.png) Import model**

Le message « import is done » s'affiche dans la fenêtre après importation.
Le projet étant importé, on peut dorénavant charger le modèle qu'il contient

## 3.2. Ouverture d'un modèle contenu dans un projet existant
Exemple : **Database -> ![dbloadModel.png](images/icones/dbloadModel.png) Load model -> _modele_oise_**

Un message précise qu'on travaille sur le schéma _modele_oise_.
Celui-ci s'affiche dans l'interface graphique de Qgis.

![qgis_windows.png](images/windows/qgis_windows.png)

## 3.3. Créer un nouveau modèle
Pour créer un nouveau modèle **Database -> ![dbCreateModel.png](images/icones/dbCreateModel.png) Create New model** 

Choisir un nom (sans accent ni caractères spéciaux).

Un groupe de couches se crée avec le nom du modèle et l'ensemble des couches nécessaire à la création du modèle.

Deux tables sont également présentes contenant les lois du modèle ("**laws**") et les événements ("**events**").
La construction du modèle passera par le remplissage de ces différentes couches.
<p align="center" width="100%">
    <img width="33%" src="images/windows/qgis_windows_tables.png" alt = "qgis_windows_tables.png"> 
</p>

## 3.4. Travail sur un modèle depuis différents postes
Pour ouvrir le modèle depuis un autre poste sur lequel le plugin Mascaret est installé, il y a deux solutions.
- partager la même base Postgres (accès à distance) : voir [Installation](Installation_fr) 
- exporter puis importer le modèle : voir paragraphes suivants : [§ 3.5.](#35-Exporter-un-modèle) et [§ 3.6.](#36-Importer-un-modèle) 

## 3.5. Exporter un modèle
Pour exporter le modèle, il y a deux façons :
- cliquer sur le bouton ![dbExtractModel.png](images/icones/dbExtractModel.png). Possible si le serveur postgres est en local sur le PC, mais pas s'il est à distance
- export d'un backup depuis pgAdmin : suivre procédure « **BACKUP dans Pgadmin 4** » cidessous
    - Au préalable, supprimer les résultats de simulations pour réduire la taille du fichier backup.
    Pour cela deux solutions possibles :
        - depuis le plugin Mascaret avec le bouton ![croix.png](images/icones/croix.png) (voir [§ 5.7](Calcul_et_exploitation#57-Suppression-des-résultats-d-un-run))
        - vider les valeurs des tables suivantes depuis pgAdmin : _runs_, _results_, _results_sect_,  _results_var_, _run_graph_ et si la base de donnée a était créé avec une ancienne version du plugin, il faut également le faire avec les tables _resultats_, _resultats_basin_ et _resultats_links_
         Pour chaque table, cliquer doit > Truncate> Truncate, OK
![postgres_export1.png](images/windows/postgres_export1.png)
        - Cliquer **droit** sur le modèle dans la rubrique "**Schemas**" puis cliquer sur "**Backup**"
![postgres_import1.png](images/windows/postgres_import1.png)
    - Onglet "General" :
        - Filename : choisir un nom en "**.sql**" ou "**.backup**" et l'emplacement du fichier en cliquant sur « ... »
        - Format : "**Tar**"
        - Encoding : "**UTF8**"
        - Role name : saisir le user d'authentification métier (s'il existe) au serveur postgres.
        Exemple : "mascaret" (sinon "postgres", qui est le user qui a tous les droits)
    - Onglet "**Dump options**", choisir Yes pour Pre-data, Data, et Post-data
![postgres_import2.png](images/windows/postgres_import2.png)
    - cliquer sur "**Backup**" en bas à droite de la fenêtre

=> On obtient le fichier désiré.

## 3.6. Importer un modèle

Pour importer le modèle, il y a deux façons :
- cliquer sur le bouton ![dbImportModel.png](images/icones/dbImportModel.png)
- import d'un backup depuis pgAdmin : suivre procédure « **RESTORE dans Pgadmin 4** » ci-dessous
A la fin, pensez à mettre à jour les bases de données de modèles fabriqués avec une autre version du plugin : [§ 3.7](#37-Mise-à-jour-la-base-de-données-d-un-modèle)
    - Créer un nouveau modèle : cliquer droit sur la rubrique **Schemas -> Create -> Schema**. Compléter le nom (Name) et cliquer sur Save.
![postgres_import1.png](images/windows/postgres_import1.png)
    - Sélectionner le modèle que vous souhaitez mettre à jour, a priori celui qui vient d'être créé (il sera écrasé par le modèle importé).
    - Cliquer droit sur le modèle dans la rubrique Schéma puis cliquer sur "**Restore**"
    ![postgres_import2.png](images/windows/postgres_import2.png)
    - Onglet 'General' :
        - Format : "**Custom or tar**"
        - Filename : choisir le fichier en "**.sql**" ou "**.backup**" à restaurer
        - Role name : saisir le user d'authentification métier (s'il existe) au serveur postgres. Exemple : "mascaret" (sinon "postgres", qui est le user qui a tous les droits)
    - Onglet "**Restore options**", choisir Pre-data, Data, et Post-data et Clean before restore
        ![postgres_import3.png](images/windows/postgres_import3.png)
    - cliquer sur "Restore" en bas à droite de la fenêtre

## 3.7. Mise à jour la base de données d'un modèle
Lors d'un chargement de modèle fabriqué à partir d'une autre version du plugin que celle installée sur le poste actuellement, une fenêtre demande l'autorisation de mettre à jours le modèle où il faut cliquer sur "yes".
![postgres_import3.png](images/windows/update_table.png) 

Il est possible également de refuser la mise à jours pour faire un exporter votre modèle de la version actuelle avant de recharger le modèle pour accepter la mise à jours automatique.


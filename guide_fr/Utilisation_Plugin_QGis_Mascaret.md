# Présentation de la fenêtre principale du plugin 

Pour ouvrir le plugin en vue d’une utilisation, il faut :

\- Cliquer sur le bouton ![icon_base.png](../images/icones/icon_base.png) dans la barre d’outils

\- Dans la fenêtre qui s’ouvre, choisir la base de donnée dans laquelle on veut travailler dans le déroulant situé en bas à gauche de la fenêtre.

\- un message « connexion etablished » apparaît alors.

Ne pas fermer cette fenêtre tant qu’on travaille dans cette base de données.


À ce stade, certains des différents onglets sont inactifs, mais ils contiennent les différents outils disponibles pour tout travail de modélisation.

\- L’onglet Database permet d’interagir avec la base de données. On peut donc rafraîchir la connexion , créer , charger ou encore supprimer un modèle, exporter ou importer4 un modèle.

\- L’onglet Tools est relatif aux profils en travers et informations relatives

\- L’onglet Run permet quant à lui de définir les paramètres de l’étude (fluvial, permanent ou transcritique), de créer un fichier .geo ou .xcas (~~cf. 4.8 Fichiers~~ ~~Mascaret~~), puis de lancer des runs, d’exporter le dernier run ou de supprimer un run .

\- L’onglet Post traitement permet de voir les résultats des runs sur le site d’étude

Sans passer par les menus décrit juste avant, les différentes fonctions sont accessibles grâce à des raccourcis sous forme de pictogrammes dans la barre d’outils.
En utilisant ces “outils” on peut modifier les différentes couches d’un modèle contenu dans un projet.
Les données nécessaires au modèle sont stockées dans la base :
* lors d’une modification de paramètre via le plugin
* lorsqu’on sort une couche du mode édition. Fenêtre Qgis « Arrêter l’édition : Voulez-vous enregistrer les modifications pour la couche …? »
    * ‘Save’ pour sauver
    * ‘Discard’ pour ne pas sauver
    * ‘Cancel’ pour annuler la sortie du mode édition)

L’enregistrement du projet QGis n’est pas obligatoire, sauf pour garder les couches externes à Mascaret comme le MNT, etc.
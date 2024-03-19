
## Menu d'exportation d'un model pour son execution exterieur

Ce menu permet d'exporter un modèle pour l'exécution dans un format compressé (.zip ou .tar.gz). Le repertoire après décompression pourra ensuite être utilisé pour lancer le modèle sur un autre ordinateur ou VM.
###  Étapes d'exportation:

**1. Choisir le noyau de modélisation:**
- Sélectionnez le noyau de modélisation utilisé pour la création du fichier XCAS.
- Les options disponibles sont :
  - Steady: pour les modèles stationnaires
  - Unsteady: pour les modèles instationnaires
  - Transcritical unsteady: pour les modèles transcritique

![export_model0.png](images/windows/export_model0.png)

**2. Choisir un événement (optionnel):**

- Si vous exportez un modèle avec un événement, sélectionnez l'événement souhaité dans la liste déroulante.
  
**3. Choisir un run d'initialisation ou un fichier de reprise de calcul (optionnel):**

- Si vous exportez un modèle unsteady ou  Transcritical unsteady, vous devez choisir un run d'initialisation déjà existant ou un fichier de reprise de calcul (*.lig).
  - Le run d'initialisation fournit les conditions initiales pour le modèle et généra un fichier ".lig".
  - Le fichier de reprise de calcul sera simplement copier dans le repertoire.
  
**4. Choisir le répertoire d'exportation et le nom du fichier:**

- Indiquez le répertoire où le fichier compressé sera stocké.
- Saisissez le nom du fichier compressé.
- Choisissez le type de compression:
  - **zip** : format de compression standard, compatible avec la plupart des logiciels d'archivage.
  - **tar.gz** : format de compression plus efficace que ZIP, mais moins compatible.

**5. Editer les paramètres (optionnel):**
- Cliquez sur le bouton "_Edit parameters_" pour modifier les différents paramètres de sortie du modèle.
- Les modifications apportées aux paramètres seront prises en compte lors de la création des fichiers du modèle.
  
**6. Exporter le modèle:**
- Cliquez sur le bouton "_Export_" pour lancer l'exportation du modèle.
 

![export_model.png](images/windows/export_model.png)


---

**Remarque :**
<ul>

_Le fichier compressé (.zip ou .tar.gz) contient tous les fichiers nécessaires pour l'exécution du modèle, comprennant les différents fichiers de paramètres, ainsi que les lois et le fichier de condition initiale si necessaire._

</ul>

---
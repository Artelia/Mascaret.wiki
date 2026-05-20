# 7. Fichiers Mascaret

L'exécutable utilisée est sous windows dans le répertoire suivant: 
```
C:\Users\xxx\AppData\Roaming\QGIS\QGIS3\profiles\default\python\plugins\Mascaret\bin
```
Les fichiers nécessaires à l'exécution de Mascaret sont créés dans le répertoire : 
```
C:\Users\xxx\AppData\Roaming\QGIS\QGIS3\profiles\default\python\plugins\Mascaret\mascaret 
```
et l'exécution de Mascaret s'y s'effectue.


- mascaret.geo : fichier descriptif de la géométrie de Mascaret, en particulier des profils en travers.
- mascaret.casier (uniquement si présence de casiers) : fichier descriptif des lois hauteur - volume des casiers
- mascaret.lig : fichier descriptif de la ligne d'eau calculée par Mascaret à un instant donné
- mascaret.xcas : c'est le fichier descriptif du modèle Mascaret. Il contient des informations sur les casiers et leur liaison le cas échéant.
    - mascaret_init.xcas : sert au calcul d'initialisation en permanent qui permet de générer le .lig à partir du quel le calcul non permanent démarre.
- mascaret.lis : fichier listing (= de logs) du modèle qui permet de suivre l'avancement des variables calculées et les messages d'erreur **en cas de plantage**.
    - Un message d'erreur peu explicite mais qui peut parfois en dire long
    - Utilisation du fichier listing (pour identifier d'où vient le plantage)
    Exemples :
        - Wetted perimeter is <10-7
            - Vérifiez le planimétrage
        - Cross-section is dry
            - identifiez où ça se passe (c'est très souvent aux abords d'une singularité)
            - Vérifiez le profil en long du fond (approfondissez si besoin)
        - Out of bounds
            - Message générique disant que vous demandez quelque chose au-delà de la gamme définie (parfois un temps, parfois une variable géométrique)

---

:bulb: **Conseils :**
<ul>

_Il peuvent être exporté avant calcul avec le bouton ![Model.png](images/icones/Model.png)._

_Le repertoire de calcul, après son lancement, peut être entièrement exporté avec le bouton ![repSav.png](images/icones/repSav.png)._

</ul>

---

Pour plus d'information sur Mascaret, vous pouvez aller voir le site  <http://www.opentelemac.org/>

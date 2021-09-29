## 5.8 Calcul des Scores
Les scores peuvent être calculé de deux façons différentes.
La première de manière globale, c'est à dire que nous prennons l'ensemble des observations lié au modèle pour calculer c'est scores.
La seconde est au niveau du profile. Si il y a des observation associé il est alors possible de calculer les scores entre l'observation et le modèle.
Pour permettre le calcul des scores les résultats du modèle sont rééchantionnés avec les temps des observations.
Mais avant de rentrer dans la description du GUI pour les scores. Nous allons les décrires.

### 5.8.1 Formulation des Scores
Dans cette partie nous allons reprendre les description des scores fait dans la documentation de l'utilitaire Scores.
Nous commancerons par les scores d'erreurs simples puis nous décrions les autres erreur  :
* le critère de Nash-Sutcliffe
* l'erreur sur les volumes 
* l'erreurs sur les pointes
* la persistance

Plusieurs notations seront reprises tous le long des descriptions. Elles sont données indifféremment pour l’une ou l’autre des variables hauteur ou débit.:
* $H_{obs}$ (ou $Q_{obs}$) : est la valeur observée
* $H_{mod}$ (ou $Q_{mod}$): est la valeur prévue par un modèle donné
* $n$ : le nombre de valeurs considérées
* $\overline{H_{obs}}$ ou $\overline{Q_{obs}}$: moyenne arithmétique des hauteurs ou débits observés
##### 5.8.1.1 Scores d'erreurs simples
###### **L’erreur moyenne et l'erreur absolue moyenne**
Calcul de la moyenne des écarts entre la prévision et l'observation à chaque pas de temps :
$ \text{Erreur moyenne} = \frac{1}{n}\sum_{i=1}^n \left [ H_{mod}(t)-H_{obs}(t) \right ] $

$ \text{Erreur moyenne absolue} =\frac{1}{n}\sum_{i=1}^n \left | H_{mod}(t)-H_{obs}(t) \right | $

---

:bulb: **Usages :**
<ul>

_La valeur calculée est directement dans l'unité de la grandeur analysée (m ou m³/s le plus souvent). Pour qualifier l'ampleur des erreurs, l'erreur absolue moyenne est préférable (la valeur absolue empêche les erreurs de se compenser). Sans valeur absolue, on pourra en revanche avoir une idée d'un éventuel biais systématique._

</ul>

---


###### **L'erreur relative moyenne et l'erreur relative absolue moyenne**
Le calcul est similaire au précédent, mais en valeur relative, c'est à dire que la différence est divisée par la valeur observée.

$ \text{Erreur moyenne relative} = \frac{1}{n}\sum_{i=1}^n \frac{ H_{mod}(t)-H_{obs}(t)}{H_{obs}} $

$ \text{Erreur moyenne absolue relative} =\frac{1}{n}\sum_{i=1}^n \left | \frac{ H_{mod}(t)-H_{obs}(t)}{H_{obs}} \right | $

---

:bulb: **Usages :**
<ul>

_La valeur de score est sans unité . L'utilisation est globalement la même que les scores d'erreurs non relative. Toutefois, le calcul en relatif permet de faciliter les comparaisons (par exemple entre plusieurs stations, et notamment lorsque l'on s'intéresse au débit...). Il est à noter que cette formule peut aboutir à des valeurs abérrantes lorsque les données d'observation sont proches de 0 (ce qui se produit, principalement pour du calcul en hauteur, lorsque le zéro de l'échelle est au dessus des plus bas niveaux observables – c'est le cas pour certains marégraphes). 
</ul>

---
###### **L’écart-type des erreurs**
Formule classique de l'écart type discrétisé, à savoir la moyenne quadratique des écarts à la moyenne appliqué aux erreurs :


$ \text{Moyenne des erreurs} = \overline{E} = \frac{1}{n}\sum_{i=1}^n \left [ H_{mod}(t)-H_{obs}(t) \right ] $

$\text{Ecart-type} =  \frac{1}{n}\sqrt{\sum_{i=1}^n \left [ H_{mod}(t)-H_{obs}(t) - \overline{E} \right ]^2}$

---

:bulb: **Usages :**
<ul>

_Classiquement, l'écart-type permet de qualifier la dispersion des erreurs par rapport à l'erreur moyenne._

</ul>

---
###### **L’Erreur Quadratique Moyenne (EQM)**

$\text{eqm} =  \sqrt{\frac{1}{n}\sum_{i=1}^n \left [ H_{obs}(t)-H_{mod}(t) \right ]^2}$

---

:bulb: **Usages :**
<ul>

_Par rapport au score d'erreur absolue moyenne, l'erreur quadratique, du fait de son exposant au carré, caractérise davantage les erreurs les plus importantes, que l'on observe classiquement pendant les crues pour les modèles destinés à la prévision des crues. Il reflètera donc a priori mieux le comportement en crue du modèle._

</ul>

---
###### **Le biais (en %)**
Il s'agit de l'erreur relative moyenne, exprimée en %.
$ \text{Biais} = \frac{100}{n}\sum_{i=1}^n \frac{ H_{mod}(t)-H_{obs}(t)}{H_{obs}} $

---

:bulb: **Usages :**
<ul>

_Sans unité, le biais est principalement utilisé pour mettre en avant un biais systématique d'un modèle, à la sur ou à la sous-estimation._

</ul>

---
###### **La précision (en %)**
s'agit de l'erreur relative absolue moyenne, exprimée en %.

$ \text{Précision} =\frac{100}{n}\sum_{i=1}^n \left | \frac{ H_{mod}(t)-H_{obs}(t)}{H_{obs}} \right | $

---

:bulb: **Usages :**
<ul>

_Sans unité, la précision est un autre score permettant d'apprécier l'importance des erreurs commises._

</ul>

---
###### **La distribution des erreurs**
L'établissement d'une distribution d'erreurs part des erreurs simples pour chaque pas de temps :

Erreurs non absolues : Erreur(t) = valeur prévue(t) – valeur observée(t)

ou

Erreurs absolues : |Erreur(t) = valeur prévue(t) – valeur observée(t)|

Au lieu d'en calculer une moyenne globale (comme pour obtenir l'erreur moyenne ou l'erreur absolue moyenne), on les ordonne en quantiles au non dépassement sur les erreurs commises (en valeur absolue ou non).

---

:bulb: **Usages :**
<ul>

_La distribution permet d'avoir une idée de la répartition des erreurs (avec notamment les valeurs extrêmes, la médiane...), et d'obtenir par exemple une fourchette d'erreurs avec un intervalle de confiance à 80% (entre les quantiles 10% et 90%)._

</ul>

---

##### 5.8.1.2 Critère de Nash-Sutcliffe
Il s'agit d'un critère d'efficience adapté à l'hydrologie.

$ Nash = 1 -\frac{\sum_{i=1}^n \left [ H_{mod}(t)-H_{obs}(t) \right ]^2 }{\sum_{i=1}^n \left [ H_{obs}(t)-\overline{H_{obs}(t)} \right ]^2 }$

---

:bulb: **Usages :**
<ul>

_Il s'agit d'un critère d'efficience imaginé spécifiquement pour les modèles de prévision hydrologiques. A la base plutôt destiné à être utilisé pour les débits, il reste applicable en hauteur. Il est sensible aux valeurs extrêmes (et donc aux erreurs commises en crue) et peut varier de $– \infty$ à +1. On peut interpréter les résultats de cette manière :_

* _$Nash = 1$ : correspondance parfaite entre observations et prévisions_
* _$0 < Nash < 1$ : plus le critère est proche de 1, plus la précision du modèle est bonne_
* _$Nash = 0$ : le modèle est aussi bon que la « climatologie » (prendre à chaque pas de temps la moyenne des observations comme prévision aurait en moyenne la même pertinence que le modèle)_
* _$Nash < 0$ : le modèle est moins bon que la « climatologie »_

_Il est à noter que le critère de Nash-Sutcliffe est généralement jugé peu pertinent pour le domaine maritime ou estuarien étant donné les variations fortes et répétitives que l'on y rencontre du fait de l'influence des marées.
Ce critère se prête de plus bien aux calculs par classes, avec rephasage ou en phase de montée._

</ul>

---

##### 5.8.1.3 Erreurs sur les volumes
Il s'agit, en débit uniquement, de comparer les volumes des crues observées et simulées, qui se calculent par l'intégrale des courbes d'observations et de prévisions (c'est à dire l'aire comprise sous ces courbes), soit :

$\int Q_{mod}(t) − \int Q_{obs}(t)$ 

Cela donne après discrétisation :
$[\sum_{i=1}^n Q_{mod}(t) . \Delta t] – [\sum_{i=1}^n Q_{obs}(t) . \Delta t] $



---

:bulb: **Usages :**
<ul>

_Au dela des critères d'erreur sur une série de données ou sur une pointe de crue, calculer les erreurs en volume sur les débits permet d'apporter un éclairage hydrologique supplémentaire sur le comportement d'un modèle._

</ul>

---

##### 5.8.1.4 Erreurs sur les pointes
###### *L’erreur commise sur la pointe*
Sur chaque événement, on détermine le maximum des observations et on le compare avec le maximum des prévisions, à l'intérieur d'une fenêtre temporelle définie (pour être sur de comparer la même crue).

$\Delta H_{max} = H_{mod, max} - H_{obs, max}$

Outre l'écart calculé pour chaque événement, la moyenne et la moyenne absolue de toutes les erreurs sont également disponibles dans la balise « chronique entière ».

---

:bulb: **Usages :**
<ul>

_Le calcul d'une erreur sur le maximum de la crue mettra en évidence les performances du modèle sur ce point particulier, qui fait fréquemment l'objet d'une communication de prévisions chiffrées. La moyenne des erreurs sur la pointe, calculée pour tous les événements, pourra de plus donner un ordre de grandeur de fourchette d'incertitude sur les maxima._

</ul>

---

###### *Le décalage temporel sur la pointe*

Même principe que le score précédent, mais en s'intéressant au décalage temporel.
Le paramètre α (compris entre 0 et 1) est paramétrable dans le fichier de configuration. Lorsque celui-ci vaut 1 (par défaut), on calcule simplement le décalage temporel entre le max observé et le max simulé sur l'événement, recherché à l'intérieur de la fenêtre temporelle.

$\Delta t_{H_{max}} = t_{H_{mod, max}} -t_{ H_{obs, max}}$

Lorsque $\alpha$ est différent de 1, il faut rechercher les instants où l'on franchit α . max sur les observations et les prévisions, juste avant d'atteindre les maximums

$\Delta t_{H_{max}} = t_{H_{mod}=\alpha H_{mod, max}} -t_{ H_{obs}=\alpha H_{obs, max}}$

Outre le décalage calculé pour chaque événement, la moyenne et la moyenne absolue de tous les décalages sont également disponibles dans la balise « chronique entière ».

---

:bulb: **Usages :**
<ul>

_Le calcul d'une erreur sur le maximum de la crue mettra en évidence les performances du modèle sur ce point particulier, qui fait fréquemment l'objet d'une communication de prévisions chiffrées. La moyenne des erreurs sur la pointe, calculée pour tous les événements, pourra de plus donner un ordre de grandeur de fourchette d'incertitude sur les maxima._

</ul>

---

##### 5.8.1.5 Score de persistance
Pour un délai de prévision $\Delta t$ fixé (multiple du pas de temps), la persistance se calcule comme suit, sur l'ensemble des pas de temps :

$ \text{Persistance} = 1 -\frac{\sum_{i=1}^n \left [ Q_{mod}(t+\Delta t)-Q_{obs}(t+\Delta t) \right ]^2 }{\sum_{i=1}^n \left [ Q_{obs}(t)-Q_{obs}(t+\Delta t) \right ]^2 }$

---

:bulb: **Usages :**
<ul>

_Le score de persistance se calcule pour un délai de prévision donné. Il revient à comparer le modèle étudié au « modèle naïf », qui proposerait systématiquement comme prévision à t+Δt la valeur observée à t. Son resultat varie de $– \infty$ à +1 et on peut l'interpréter de cette manière :_

* _$Persistance = 1$ : correspondance parfaite entre observations et prévisions à t+Δt
* _$0 < Persistance < 1$ : plus le critère est proche de 1, plus la performance du modèle est bonne pour le délai de prévision choisi_
* _$Persistance = 0$ : en moyenne, le modèle étudié est aussi performant que le modèle naïf, donc vraisemblablement non viable_
* _$Persistance < 0$ : en moyenne, le modèle étudié est moins performant que le modèle naïf, donc vraisemblablement non viable_

_Appliquer le critère de persistance pour des délais de prévision très (trop) courts n'est pas pertinent, le modèle naïf devenant alors très difficile à battre (et le score de persistance étant généralement médiocre)._

</ul>

---



### Scores global GUI
![scores_gl1.png](images/windows/scores_gl1.png)
![scores_gl2.png](images/windows/scores_gl2.png)
![scores_gl3.png](images/windows/scores_gl3bis_fr.png)
![scores_gl1.png](images/windows/scores_gl4.png)
![scores_gl1.png](images/windows/scores_gl5.png)

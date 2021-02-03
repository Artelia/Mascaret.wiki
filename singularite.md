## 4.3. Singularités
Pour rappel, dans Mascaret, on appelle singularité toute section de la rivière où les équations de Saint-Venant ne sont pas appliquées. Pour permettre la réalisation des calculs de ligne d'eau, il est alors nécessaire d'utiliser, à la place des équations de Saint-Venant, de nouvelles équations (relations de transfert) définissant la « loi » de la singularité traitée.
- L'équation de continuité est toujours réduite à Qam = Qav traduisant ainsi l'égalité du débit de chaque côté de la singularité et l'absence de stockage dans la singularité elle-même.
- L'équation dynamique est spécifique à chaque singularité. Elle s'exprime de manière générale sous la forme <!-- $F(Q, Z_{am}, Z_{av}) = 0. $ --> <img style="transform: translateY(0.1em); background: white;" src="svg\LsZzmUoNqy.svg"> F constitue alors la « loi de débitance » de la singularité qui est utilisée dans Mascaret sous forme discrétisée.

### 4.3.1 Description des lois
Ce chapitre présente les différents types de lois implémentées dans le plugin. Comme expliqué idessus, la « loi de débitance » de la singularité, qui est utilisée dans Mascaret sous forme  discrétisée, est de manière générale sous la forme<!-- $F(Q, Z_{am}, Z_{av}) = 0. $ --> <img style="transform: translateY(0.1em); background: white;" src="svg\LsZzmUoNqy.svg"> 

Par ailleurs, Mascaret impose que pour chaque cote amont, il y a un couple débit, cote aval unique. Et pour chaque débit différent, une même liste de cote aval doit être indiquée.

Pour les calculs des « lois de débitance », on a fixé soit la cote aval et le débit pour calculer la cote amont, soit la cote aval et la cote amont pour calcul le débit. En fonction des valeurs récupérées, une interpolation linéaire est faite pour obtenir la « loi de débitance » satisfaisant les contraintes liées à Mascaret.

Lors de tests menés par Artelia en 2019, il a été remarqué qu'au moment du passage en charge (changements de loi régissant l'écoulement) des divergences de débit se produisaient dans la plupart des lois d'ouvrage. Pour pallier à ce problème, ils ont artificiellement ajouté des points dans la « loi de débitance ».

Par la suite, on décrit les différentes lois d'ouvrage implémentés dans le plugin ainsi que la correction apportée pour stabiliser le passage en charge.

#### **Loi de seuil**

La loi de seuil n'est pas une méthode proposée dans le plugin Mascaret, mais elle est utilisée dans l'ensemble des lois d'ouvrage dès que l'ouvrage est en surverse sur le tablier.

**Formulation de la loi de seuil (CARLIER, 1972)**

Dans le cas d'un ouvrage tel que ceux que l'on considère, on fait l'hypothèse que la loi à appliquer est une loi de seuil de type épais. Avec cette hypothèse, on considère deux cas. Celui où le seuil est dénoyé, c'est-à-dire que l'écoulement aval n'influe pas sur l'écoulement au niveau du seuil. Et le cas où le seuil est noyé où l'écoulement au niveau du seuil est, cette fois-ci, influencé par l'aval.


Le seuil reste dénoyé tant que <!-- $H_{av} < \frac{2}{3} H_{am}$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\fpLbvrevGJ.svg"> , avec <!-- $H_{am}$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\Ham.svg"> la charge en amont et <!-- $H_{av}$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\Hav.svg"> la charge en aval de l’ouvrage. Le débit pour le cas d’un seuil dénoyé (<!-- $q_{dn}$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\rbrNRdftcu.svg">
) est donc égal à :
<!-- $$
q_{dn} = C_f * L * \sqrt{2g} * H^{1,5}_{am}
$$ --> 
<div align="center"><img style="background: white;" src="svg\zvA0hQF7bR.svg"></div>
Avec :

<!-- $C_f$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\Cf.svg"> (équivalent à DSeuil) : le coefficient de débit du seuil variant de 0.32 et 0.5 selon que le seuil est plus ou moins profilé,

$g$ : l’accélération de la gravité égale à 9.81 <!-- $m.s^{-2}$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\u_acc.svg">

𝐿 : la largeur du seuil. 

On pose 𝑟 le rapport de la charge avale sur la charge amont : <!-- $r=\frac{H_{av}}{H_{am}}$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\3KhJs2aeku.svg">

La formulation du débit traversant le seuil est écrite en fonction d’un coefficient K permettant de permettant de balayé l’ensemble des états du seuil. La valeur du coefficient K permettant de dépend du rapport de la charge entre l’amont et l’aval, selon l’équation suivante :
<!-- $$
\left \{
   \begin{array}{r l  l l l l}
     Si & r \leq 0.8 & alors& K &=& 1 \\
     Si & 0.8< r \leq 1 & alors& K &=& 25 r^2+ 40r-15
   \end{array}
   \right .
$$ --> 

<div align="center"><img style="background: white;" src="svg\AQ3vWyQAHh.svg"></div> 

(Le débit passant à travers le seuil (<!-- $q_s$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\qs.svg">) est finalement :
<!-- $$
q_s = q_{dn} * K
$$ --> 

<div align="center"><img style="background: white;" src="svg\MKKxxRGwRv.svg"></div>

### **Loi d’ouvrage de type orifice**
La loi d’ouvrage de type orifice utilise deux lois de débitance différentes, la loi d’orifice et la loi de seuil. Cette dernière est décrite précédemment. La loi d’ouvrage de type orifice peut être décomposé en 3 parties :
1. La première, tant que la charge amont est inférieure à la ( cote haute de l’ouverture ($H_{hole}$). Le débit calculé est celui de la loi de seuil
2. La seconde, lorsque l’ouvrage est en charge et ne surverse pas. La loi d’orifice est appliquée.
3. La dernière, lorsque l’ouvrage surverse. Le débit est obtenu en faisant la somme de celui passant par l’orifice calculé avec loi d’orifice et le débit de surverse calculé avec la loi de
seuil.

Formulation de la loi d’orifice (CARLIER, 1972)

Le débit traversant l’orifice (<!-- $q_o$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\qo.svg">) est régit par les équations suivantes :
<!-- $$
\begin{array}{r l l}
    a & = & max(H_{av}, 0.5 H_{Hole}) \\
    q_o & = & c_{fo} * \sqrt{2g} * 0.65 * S_w * \sqrt{H_{am} - a}
\end{array}
$$ --> 

<div align="center"><img style="background: white;" src="svg\TQ50hgAFdJ.svg"></div> 
Où <!-- $c_{fo}$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\cfo.svg"> (ou DOrifice) est le coefficient de débit de l’orifice, par défaut égale à 1. <!-- $S_w$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\Sw.svg"> est la surface mouillée.

### **Loi d’ouvrage de type Borda**

La loi d’ouvrage de type Borda utilise également deux lois de débitance différentes, la loi de seuil et la perte de charge « à la Borda ». La loi de seuil est déjà décrite précédemment.

La loi d’ouvrage de type Borda peut-être décomposée en 3 parties :
- La première partie est utilisée lorsque la surface mouillée, au niveau de l’ouvrage, est très petite voire nulle. Lors de cette phase, le débit ou la cote amont ne peut être calculé avec la méthode de Borda car on trouve un rapport de la section mouillée à l’aval (<!-- $S_{av}$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\Sav.svg">) sur la section mouillée au niveau de l’ouvrage 𝑆𝑤 trop faible. Cela donne des valeurs aberrantes de débit trop faible. Cela donne des valeurs aberrantes de débit ou de hauteur d’eau. La méthode de Borda est correcte à partir d’un écoulement est dénoyé. 
C’est pour cette raison qu’il a été décidé de limiter avec le Froude (**Fr**) pris localement au niveau de l’ouvrage. Lorsque **Fr**>1 ou <!-- $S_w$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\Sw.svg"> non-existant, la cote amont est calculé avec la loi de seuil par dichotomie permettant de palier au problème de seuil multiple et de cote de radier différente. Et lorsque **Fr**<1, on passe à la seconde phase. Le Froude localement au niveau de l’ouvrage peut s’écrire avec la formule suivante :
<!-- $$
Fr = \frac{q}{S_w \sqrt{g L_c}}
$$ --> 

<div align="center"><img style="background: white;" src="svg\qkQF5i2F81.svg"></div>
Où <!-- $L_c$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\Lc.svg"> est la largeur caractéristique.

- La seconde partie concerne le moment ou la perte de charge « à la Borda » est applicable (**Fr**<1 et <!-- $S_w$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\Sw.svg"> existant) et jusqu’à la surverse en dessus du tablier. La formulation de Borda est donc utilisé.
- Enfin, la troisième et dernière partie survient lorsque la surverse commence au-dessus de l’ouvrage. En plus de calculer le débit à partir de la formulation de Borda, il est ajouté le débit surversant l’ouvrage calculé avec la loi de seuil.

**Formulation de la formulation de Borda (CARLIER, 1972)**

La perte de charge au passage de l’ouvrage s’exprime sous la forme :
<!-- $$
dH=H_{am}-H_{av}=K \frac{V_{av}^2}{2g}
$$ --> 

<div align="center"><img style="background: white;" src="svg\iy8JZjL66I.svg"></div>
On fait l’hypothèse que les transitions entre l’amont et l’ouvrage et entre l’ouvrage et l’aval sont « rapides » et que la perte de charge est principalement liées à l’élargissement de l’écoulement à l’aval de l’ouvrage. Dans ce cas, on peut écrire :
<!-- $$
K= (\frac{S_{av}}{S_w} -1)^2
$$ --> 
<div align="center"><img style="background: white;" src="svg\Tib7AIFgwT.svg"></div>

En interprétant les expériences de Borda, Barré de Saint-Venant propose de tenir compte de des différences entre la théorie et la réalité en ajoutant un terme correctif à la perte de charge précédent :
<!-- $$
\frac{1}{9}  \frac{V_{av}^2}{2g}
$$ --> 
<div align="center"><img style="background: white;" src="svg\H0d0NQaZK3.svg"></div>
Le coefficient K final devient donc :
<!-- $$
K=( \frac{S_{av}}{S_w} -1)^2+ \frac{1}{9}
$$ --> 

<div align="center"><img style="background: white;" src="svg\sgELH96nAY.svg"></div>


Le débit venant de la formulation de borda (<!-- $q_{borda}$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\q_borda.svg">) peut donc s’écrire de la forme suivant:
<!-- $$
q_{borda} = c_{fbord} S_{av} \sqrt{dH*\frac{2g}{K}}
$$ --> 

<div align="center"><img style="background: white;" src="svg\6zTze7EaaE.svg"></div>
Où  <!-- $c_{fbord}$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\sgE8xlVW42.svg"> (ou DBorda) est le coefficient de débit de borda par défaut égale à 1 qui a été ajouté à la formulation de base pour permettre la calibration du modèle.

###	**Loi d'ouvrage de type Bradley**
La loi d’ouvrage de type Bradley est une loi utilisé seulement pour les ouvrages de type pont cadre. Elle est composée de la loi de seuil, la loi d’orifice et la méthode de Bradley. La loi de seuil et la loi d’orifice sont décrites plus haut.

La loi d’ouvrage de type Bradley peut être décomposé également en 3 phases :
- La première phase est jusqu’au passage en charge de l’ouvrage. Dans cette phase, la méthode de Bradley est utilisée pour calculer la cote amont.
- La seconde phase est lorsque l’ouvrage est en charge mais ne surverse pas. La loi d’orifice est alors utilisée pour calculer le débit passant dans l’ouvrage.
- Enfin la troisième phase est lorsqu’il y a surverse en dessus de l’ouvrage. Cette fois-ci, le débit est la somme du débit obtenue avec loi d’orifice (écoulement à travers les travées) et la loi de seuil pour le débit surversant.

**Méthode de Bradley (BRADLEY, 1960)**

Cette méthode repose principalement sur des abaques permettant de déterminer les coefficients de perte charge Dkb, Dke, Dks et Dkp qui sont respectivement le coefficient dû aux culées, le
coefficient dû à l’effet d’excentricité, le coefficient dû au biais que forme le pont avec la perpendiculaire aux lignes d'écoulement et le coefficient dû de l’effet d’obstruction des piles.

Ces coefficients sont trouvés en fonction des paramètres calculés M, J, e, <!-- $\phi$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\phi.svg"> qui sont respectivement le paramètre d’obstruction de base, le paramètre d'obstruction des piles, l’excentricité et l’angle que forme le pont avec la perpendiculaire aux lignes d'écoulement.

Ces différents paramètres ont chacun des critères. S’ils ne sont pas respectés alors les résultats sont à considérer avec précaution (on sort du domaine d’application de la méthode). Ces critères sont présentés en annexe, voir [les abaques](Abaques_bradley)

Il y a deux formulations possibles Bradley 72 et Bradley 78 qui ont été implémentées. La différence entre ces deux méthodologies est l’abaque pour le coefficient de base, DKb.

On détaille ci-dessous le calcul des différents coefficients permettant d’obtenir la perte de charge due à l’ouvrage.

Le paramètre d’obstruction est 𝑀 est calculé de la façon suivante : calculé de la façon suivante :
<!-- $$
M=\frac{q_{tot}}{q_1+q_2+q_3 }
$$ --> 

<div align="center"><img style="background: white;" src="svg\RBxTgW78Er.svg"></div>
Avec:
<!-- $q_1$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\L460y854TG.svg"> :le débit de la superficie du débouché de l'ouvrage,
<!-- $q_2$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\a4LPFuMxDw.svg"> : le débit de la section occultée en rive gauche,
<!-- $q_3$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\cahwa9mqzj.svg"> : le débit de la section occultée en rive droite
<!-- $q_{tot}=q_1+q_2+q_3$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\OEUhmF4ZuA.svg"> : le débit local.

DKb est calculé à travers les abaques (voir Annexe [abaques Dkb 72](Abaques_bradley#Coefficient-DKb-Bradley-72) pour Bradley 72 ou [abaques Dkb 78](Abaques_bradley#Coefficient-DKb-Bradley-78) pour Bradley78). 
Il dépend du paramètre d'obstruction M et du type de culée :

![type_cule.png](images/others/type_cule.png)

L’effet d’obstruction des piles doit être pris en compte à travers le coefficient 𝐷𝐾p. Pour cela, on a besoin du coefficient dK correspondant à M=1. Ce coefficient est donné par l’[abaque](Abaques_bradley#Coefficient-DK) en fonction du type de de piles (décrite ci-dessous) et de J, paramètre d'obstruction des piles donné par l’équation suivante :
<!-- $$
J = \frac{N_p}{W_p \cdot b}
$$ --> 

<div align="center"><img style="background: white;" src="svg\kU7I59Mc5k.svg"></div>
où <!-- $N_p$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\fu1nAl4DWq.svg"> est le nombre de piles, <!-- $W_p$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\y77z5erWvx.svg"> la largeur des piles et b est la largeur équivalente.

La correction 𝑠 est donnée par l’[abaque](Abaques_bradley#Coefficient-de-correction-s)  en fonction du paramètre d’obstruction 𝑀 est calculé de la façon suivante :

![table_type_pile.png](images/others/table_type_pile.png)

Le produit de dK et s donne le coefficient dû à l’effet d’obstruction des piles (DKp) qui peut s’écrire de la façon suivante :
<!-- $$
Dkp =s \cdot dK
$$ --> 

<div align="center"><img style="background: white;" src="svg\pj9qaybVQ8.svg"></div>

Le terme correcteur dû à l'excentricité (DKe) est défini sur l'[abaque](Abaques_bradley#Coefficient-correcteur-dû-à-l-excentricité-DKe) en fonction de M et de l’excentricité (e).

L’excentricité peut être calculée de la façon suivant :
<!-- $$
e = \left \{
\begin{array}{r l l}
 1 - \frac{q_2}{q_1} & si & q_2 < q_1\\
 1 - \frac{q_1}{q_2} & si & q_1 \le q_2
\end{array}
\right .
$$ --> 
<div align="center"><img style="background: white;" src="svg\FW43vpPWFn.svg"></div>

Le terme correcteur rendant compte du biais que forme le pont avec la perpendiculaire aux lignes d'écoulement est DKs. Ce terme est défini à partir des abaques [DKs de Type A](Abaques_bradley##Coefficient-DKs-de-Type-A) et [DKs de Type B](Abaques_bradley#Coefficient-DKs-de-Type-B) ci-dessous en fonction du paramètre d'obstruction M, du type de culé et du biais associé (<!-- $\phi$ --> <img style="transform: translateY(0.1em); background: white;" src="svg\phi.svg">).

![cule3.png](images/others/cule3.png)

Enfin la perte de charge obtenue avec la méthode de Bradley peut s’écrire comme suit :

$$
dH=\left \( \apha_2\cdot DK*+ \alpha_1\cdot ((\frac{S_w}{S_{av}})^2-(\frac{S_w}{S_{am}})^2) \right \) \cdot \frac{V_{\alpha}^2}{2g}
$$

Où $V_{\alpha}$ la vitesse au niveau de l’ouvrage, les coefficients $\alpha_2$ et $\alpha_1$ sont égaux à 1 car nous considérons la vitesse moyenne répartie uniformément dans notre modélisation.




 PDF To Markdown Converter
Debug View
Result View
Microsoft Word - modes de fusion.doc
**Description des modes de fusion**

```
Le mode de fusion défini dans la barre d'options détermine l'incidence d'un outil de peinture ou de
retouche sur les pixels de l'image. Lorsque vous examinez l'effet d'un mode de fusion, pensez en
termes de couleurs :
* La couleur de base est la couleur d'origine de l'image.
* La couleur de fusion est la couleur appliquée à l'aide d’un l'outil.
* La couleur finale est la couleur résultant de la fusion.
```
**Normal**
Modifie ou peint chaque pixel pour lui donner la couleur finale. Il s'agit du mode par défaut (le
mode Normal est appelé Seuil lorsque vous travaillez sur une image en mode Bitmap ou Couleurs
indexées).

**Fondu**
Modifie ou peint chaque pixel pour lui donner la couleur finale. Cependant, la couleur finale est
obtenue par un remplacement aléatoire des pixels avec la couleur de base ou la couleur de fusion,
selon l'opacité d'un pixel à cet endroit.

**Arrière**
Modifie ou peint seulement la partie transparente d'un calque. Ce mode fonctionne uniquement sur
les calques dont les zones transparentes sont déverrouillées et équivaut à peindre au dos des zones
transparentes d'une feuille d'acétate.

**Transparent**
Modifie ou peint tous les pixels et les rend transparents. Ce mode est disponible pour les
outils Trait (lorsque l'option Pixels de remplissage est sélectionnée), Pot de peinture , Pinceau ,
Crayon et pour les commandes Remplir et Contour. Vous devez travailler sur un calque dont la
transparence n'est pas verrouillée pour pouvoir utiliser ce mode.

**Obscurcir**
Analyse les informations chromatiques de chaque couche et sélectionne la couleur de base ou de
fusion (la plus foncée) comme couleur finale. Les pixels plus clairs que la couleur de fusion sont
remplacés et les pixels plus foncés demeurent intacts.

**Produit**
Analyse les informations chromatiques de chaque couche et multiplie la couleur de base par la
couleur de fusion. La couleur obtenue est toujours plus foncée. Le produit d'une couleur quelconque
par le noir rend du noir. Le produit d'une couleur quelconque par le blanc n'a aucune incidence sur
la couleur. Lorsque vous peignez avec une couleur autre que le noir ou le blanc, les traits successifs
appliqués à l'aide d'un outil de peinture produisent des couleurs progressivement plus foncées. Cet
effet équivaut à dessiner sur une image à l'aide de plusieurs marqueurs magiques.

**Densité couleur +**
Analyse les informations chromatiques de chaque couche et obscurcit la couleur de base pour
refléter la couleur de fusion par augmentation du contraste. La fusion avec du blanc ne produit
aucun effet.

**Densité linéaire +**


Analyse les informations chromatiques de chaque couche et obscurcit la couleur de base pour
refléter la couleur de fusion par réduction de la luminosité. La fusion avec du blanc ne produit
aucun effet.

**Eclaircir**
Analyse les informations chromatiques de chaque couche et sélectionne la couleur de base ou de
fusion (la plus claire) comme couleur finale. Les pixels plus foncés que la couleur de fusion sont
remplacés et les pixels plus clairs demeurent intacts.

**Superposition**
Analyse les informations chromatiques de chaque couche et multiplie l'inverse des couleurs de
fusion et de base. La couleur obtenue est toujours plus claire. Une superposition avec le noir n'a
aucune incidence sur la couleur et une superposition avec le blanc produit du blanc. Cet effet
équivaut à projeter plusieurs diapositives photographiques les unes sur les autres.

**Densité couleur -**
Analyse les informations chromatiques de chaque couche et éclaircit la couleur de base pour refléter
la couleur de fusion par réduction du contraste. La fusion avec du noir ne produit aucun effet.

**Densité linéaire -**
Analyse les informations chromatiques de chaque couche et éclaircit la couleur de base pour refléter
la couleur de fusion par augmentation de la luminosité. La fusion avec du noir ne produit aucun
effet.

**Incrustation**
Multiplie ou superpose les couleurs, selon la couleur de départ. Les motifs ou les couleurs
recouvrent les pixels existants, tout en préservant les tons clairs et les tons foncés de la couleur de
base. La couleur de départ n'est pas remplacée, mais mélangée à la couleur de fusion pour
reproduire les tons clairs ou foncés de la couleur d'origine.

**Lumière tamisée**
Assombrit ou éclaircit les couleurs, selon la couleur de fusion. Cet effet équivaut à projeter une
lumière de projecteur diffuse sur l'image.

Si la couleur de fusion (couleur de la lumière) contient moins de 50 % de gris, l'image est éclaircie
comme si elle était moins dense. Si la couleur de fusion contient plus de 50 % de gris, l'image est
obscurcie, comme si elle était plus dense. Lorsque vous peignez avec un noir ou un blanc pur, vous
obtenez une zone nettement plus foncée ou plus claire, mais vous n'obtenez ni un noir ni un blanc
pur.

**Lumière crue**
Multiplie ou superpose les couleurs, selon la couleur de fusion. Cet effet équivaut à projeter une
lumière de projecteur crue sur une image.

Si la couleur de fusion (couleur de la lumière) contient moins de 50 % de gris, l'image est éclaircie
comme si elle était superposée. Cet effet est utile pour ajouter des tons clairs à une image. Si la
couleur de fusion contient plus de 50 % de gris, l'image est obscurcie, comme si elle était
multipliée. Cet effet permet d'ajouter des tons foncés à une image. Lorsque vous peignez avec un
noir ou un blanc pur, vous obtenez un noir ou un blanc pur.


**Lumière vive**
Augmente ou diminue la densité des couleurs par augmentation ou réduction du contraste, selon la
couleur de fusion. Si la couleur de fusion (source lumineuse) contient moins de 50 % de gris,
l'image est éclaircie par diminution du contraste. Si la couleur de fusion contient plus de 50 % de
gris, l'image est obscurcie par augmentation du contraste.

**Lumière linéaire**
Augmente ou diminue la densité des couleurs par augmentation ou réduction de la luminosité, selon
la couleur de fusion. Si la couleur de fusion (source lumineuse) contient moins de 50 % de gris,
l'image est éclaircie par augmentation de la luminosité. Si la couleur de fusion contient plus de
50 % de gris, l'image est obscurcie par diminution de la luminosité.

**Lumière ponctuelle**
Remplace les couleurs, selon la couleur de fusion. Si la couleur de fusion (source lumineuse)
contient moins de 50 % de gris, les pixels plus sombres que la couleur de fusion sont remplacés,
tandis que les pixels plus clairs restent intacts. Si la couleur de fusion contient plus de 50 % de gris,
les pixels plus clairs que la couleur de fusion sont remplacés, tandis que les pixels plus sombres
restent intacts. Cet effet permet d'ajouter des effets spéciaux à une image.

**Différence**
Soustrait la couleur de base de la couleur de fusion, ou inversement, en fonction de la couleur la
plus lumineuse. La fusion avec du blanc inverse les valeurs de couleur de base ; la fusion avec du
noir ne produit aucun effet.

**Exclusion**
Produit un effet semblable au mode Différence avec un moindre contraste. La fusion avec du blanc
inverse les valeurs de la couleur de base. La fusion avec du noir ne produit aucun effet.

**Teinte**
Crée une couleur finale ayant la luminance et la saturation de la couleur de base et la teinte de la
couleur de fusion.

**Saturation**
Crée une couleur finale ayant la luminance et la teinte de la couleur de base et la saturation de la
couleur de fusion. Ce mode ne produit aucun effet sur une zone non saturée (avec une valeur de gris
égale à 0).

**Couleur**
Crée une couleur finale ayant la luminance de la couleur de base et la teinte et la saturation de la
couleur de fusion. Ce mode préserve les niveaux de gris de l'image et est pratique pour colorer des
images monochromes ou pour teinter des images en couleur.

**Luminosité**
Crée une couleur finale ayant la teinte et la saturation de la couleur de base et la luminance de la
couleur de fusion. Ce mode produit l'effet inverse du mode Couleur.



This is a offline tool, your data stays locally and is not send to any server!
Feedback & Bug Reports
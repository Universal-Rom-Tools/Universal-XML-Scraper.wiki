## Contenu d'un template et fonctionnement général :  

Un template doit contenir au moins 1 fichier :  
1. _config.ini_  
2. _exemple.png_ (optionnel mais c'est quand même mieux)  

Le tout doit être compressé en **zip** et être déposé dans le répertoire _\Mix\_ du répertoire d'Universal XML Scrapper

Si vous n'avez pas de répertoire _\Mix\_, c'est que le logiciel n'a pas réussi à écrire dans le répertoire du logiciel. Il se trouve donc dans votre répertoire utilisateur (exemple sous windows 7/8/10):  
_C:\Users\NOMUTILISATEUR\AppData\Roaming\Universal_XML_Scraper_

## Contenu du fichier config.ini : 

* Une balise **[MIX_IMG]**
* Une variable **$MIX_IMG_NAME** qui doit contenir le nom de votre fichier zip (sans le .zip à la fin)
* Une variable **$MIX_IMG_EXEMPLE**	qui doit contenir le nom de votre image d'exemple
* Une variable **$MIX_IMG_CIBLE_X**	qui doit contenir la largeur de l'image finale
* Une variable **$MIX_IMG_CIBLE_Y**	qui doit contenir la hauteur de l'image finale
* Une variable **$MIX_IMG_NBIMG** qui doit contenir le nombre d'image a integrer à l'image final
* et enfin des éléments **$MIX_IMGx_SOURCE_y** Avec le type d'image à mettre (nous y reviendrons)

## Contenu du fichier d'exemple :

Celui-ci doit se trouver dans votre zip et le nom doit être indiqué dans la variable **$MIX_IMG_EXEMPLE** du fichier _config.ini_
ça peut être à peut prêt n'importe quel type d'image (évitez le vectoriel, les images animées ou les formats exotiques mais tous les trucs courant passent : bmp, jpg, png, gif,...)
L'image doit cependant être dans une résolution de **800x200** avec dans la partie gauche une représentation de ce que donne le mix quand aucun média n'est trouvé (ça peut être rien ^^) et dans la partie droite un exemple avec tous les médias.

## Fonctionnement des éléments d'image :  

Ces éléments sont désigné **$MIX_IMGx_SOURCE_y** avec :  
* **x** n° d'image
* **y** n° de source

On peut donc avoir plusieurs source pour une image, pratique pour les images qui peuvent être en plusieurs langues par exemple et du coup pouvoir les choisir par priorité. (regardez l'exemple de création d'un template, vous comprendrez mieux ;) )

Ils contiennent plusieurs attributs, voici un exemple d'éléments que je vais detailler :  
`$MIX_IMG4_SOURCE_2	= 'marqueeTEMP|path:image|medias/media_wheels/media_wheel_fr|path:image|258|65|63|36|246|32|68|90'`  

Il s'agit du 4eme élément (4eme image) et de la description de sa seconde source. (c'est donc qu'il y en a eu une première avant)
 
* **marqueeTEMP**  
Il s'agit de son nom temporaire c'est ainsi que sera nommé l'image téléchargé pour être mixée. Il faut qu'il soit différent entre tous les éléments et identique entre les différentes source d'un même éléments.  
* **path:image**  
cette attribut peut avoir 2 valeurs (pour le moment ;) ) qui sont _path:image_ ou  _fixe_.  
Dans le premier cas il s'agit d'une image provenant du scrape, dans le deuxieme cas, il s'agit d'une image local que vous devrez nommer dans l'attributs suivant.   
* **medias/media_wheels/media_wheel_fr**  
Cette attributs peut contenir 2 types valeurs :  
Le type de media à récupérer (je vous renvois [ici](https://github.com/Universal-Rom-Tools/Universal-XML-Scraper/wiki/Changer-le-type-d'image-t%C3%A9l%C3%A9charg%C3%A9e#voici-la-liste-des-images-que-vous-pouvez-mettre-) pour les connaitre)
ou
Le nom du fichier local si vous avez indiqué "_fixe_" dans l'attribut précédent  
* **path:image**
Pour le moment laissez toujours cette valeur.
* Les élément suivant vont par groupe de 2:  

**258|65** indique la taille de l'image (258 pixel de long sur 65 pixel de haut)  
Il s'agit de valeur MAX. C'est a dire que votre image sera redimensionnée pour qu'aucune de ses dimension ne dépasse ces valeur tout en conservant son ratio. Si vous ne mettez rien, l'image sera dans sa taille d'origine.    

**63|36** il s'agit de la position du coin en haut à gauche de l'image par rapport à l'image final. Le coin en haut à gauche de l'image sera donc à 63 pixel du bord gauche et 36 pixel du haut de l'image finale.  
Il est possible d'indiquer des paramètre automatique pour ces attributs qui sont CENTER, LEFT, RIGHT, UP, et DOWN.  
_CENTER_ centre l'image en horizontal ou en vertical (_CENTER|CENTER_ centrera dans les 2 sens)  
_LEFT_ pour mettre l'image sur le bord gauche  
_RIGHT_ pour le bord droit  
_UP_ pour le bord supérieur  
_DOWN_ pour le bord inférieure  

* 4 derniers attributs sont optionnels, vous pouvez ne pas les mettre pour garder votre image avec son ratio et sa forme d'origine. Ils permettent de déformer l'image :  

**246|32** Indique la position du coin en haut à droite de l'image  
**68|90** Indique la position du coin en bas à gauche de l'image  
Le 4eme coin n'est pas indiqué, il est calculé automatiquement à partir de la dimension de l'image.  

Pour que ce soit plus simple à comprendre, regardez l'exemple ci dessous.

# Création d'un Template de A à Z

## commençons par le début : Ce que l'on veut avoir.
Je pars sur ce template (existant) qu'est **Arcade (moon)** parce qu'il contient à peut prêt tout ce que l'on peut faire :  
![](https://raw.githubusercontent.com/Universal-Rom-Tools/Universal-XML-Scraper/master/Images/sf2ce-image.png)

Il faut donc : un marquee, un screenshot, une image de borne. On ne le voit pas sur cette image, mais il faut aussi un marquee fixe (quand il n'en trouve pas) et une image fixe à la place du screenshot (idem, pour quand il n'en trouve pas au scrape)

Voici le marquee fixe qu'on appellera _marquee.png_ :  
![](https://raw.githubusercontent.com/Universal-Rom-Tools/Universal-XML-Scraper/master/Images/marquee_RB.png)

Et l'image de neige quand il n'y a pas de screenshot qu'on appelera _neige.png_:  
![](https://raw.githubusercontent.com/Universal-Rom-Tools/Universal-XML-Scraper/master/Images/neige.png)

Voici l'image de la borne toute seul qui s'appelera _moon.png_ :  
![](https://raw.githubusercontent.com/Universal-Rom-Tools/Universal-XML-Scraper/master/Images/moon.png)  
Vous remarquerez que sur cette dernière, le fond est transparent et que les endroits du marquee et du screenshot sont aussi transparent.

## Il faut maintenant gérer l'ordre des couches :  
1. Le marquee fixe (marquee.png)  
2. le marquee scrapé  
3. S'il ne trouve pas de marquee, on peut essayer de le remplacer par une wheel (qui du coup s'affichera sur le marquee.png)  
4. le fond de neige (neige.png)  
5. le screenshot scrapé  
6. par dessus tout ça la borne.  

## On commence donc le fichier ini : 

La taille de l'image de la borne me convient. Donc l'image finale aura la même taille.  

`[MIX_IMG]`  
La balise de début  
`$MIX_IMG_NAME		= Arcade (moon)`  
Le nom que je donnerais à mon fichier zip  
`$MIX_IMG_EXEMPLE	= exemple.png`  
le nom du fichier d'exemple qui sera dans le zip  
`$MIX_IMG_CIBLE_X	= 340`  
La taille en largeur de mon fichier final (qui correspond à la taille en largeur de mon fichier moon.png, mais ce n'est pas obligatoire, le logiciel redimensionnera si besoin le résultat final)  
`$MIX_IMG_CIBLE_Y	= 400`  
Idem en hauteur  
`$MIX_IMG_NBIMG		= 5`  
Et enfin le nombre d'image  
Vous allez me dire pourquoi 5 ? alors qu'on vient d'en liste 6....  
Tout simplement que le marquee et la wheel sont une seul et même image. la wheel ne sera présente QUE si le scrape ne trouve pas de marquee... Il ne faudrait pas que la wheel vienne par dessus le marquee... 
On aurait bien sur pu mettre 6 images en mettant la wheel avant le marquee. Comme ça elle aurait été caché par le marquee s'il y en avait un... Mais avec cette méthode on économise 1 téléchargement par rom scrapé ;) (sur 10000 c'est beaucoup de temps gagné ^^)

## Maintenant que ça c'est fait passons au chose sérieuse : 

### La première image, il s'agit du marquee.png, c'est donc une image fixe. Voici la ligne à indiquer :  
`$MIX_IMG1_SOURCE_1	= 'marqueefixeTEMP|fixe|marquee.png|path:image|258|65|63|36|246|32|68|90' `  
Il s'agit donc de la première (et unique) source, du premier élément  
* son nom temporaire sera 'marqueefixeTEMP'  
* Il s'agit d'une image fixe  
* son nom de fichier est _marquee.png_ (et cette image sera bien sur dans le fichier zip)  
* Ici le path:image ne sert à rien ^^  
* sa taille sera de 258x65.  
* Son coin en haut à gauche sera positionné en 63x36  
* Son coin en haut à droite sera positionné en 246x32  
* Son coin en bas à gauche sera positionné en 68x90  
* Le 4eme coin n'est pas indiqué il sera calculé automatiquement pour ne pas trop déformer l'image  

### La deuxième image viendra par dessus, si elle est trouvé au scrape. Il s'agit du marquee :  
`$MIX_IMG2_SOURCE_1	= 'marqueeTEMP|path:image|medias/media_marquee|path:image|258|65|63|36|246|32|68|90'` 
Il s'agit de la première source, du deuxième élément  
* son nom temporaire sera 'marqueeTEMP' (différent du premier élément)  
* Ici le path:image ne sert à rien ^^  
* Il faudra récupérer l'élément noté _medias/media_marquee_ que l'on a récupéré dans le fichier XML de retour de screenscraper  
* Ici le path:image indique au scraper qu'il s'agira d'une image à récupérer du scrape  
* tous les autres attributs sont identique au premier élément (puisqu'il va venir par dessus)  

### L'image suivante sera téléchargé uniquement si la deuxième n'est pas trouvé au scrape. Il s'agit de la wheel en fr :  
`$MIX_IMG2_SOURCE_2	= 'marqueeTEMP|path:image|medias/media_wheels/media_wheel_fr|path:image|258|65|63|36|246|32|68|90'`  
Il s'agit de la deuxième source, du deuxième élément  
* son nom temporaire sera 'marqueeTEMP' (identique au premier élément puisqu'il le remplace s'il n'est pas trouvé)  
* Ici le path:image ne sert à rien ^^  
* Il faudra récupérer l'élément noté _medias/media_wheels/media_wheel_fr_ que l'on a récupéré dans le fichier XML de retour de screenscraper  
* Ici le path:image indique au scraper qu'il s'agira d'une image à récupérer du scrape (comme précédement)  
* tous les autres attributs sont identique au premier élément (puisqu'il va venir par dessus encore une fois)  

Hey mais il se passe quoi s'il n'y a pas de wheel fr mais qu'il y en a une us ?  
Bein rien... C'est pour ça qu'on va ajouter les 3 lignes suivantes:  
`$MIX_IMG2_SOURCE_3	= 'marqueeTEMP|path:image|medias/media_wheels/media_wheel_eu|path:image|258|65|63|36|246|32|68|90'`  
`$MIX_IMG2_SOURCE_4	= 'marqueeTEMP|path:image|medias/media_wheels/media_wheel_us|path:image|258|65|63|36|246|32|68|90'`  
`$MIX_IMG2_SOURCE_5	= 'marqueeTEMP|path:image|medias/media_wheels/media_wheel_jp|path:image|258|65|63|36|246|32|68|90'`  

Maintenant, dans l'ordre : Je mets le marquee fixe, le marquee scrapé par dessus, s'il n'y en a pas : la wheel fr à la place, s'il n'y en a pas : la wheel eu, s'il n'y en a pas : la wheel us, s'il n'y en a pas : la wheel jp, et enfin s'il n'y en a pas, bein rien... Ce qui nous permettra de voir le marquee fixe... (on a bien fait de le mettre ^^)
Sachant que chaque élément (sauf le marquee fixe) ne sera téléchargé QUE si celui d'avant n'a pas pu l’être.  

> Pour info : Petite modification, il est maintenant possible de mettre une seule et unique ligne avec %% à la place des 2 lettre du pays. il fera la conversion tous seul et prendra dans l'ordre (en fonction de la langue du logiciel) :   

> `fr|eu|us|jp` pour le français.  
> `us|eu|jp` pour l'anglais.  

> Pas de fr pour l'anglais pour éviter des descriptions en français pour nos amis anglophones.

### La troisième image, sera le fond de neige, comme pour le marquee fixe, les attributs sont très proches : 
$MIX_IMG3_SOURCE_1	= 'screenfixeTEMP|fixe|neige.png|path:image|200|200|50|150|170|138|65|263'  
Première source, du troisième élément  
* son nom temporaire sera 'screenfixeTEMP'  
* Il s'agit d'une image fixe  
* son nom de fichier est _neige.png_ (et cette image sera bien sur dans le fichier zip)  
* Ici le path:image ne sert à rien ^^  
* sa taille sera de 200x200.  
* Son coin en haut à gauche sera positionné en 50x150  
* Son coin en haut à droite sera positionné en 170x138  
* Son coin en bas à gauche sera positionné en 65x263  
* Le 4eme coin n'est pas indiqué il sera calculé automatiquement comme d'habitude

### La quatrième image sera le screenshot qui viendra par dessus le fond neige (s'il est trouvé au scrape) :  
$MIX_IMG4_SOURCE_1	= 'screenTEMP|path:image|medias/media_screenshot|path:image|200|200|50|150|170|138|65|263'  
Première source, du quatrième élément  
* son nom temporaire sera 'screenTEMP' (différent du troisième élément, meme s'il vient par dessus)  
* Ici le path:image ne sert à rien ^^  
* Il faudra récupérer l'élément noté _medias/media_screenshot_ que l'on a récupéré dans le fichier XML de retour de screenscraper  
* Ici le path:image indique au scraper qu'il s'agira d'une image à récupérer du scrape  
* tous les autres attributs sont identique à l'élément neige (puisqu'il va venir par dessus)  

### Enfin, sur le tout, on mets la cinquième image, la borne :  
`$MIX_IMG5_SOURCE_1	= 'moonfixeTEMP|fixe|moon.png|path:image|340|400|CENTER|CENTER'`  
Première source, du cinquième élément (Lylou multipass)  
* son nom temporaire sera 'moonfixeTEMP'  
* Il s'agit d'une image fixe  
* son nom de fichier est _moon.png_ (et cette image sera bien sur dans le fichier zip)  
* Ici le path:image ne sert à rien ^^  
* sa taille sera de 340x400.  
* Pour sa position, on ne va pas s’embêter à calculer, vue qu'elle remplis l'intégralité de l'image final, on va simplement la centrer, en largeur et en hauteur

Il ne reste plus qu'a enregistrer le fichier, de zipper le tout (n'oublier pas l'exemple ;) ) et a coller ce fichier zip dans le répertoire Mix.

Le logiciel le détectera tout seul et l'affichera dans le menu déroulant.

Et voila ;)

Bon courage pour vos créations, et n’hésitez pas à partager.

(Je vous donne RDV sur le site de la [recalbox](http://blog.recalbox.com/forums/topic/soft-universal-xml-scraper-scrappez-vos-roms-en-fr/) )

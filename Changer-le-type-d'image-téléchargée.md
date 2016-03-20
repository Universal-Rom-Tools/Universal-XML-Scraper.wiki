# Les images

Universal XML Scraper est très modulable, vous pouvez presque tous changer depuis le fichier **UXS-config.ini**

Dans chaque profil, vous trouverez les différents éléments du fichier XML créé par le scraper.  
Dans le profil *[ScreenScraper-Recalbox v4]* les éléments pour les image sont :  

`$ELEMENT_11 		= 'image|path:image|medias/media_screenshot|path:image'`  
`$ELEMENT_12 		= 'image|path:image|medias/media_boxs/media_boxs2d/media_box2d_fr|path:image'`  
`$ELEMENT_13 		= 'image|path:image|medias/media_boxs/media_boxs2d/media_box2d_eu|path:image'`  
`$ELEMENT_14 		= 'image|path:image|medias/media_boxs/media_boxs2d/media_box2d_us|path:image'`  
`$ELEMENT_15 		= 'image|path:image|medias/media_boxs/media_boxs2d/media_box2d_jp|path:image'`

Pour changer le type d'image, la partie à changer est le troisième attribut de chaque ligne (les attributs étant séparé par des '|' )

**Dans le profil par défaut, le logiciel télécharge donc, par ordre de priorité :**  

1. medias/media_screenshot -> Les screenshots
2. medias/media_boxs/media_boxs2d/media_box2d_fr -> S'il ne trouve pas de Screenshot, les box en 2D région France
3. medias/media_boxs/media_boxs2d/media_box2d_eu -> S'il ne trouve pas de box en 2D région France, les box en 2D région Europe
4. etc...

Vous pouvez en ajouter et en retirer (pensez à bien refaire la numérotation des différents éléments)

**Voici la liste des images que vous pouvez mettre :** 

* *medias/media_screenshot* -> Les screenshots
* *medias/media_fanart* -> Les fanarts
* *medias/media_wheels/media_wheel_XX* -> les média wheels par région (ou XX peut être : fr, eu, us, jp)
* *medias/media_wheelscarbon/media_wheelcarbon_XX* -> les média wheels version carbon par région (ou XX peut être : fr, eu, us, jp)
* *medias/media_wheelssteel/media_wheelsteel_XX* -> les média wheels version steel par région (ou XX peut être : fr, eu, us, jp)
* *medias/media_boxs/media_boxstexture/media_boxtexture_XX* -> les textures de boites par région (ou XX peut être : fr, eu, us, jp)
* *medias/media_boxs/media_boxs2d/media_box2d_XX* -> les boites en 2D par région (ou XX peut être : fr, eu, us, jp)
* *medias/media_boxs/media_boxs3d/media_box3d_XX* -> les boites en 3D par région (ou XX peut être : fr, eu, us, jp)
* *medias/media_supports/media_supportstexture/media_supporttexture_XX* -> L’étiquettes des cartouches par région (ou XX peut être : fr, eu, us, jp)
* *medias/media_supports/media_supports2d/media_support2d_XX*  -> Les cartouches par région (ou XX peut être : fr, eu, us, jp)
* *medias/media_bezels/media_bezel4-3* -> Le bezel en 4/3
* *medias/media_bezels/media_bezel16-9* -> Le bezel en 16/9
* *medias/media_bezels/media_bezel16-10* -> Le bezel en 16/10

## Et pour les fainéants voici plusieurs set prêt à copier/coller :

### Le screenshot, puis les boîtiers 2D (réglage par défaut)
`$ELEMENT_11 		= 'image|path:image|medias/media_screenshot|path:image'`  
`$ELEMENT_12 		= 'image|path:image|medias/media_boxs/media_boxs2d/media_box2d_fr|path:image'`  
`$ELEMENT_13 		= 'image|path:image|medias/media_boxs/media_boxs2d/media_box2d_eu|path:image'`  
`$ELEMENT_14 		= 'image|path:image|medias/media_boxs/media_boxs2d/media_box2d_us|path:image'`  
`$ELEMENT_15 		= 'image|path:image|medias/media_boxs/media_boxs2d/media_box2d_jp|path:image'`

### Les boîtiers 2D, puis le screenshot
`$ELEMENT_11 		= 'image|path:image|medias/media_boxs/media_boxs2d/media_box2d_fr|path:image'`  
`$ELEMENT_12 		= 'image|path:image|medias/media_boxs/media_boxs2d/media_box2d_eu|path:image'`  
`$ELEMENT_13 		= 'image|path:image|medias/media_boxs/media_boxs2d/media_box2d_us|path:image'`  
`$ELEMENT_14 		= 'image|path:image|medias/media_boxs/media_boxs2d/media_box2d_jp|path:image'`  
`$ELEMENT_15 		= 'image|path:image|medias/media_screenshot|path:image'`  

### Les boîtiers 3D, puis le screenshot
`$ELEMENT_11 		= 'image|path:image|medias/media_boxs/media_boxs3d/media_box3d_fr|path:image'`  
`$ELEMENT_12 		= 'image|path:image|medias/media_boxs/media_boxs3d/media_box3d_eu|path:image'`  
`$ELEMENT_13 		= 'image|path:image|medias/media_boxs/media_boxs3d/media_box3d_us|path:image'`  
`$ELEMENT_14 		= 'image|path:image|medias/media_boxs/media_boxs3d/media_box3d_jp|path:image'`  
`$ELEMENT_15 		= 'image|path:image|medias/media_screenshot|path:image'`  

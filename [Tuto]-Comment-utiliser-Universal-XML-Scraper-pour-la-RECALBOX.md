**Universal XML Scraper** vous permet de Scraper vos répertoires de roms simplement en se basant sur le site [Screenscraper](http://www.screenscraper.fr) qui est une base de données FR  
Voici le Tuto pour la [RECALBOX](http://www.recalbox.com/) 

***


# Pré-requis
* Logiciel Universal XML Scraper à télécharger [Dernière version](https://github.com/Universal-Rom-Tools/Universal-XML-Scraper/releases) _(attention à prendre la version X64 si vous êtes en 64bits)_

* Roms au format **.zip** ou **.7z** obligatoire. privilégier des rom sets connus (No-Intro, FullSet, Tosec, retrobution,…).
* Etre sous environnement Windows
* Voir la RECALBOX sur son réseau (normalement _//RECALBOX/_ )
* Logiciel [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) à télécharger (optionnel)
* prendre connaissance des pages ci-dessous : (optionnel)  
https://github.com/recalbox/recalbox-os/wiki/acc%C3%A8s-root-sur-Terminal--%28FR%29  
https://github.com/recalbox/recalbox-os/wiki/Commandes-linux-%28FR%29  

# Installation/configuration

1) Télécharger le logiciel Universal XML Scraper et le garder sur le PC  
2) On ouvre le logiciel par un double clic  
puis _**Exécuter**_ sur la fenêtre d'avertissement de sécurité  
![](http://zupimages.net/up/16/13/4mol.jpg)

Les sous-dossiers et fichiers suivants sont créés automatiquement :
* dossier "_/LanguageFiles_"
* dossier "_/Ressources_"
* dossier "_/Mix_"
* fichier "_log.txt_"
* fichier "_UXS-config.ini_"

Ci-dessous le logiciel  ouvert et fonctionnel  
![](https://raw.githubusercontent.com/Universal-Rom-Tools/Universal-XML-Scraper/master/Images/Interface.jpg)

3) Charger le profil correspondant à votre version de RECALBOX (ou gardé celui par defaut : **Screenscraper(Mix)-Recalbox V4**)  
* menu "_Fichier_"
* fonction "_Charger un profil_"
* choisir le profil correspondant (dans l'exemple il s'agit de la V4)
* Pressez le bouton "_Sélectionner_"  

![](http://zupimages.net/up/16/13/9r59.jpg)

4) Configurer les chemins  

2 Possibilités s'offre à vous : 

_Configuration Automatique_
Vous avez une recalbox V4 standard avec vos roms sur la SD de celle-ci.
Il vous suffit de sélectionner le système à scraper dans la liste
* menu "_Edition_"
* fonction "_Configuration Automatique_"
les chemins se configureront tous seul.

![](https://raw.githubusercontent.com/Universal-Rom-Tools/Universal-XML-Scraper/master/Images/Menu%20configuration%20automatique.jpg)

Si vous avez un message qui vous indique :  
![](https://raw.githubusercontent.com/Universal-Rom-Tools/Universal-XML-Scraper/master/Images/Erreur%20configuration%20automatique.jpg) 

Vous pouvez modifier le chemin de la configuration automatique : 
* menu "_Edition_"
* fonction "_Configuration_"

La fenêtre ci-dessous s'ouvre  
![](https://raw.githubusercontent.com/Universal-Rom-Tools/Universal-XML-Scraper/master/Images/Fentre%20de%20configuration.jpg)

Dans la partie de droite (Conf. Auto.)
Cliquez sur le bouton parcourir (...) pour indiquer le répertoire racine de vos systèmes contenant les Roms.
Cela peut, par exemple, être une clé USB, un disque dur externe, un partage réseau, etc...
Enregistrez et normalement vous devriez pouvoir avoir accès au menu de configuration automatique

_Configuration Manuelle_

Dans l'exemple ci-dessous nous partirons sur le système FBA, les roms et le fichier gamelist sont stockés sur la RECALBOX dans le dossier dédié qui a été créé lors de l'installation.
Il faut adapter ces chemins à votre cas si vous êtes dans une configuration différente (stockage sur disque dur externe, clé USB, Nas...)
* menu "_Edition_"
* fonction "_Configuration_"

La fenêtre ci-dessous s'ouvre  
![](https://raw.githubusercontent.com/Universal-Rom-Tools/Universal-XML-Scraper/master/Images/Fentre%20de%20configuration.jpg)

**a) Chemin des roms à scrapper**
il faut entrer le chemin ou vous avez stocker vos roms au format .zip ou .7z  
pour cela cliquer sur les `...` (3 petits points) en bout de ligne et pointer sur le dossier correspondant.  
dans l'exemple : `\\RECALBOX\share\roms\fba\`  
**b) Chemin du fichier XML**
il faut indiquer le chemin de votre fichier "_gamelist.xml_"  
dans l'exemple : `\\RECALBOX\share\roms\fba\gamelist.xml`  
**c) Chemin des roms dans le fichier XML**  
ne rien toucher et laisser le chemin par défaut  
dans l'exemple : `./`  
**d) Chemin des images à télécharger**  
il faut indiquer au logiciel où seront stockées les images qui seront rapatriées depuis le site screenscraper.fr  
dans l'exemple : `\\RECALBOX\share\roms\fba\downloaded_images\`  
**e) Chemin des images dans le fichier XML**  
ne rien toucher et laisser le chemin par défaut  
dans l'exemple : `./downloaded_images/`  

Une fois les chemins correctement renseignés presser le bouton "Enregistrer"

# Utilisation

1) Effectuer un "_Kill_" d'Emulationstation
  
Vous trouverez ci-dessous deux méthodes pour effectuer cette commande qui consiste à arrêter le logiciel Emulationstation dans la RECALBOX.  
Cette opération se traduit par un écran noir à la place de l'écran de choix des systèmes sur la RECALBOX.  
**Ne pas passer à l'étape suivante si celle-ci n'est pas effectuée avec succès ; sinon les informations générées ne seront pas retranscrites sur la RECALBOX**  

### 1ère méthode : utiliser la fonction intégrée au logiciel  
* menu "_Commande SSH_"  
* fonction "_Tuer Emulationstation_"  

### 2ème méthode : utiliser le logiciel PuTTY  

préalablement téléchargé (cf. pré-requis optionnel), il sert d'interface pour taper des commandes à exécuter sur la RECALBOX depuis son PC  
* Double cliquer sur _PuTTY.exe_ puis exécuter sur la fenêtre d'avertissement de sécurité  
* Une fois le logiciel ouvert il faut donner au logiciel l'adresse de la RECALBOX sur votre réseau  
![](http://zupimages.net/up/16/13/bia5.jpg)

pour cela taper _**RECALBOX**_ dans le cadre "_Host Name (or IP adress)_" ; ne toucher à rien d'autre et pressez le bouton "Open" en bas de fenêtre.  
Dans la fenêtre noire qui s'est ouvert il va falloir taper le login et le mot de passe administrateur de votre RECALBOX ;   les infos ci-dessous sont celles par défaut à modifier par les vôtres le cas échéant :  
* login : `root` + touche "Entrée"
* mot de passe : `recalboxroot` + touche "Entrée"
* puis la ligne de commande suivante après le # : `/etc/init.d/S31emulationstation stop`  
![](http://zupimages.net/up/16/13/x0rf.jpg)

Si tout s'est déroulé correctement, l'écran de votre RECALBOX doit être noir et vous pouvez passez à l'étape suivante.

2) Lancer le Scrape en cliquant sur la flèche verte centrale  
![](http://zupimages.net/up/16/13/raj6.jpg)

Ou Si vous souhaitez scraper l’intégralité de vos systèmes 
* menu "_Edition_"
* fonction "_Scraper tous les systèmes_"

3) Normalement le logiciel reconnait le système choisi grâce au nom de son répertoire, si ce n'est pas le cas, Choisissez le système souhaité (dans l'exemple Game Boy Advance) puis presser le bouton "_Sélectionner_"  
![](http://zupimages.net/up/16/13/qojq.jpg)

Le Scrape se lance et va se dérouler en deux étapes.

**1ère étape : Calcul du HASH et récupération des informations**  
le _HASH_ est la référence commune entre vos ROM et le site [Screenscraper](http://www.screenscraper.fr)  
* l'avantage c'est qu'aucune erreur n'est possible (1 Hash = 1 jeu)  
* l'inconvénient est qu'il faut trouver des rom sets dont les roms sont connues par le site [Screenscraper](http://www.screenscraper.fr)   

Cette opération prend plus au moins de temps selon le nombre de roms à scraper, le débit de votre bande ADSL, votre connexion réseau, et la vitesse de votre support de stockage des roms.  

**2ème étape : Fusion des informations**  
Le logiciel Fusionne toutes les informations récupérées pour les mettre dans un seul fichier XML (la gamelist)  

A la fin de l'opération vous aurez le message suivant :  
![](https://raw.githubusercontent.com/Universal-Rom-Tools/Universal-XML-Scraper/master/Images/Bilan%20de%20scrape.jpg)

Dans l'exemple ci-dessus, Le scrape a été annulé au bout de **7** Roms, le logiciel a bien trouvé **7** roms et les a ajoutées.
cela signifie que pour les **7** roms j'aurais soit le descriptif + l'image ou un des deux éléments.
durée moyenne par rom **2.037s**
durée de l'opération chez moi **0h 0m 20s**

4) Rebooter la RECALBOX

### 1ère méthode : utiliser la fonction intégrée au logiciel  
* menu "_Commande SSH_"  
* fonction "_Redemarrer_"  

### 2ème méthode : utiliser le logiciel PuTTY  
dans la fenêtre noire taper la commande suivante après le # `reboot`  
![](http://zupimages.net/up/16/13/ejub.jpg)

Après s'être relancée vous devriez avoir sur votre RECALBOX quelque chose comme cela :  
![](http://zupimages.net/up/16/13/dmcp.jpg)


_Un grand merci à @angelfred du forum [Recalbox](http://blog.recalbox.com/forums/) pour son Tuto ;)_
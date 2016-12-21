Making a MIX Template is now "easy".  
Like a theme in emulationstation, all information are in a XML Descriptor.  
All files in a zip and there is a "repository" to publish them to the community.  

***

This is the description of all information needed to make a good MIX Template.

# ZIP File structure : 

The zip filename **must** be the same as the name you give to your template (in _config.xml_) it's important

All information and file must be at the "root" position in a zip file like this : 

PIC 1-Zip Structure

The minimum file needed are : 
* config.xml
* Empty_exemple.jpg
* Full_exemple.jpg

You can add "Fixe" picture to your template at the same level.

## config.xml

The main file with all the information needed

## Empty_exemple.jpg

An exemple of what is "generated" by UXS if no media were found

**The file need to be in 400x200**

It can be "empty" like this : 
PIC 2-Empty_exemple.jpg

## Full_exemple.jpg

An exemple with all the media founded

**The file need to be in 400x200**

like this : 
PIC 3-Full_exemple.jpg

## Other image files

You can add other "Fixe image" to your template like Flag, arcade cabinet, TV screen, what you want to add...

***

# Creating the config.xml file

The config.xml file must be a legit XML file ( [XML Syntax](http://www.w3schools.com/xml/xml_syntax.asp) )
It's composed of 2 parts : 
* The "header" part
* The "Elements" part

## The Header

It contain all "descriptive" informations and some general configuration.  

### XML Prolog
Optional, but you can add it : 
    <?xml version="1.0" encoding="UTF-8"?>

### Root
The root element contain the Template Name as attribut. It must match the Zip filename.

    <Profil Name="Arcade (moon)"> 

### Node
The "header" nodes are the folowing : 

#### Infos
It contain the "Author" and the Template "Description"
If you want you can add "@CRLF" to structure your Description

    <Infos>
       <Author>Screech</Author>
       <Description>A nice cabinet (moon, credit : omegaman) with Marquee (or wheel in the Marquee) and screenshot</Description>
    </Infos>

#### General
It contain : 
* _**Empty_Exemple**_ : Your "Empty_exemple.jpg" filename
* _**Full_Exemple**_ : Your "Full_exemple.jpg" filename
* _**Target_Width**_ : The "Default" width (you can change it in UXS option directly)
* _**Target_Height **_: The "Default" Height (you can change it in UXS option directly)

    <General>
       <Empty_Exemple>Empty_exemple.jpg</Empty_Exemple>
       <Full_Exemple>Full_exemple.jpg</Full_Exemple>
       <Target_Width>341</Target_Width>
       <Target_Height>400</Target_Height>
    </General>

#### Compression
It define if there is a "post" action after the mix generation.
I use pngquant, but if you want you can try "other" compressor or post traitment 

* _**use**_ : simply "yes" or "no" to activate or desactivate.
* _**soft**_ : the "exe" file you want to use. It need to be in the UXS's "ressources" folder.
* _**parameter**_ : the parameter you want to use. It will be placed just after the "exe" and before the full path to the rendered picture. (in the exemple below it will be : _pngquant.exe --force --verbose --ordered --speed=1 --quality=30-90 --ext .png "FullPathToPicture"_ )

    <Compression>
       <use>yes</use>
       <soft>pngquant.exe</soft>
       <parameter>--force --verbose --ordered --speed=1 --quality=30-90 --ext .png</parameter>
    </Compression>



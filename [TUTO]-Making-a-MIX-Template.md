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

>	\<?xml version="1.0" encoding="UTF-8"?> 

### Root
The root element contains the Template Name as attribut. It must match the Zip filename.

>    \<Profil Name="Arcade (moon)"> 

### Node
The "header" nodes are the folowing : 

#### Infos
It contains : 
* _**Author**_ : Your name or pseudo  
* _**Description**_ : A "light" description of your template. If you want you can add "@CRLF" to structure your Description  

>	\<Infos>  
>		\<Author>Screech\</Author>  
>		\<Description>A nice cabinet (moon, credit : omegaman) with Marquee (or wheel in the Marquee) and screenshot\</Description>  
>	\</Infos>  

#### General
It contains : 
* _**Empty_Exemple**_ : Your "Empty_exemple.jpg" filename
* _**Full_Exemple**_ : Your "Full_exemple.jpg" filename
* _**Target_Width**_ : The "Default" width (you can change it in UXS option directly)
* _**Target_Height**_ : The "Default" Height (you can change it in UXS option directly)  

>	\<General>  
>		\<Empty_Exemple>Empty_exemple.jpg\</Empty_Exemple>  
>		\<Full_Exemple>Full_exemple.jpg\</Full_Exemple>  
>		\<Target_Width>341\</Target_Width>  
>		\<Target_Height>400\</Target_Height>  
>	\</General>  

#### Compression
It define if there is a "post" action after the mix generation.
I use pngquant, but if you want you can try "other" compressor or post traitment 

* _**use**_ : simply "yes" or "no" to activate or desactivate.
* _**soft**_ : the "exe" file you want to use. It need to be in the UXS's "ressources" folder.
* _**parameter**_ : the parameter you want to use. It will be placed just after the "exe" and before the full path to the rendered picture. (in the exemple below it will be : _pngquant.exe --force --verbose --ordered --speed=1 --quality=30-90 --ext .png "FullPathToPicture"_ )  

>	\<Compression>  
>		\<use>yes\</use>  
>		\<soft>pngquant.exe\</soft>  
>		\<parameter>--force --verbose --ordered --speed=1 --quality=30-90 --ext .png\</parameter>  
>	\</Compression>  

#### Root, Game, Country

Don't touch these nodes ;) I need it to "read" more efficiently the API Request return ;)  
(But I need them)   

### Elements

Elements are the structured part for each images or GDI_Function.  
1 Element node by image or function.  
It works like "stack" so first image will be first, second one on top of the first one, and so on...  
So ordering your "lyer" is important.  

The same for GDI_Function, They (when needed) act on the "last" elements.  

#### The structure 

All element can "accept" some node. This is the list : 

* _**Name**_

The Element name. Easy... But, it have an other function. You can do "fallback" with it.
If 2 elements have the same name, the second one is used only if the first one don't work.
Exemple : 
First Element is a Screenshot named "MainPic"
Second Element is a 2D Box named "MainPic"
If there is a screenshot available, no 2D Box were downloaded.
If no screenshot is available, it try to download the 2D Box.
It works with 2, 3, or more fallback...

>	\<Name>fanartTEMP</Name>

FYI : I always name them with "TEMP" but it's just me... It's not needed ;)

* _**Source_Type**_

The Source to use.  
It can be :  
1. _**Fixe_Value**_ : simply a predefined picture you put in the Template ZIP.  
2. _**XML_Value**_ : a dynamique picture comming from the scrape  
3. _**GDI_Function**_ : a function (see Source_Function part)  

* _**Source_Function**_  

This is some function you can use :  
 1. _**Transparency**_ : put an alpha transparancy on the last Element (Source_Value = 0 to 1, where 0 is total transparancy, 1 is total opacity)  

>\<Element>  
>\<Name>TransTEMP\</Name>  
>\<Source_Type>GDI_Function\</Source_Type>  
>\<Source_Function>Transparency\</Source_Function>  
>\<Source_Value>0.25\</Source_Value>  
>\</Element>  

 2. _**TransparencyZone**_ : put an alpha transparancy zone on the last Element (Source_Value = 0 to 1, where 0 is total transparancy, 1 is total opacity and Zone defined by : Target_Width, Target_Height, Target_TopLeftX, Target_TopLeftY)  

>\<Element>  
>\<Name>FusionCutTEMP\</Name>  
>\<Source_Type>GDI_Function\</Source_Type>  
>\<Source_Function>TransparencyZone\</Source_Function>  
>\<Source_Value>0.50\</Source_Value>  
>\<Target_Width>%0.359\</Target_Width>  
>\<Target_Height>%0.68\</Target_Height>  
>\<Target_TopLeftX>%0.610\</Target_TopLeftX>  
>\<Target_TopLeftY>%0.22\</Target_TopLeftY>  
>\</Element>  



* _**source_Origin**_
* _**Source_Value**_
* _**Target_Width**_
* _**Target_Height**_
* _**Target_OriginX**_
* _**Target_OriginY**_
* _**Target_TopLeftX**_
* _**Target_TopLeftY**_
* _**Target_TopRightX**_
* _**Target_TopRightY**_
* _**Target_BottomLeftX**_
* _**Target_BottomLeftY**_
* _**Target_Maximize**_

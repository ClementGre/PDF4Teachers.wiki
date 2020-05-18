Actuellement nous recevons beaucoup de copies sous la forme de photos que nos élèves / étudiants nous envoient avec leur smartphone.
Peut-être PDF4Teachers inclura un jour cette fonctionnalité, mais en attendant, je propose une solution très efficace pour générer des PDF depuis des dossiers contenant des photos des différentes pages des copies : ceci requiert l'installation de ImageMagick + Ghostscript.

Linux : à adapter en fonction de votre packager :
> sudo apt-get install imagemagick

Je crois que Ghostscript est installé par défaut.

OSX : à installer à travers brew
> brew install imagemagick

> brew install ghostscript

Windows 64 bits , télécharger et installer avec les options par défaut :
https://github.com/ArtifexSoftware/ghostpdl-downloads/releases/download/gs952/gs952w64.exe
https://sourceforge.net/projects/imagemagick/files/im7-exes/ImageMagick-7.0.7-25-Q8-x64-static.exe/download

ImageMagick s'utilise en ligne de commande :

**windows :** ouvrir un terminal de commande (cmd), aller dans le dossier des images avec la commande cd, puis par exemple :
> magick \*.jp\*g -resize "2000000@>" test.pdf

ou pour des images png :
> magick \*.png -resize "2000000@>" test.pdf

Ceci a pour effet de génèrer un PDF nommé test.pdf, à partir de toutes les images .jpg ou .jpeg contenues dans le dossier, après avoir réduit les images à la taille 2Mpixels (si elles sont plus grandes). Elles sont insérées dans l’ordre alphabétique de leur nom. On peut remplacer .jpg par .png au autre selon le format des images reçues.

**Linux et OSX :** ouvrir un terminal de commande, aller dans le dossier des images avec la commande cd, puis par exemple :
> convert \*.jp\*g -resize "2000000@>" test.pdf

sous Linux et OSX on peut remplacer *.jpg par *.pdf si on a reçu des scan page par page au format PDF mais ImageMagick n'étant pas conçu à la base pour prendre du PDF en entrée, ceci a tendance à générer un PDF visuellement un peu dégradé. Il vaut donc mieux réaliser ceci avec Ghostscript ou scripter Aperçu, sur [ce tuto](https://github.com/themsou/PDF4Teachers/wiki/Génération-d'une-copie-PDF-à-partir-de-plusieurs-fichiers-PDF) qui fonctionne aussi pour Windows.

Je joins ici un script que j'ai écrit pour traiter un lot de sous dossiers, en fabriquant un pdf du nom de chaque sous-dossier. Il faut prendre soin de nommer intelligemment les sous-dossiers d’images (par exemple prénom.nom), et après c’est du velours 👍.

Exemple d’arborescence de dossiers :

Dossier_DS_du groupe_G1

   -> Truc.Machin (sous-dossier qui contient les photos de la copie de Truc Machin)

   -> Choupinette.Bidule (sous-dossier qui contient les photos de la copie de Choupinette Bidule)

   -> ….

   -> ….

Sous Windows, je propose de copier ce script dans le dossier C:\Windows, pour qu'il soit dans le PATH (chemin de recherche des exécutables), ou bien dans un dossier perso mais il faut alors modifier le PATH système, voir [ce tuto](https://github.com/themsou/PDF4Teachers/wiki/Génération-d'une-copie-PDF-à-partir-de-plusieurs-fichiers-PDF). Sous OSX et Linux, pour qu'il soit dans le PATH, placez le dans /usr/local/bin par exemple. Personnellement, je préfère me créer dans mon dossier perso un dossier scripts et modifier mon PATH en éditant le fichier caché .bash_profile ou .bashrc, en y ajoutant la ligne:
export PATH=$PATH:~/scripts

Bonne génération automatisée de PDFs !

script windows : [img2pdf_lot.bat](https://github.com/themsou/PDF4Teachers/blob/master/scripts/img2pdf_lot.bat)
script windows uniquement pour des images png (moins de messages d'erreur qui saturent l'écran) : [png2pdf_lot.bat](https://github.com/themsou/PDF4Teachers/blob/master/scripts/png2pdf_lot.bat)
script windows uniquement pour des images jpeg (moins de messages d'erreur qui saturent l'écran) : [jpg2pdf_lot.bat](https://github.com/themsou/PDF4Teachers/blob/master/scripts/jpg2pdf_lot.bat)

script Linux / OSX : A venir...
Lorsque nous recevons une copie sous la forme de PDF scannés page par page, il est nécessaire de les fusionner pour corriger cette copie avec PDF4Teachers.
Peut-être PDF4Teachers inclura un jour cette fonctionnalité, mais en attendant, je propose une solution très efficace pour générer un PDF depuis un dossier contenant les fichiers PDF de la copie : pour windows ceci requiert l'installation de Ghostscript. Pour les infos d'installation, voir le sujet [Génération d'une copie PDF à partir d'images](https://github.com/themsou/PDF4Teachers/wiki/Génération-d'une-copie-PDF-à-partir-d'images).

--------------
**Windows**

Vérification de l'installation de Ghostscript :
Lancer un terminal de commande windows (cmd), et taper la commande _path_ : 
  > path

vérifier que le chemin de Ghostscript y apparait (pour version 9.52: _C:\program files\gs\gs9.52\bin_ ). Comme ce n'est en général pas le cas, il faut aller modifier la variable d'environnement PATH de windows dans Panneau de configuration -> système -> paramètres systèmes avancés -> variables d'environnement. Dans la fenêtre du bas _Variables Système_ sélectionner _path_, cliquer sur _modifier_, puis _nouveau_ et saisir le chemin de Ghostscript. L'autre possibilité est de modifier le script fourni ci-dessous en remplaçant gswin64c par l'ensemble du chemin (en ce moment "c:\program files\gs\gs9.52\bin\gswin64c")

Utilisation du script :
- placer le script impérativement dans un dossier faisant partie des chemins de la variable d'environnement path (par exemple un sous-dossier scripts dans le dossier perso, mais il faut alors ajouter ce chemin dans path comme ci-dessus)
- ouvrir un terminal de commande windows (cmd)
- se déplacer dans le dossier contenant les fichiers pdf à traiter (par exemple ici dans une clé USB E:\copies\bidule_chouette) avec la commande cd :

  > E:
  
  > cd copies\bidule_chouette

- fusionner les pdf en lançant le script (avec en paramètre le nom du fichier à créer) :

  > mergePDF nom_du_fichier_à_créer.pdf

--------------
**Linux**

Ghostscript devrait déjà être installé, il ne doit pas y avoir de problème de chemin. Placer le script dans un dossier faisant partie du chemin des exécutables comme _~/bin/_ (le vérifier dans un terminal avec la commande _echo $PATH_). Personnellement, je préfère me créer dans mon dossier perso un dossier _scripts_ et modifier mon PATH en éditant le fichier caché _.bashrc_, en y ajoutant la ligne:
  > export PATH=$PATH:~/scripts

En général il faut ajouter les droits d'exécution au script. Dans le terminal, aller avec la commande cd dans le dossier où se trouve le script (chez moi _~/scripts_), puis ajouter les droits avec _chmod_ :
  > cd ~/scripts

  > chmod a+x mergePDF_gs.sh

Utilisation :
Lancer un terminal de commande, naviguer dans le dossier contenant les fichiers à fusionner avec la commande cd.
lancer le script interactif qui demandera le nom du fichier pdf à créer :
  > mergePDF_gs

--------------
**MacOSX**

On peut utiliser le même script que Linux (ci-dessous), à condition d'installer Ghostscript (voir tuto [Génération d'une copie PDF à partir d'images](https://github.com/themsou/PDF4Teachers/wiki/Génération-d'une-copie-PDF-à-partir-d'images) )

Mais Aperçu contient des scripts qui font ça aussi, sans avoir besoin d'installer Ghostscript. Ci-dessous un script qui appelle ces fonctionnalités scriptables de Aperçu. Placer le script dans un dossier inclus dans la variable d'environnement $PATH. Dans _/usr/local/bin_ par exemple. Personnellement, je préfère me créer dans mon dossier perso un dossier _scripts_ et modifier mon PATH en éditant le fichier caché _.bash_profile_, en y ajoutant la ligne:
  > export PATH=$PATH:~/scripts

En général il faut ajouter les droits d'exécution au script. Voir procédure ci-dessus dans Linux.

Utilisation :
Lancer un terminal de commande, naviguer dans le dossier contenant les fichiers à fusionner avec la commande cd.
lancer le script interactif qui demandera le nom du fichier pdf à créer :
  > mergePDF_gs
--------------
**Bonne correction de copies PDF !**

Script Windows : [mergePDF.bat](https://raw.githubusercontent.com/themsou/PDF4Teachers/master/scripts/mergePDF.bat) 

Script Linux & MacOSX : [mergePDF_gs.sh](https://raw.githubusercontent.com/themsou/PDF4Teachers/master/scripts/mergePDF_gs.sh)

Script MacOSX basé sur Aperçu : [mergePDF.sh](https://raw.githubusercontent.com/themsou/PDF4Teachers/master/scripts/mergePDF.sh)



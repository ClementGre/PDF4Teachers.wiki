Lorsque nous recevons une copie sous la forme de PDF scannés page par page, il est nécessaire de les fusionner pour corriger cette copie avec PDF4Teachers.
Peut-être PDF4Teachers inclura un jour cette fonctionnalité, mais en attendant, je propose une solution très efficace pour générer un PDF depuis un dossier contenant les fichiers PDF de la copie : pour windows ceci requiert l'installation de Ghostscript. Pour les infos d'installation, voir le sujet [Génération d'une copie PDF à partir d'images](https://github.com/themsou/PDF4Teachers/wiki/Génération-d'une-copie-PDF-à-partir-d'images).

**Windows**

Vérification de l'installation de Ghostscript :
Il est nécessaire de combiner l'utilisation de 2 fichiers scripts .bat pour réaliser cette tâche avec Ghostscript.
Lancer un terminal de commande windows (cmd), et avec la commande path : 
  > path

vérifier que le chemin de Ghostscript y apparait (normalement C:\program files\gs\gs9.xx\bin )

Ce n'est en général pas le cas, il faut donc aller modifier la variable d'environnement PATH de windows dans Panneau de configuration -> système -> paramètres systèmes avancés -> variables d'environnement. Dans la fenêtre du bas _Variables Système_ sélectionner _path_, cliquer sur _modifier_, puis _nouveau_ et saisir le chemin de Ghostscript. L'autre possibilité est de modifier les scripts fournis ci-dessous en remplaçant gswin64c par l'ensemble du chemin (en ce moment "c:\program files\gs\gs9.52\bin\gswin64c")

Utilisation des scripts :
- placer les 2 scripts impérativement dans un dossier faisant partie des chemins de la variable d'environnement path (par exemple un sous-dossier scripts dans le dossier perso, mais il faut alors ajouter ce chemin dans path comme ci-dessus)
- ouvrir un terminal de commande windows (cmd)
- se déplacer dans le dossier contenant les fichiers pdf à traiter (par exemple ici dans une clé USB E:\copies\bidule_chouette) avec la commande cd :

  > E:
  
  > cd copies\bidule_chouette

- fusionner les pdf en lançant le script :

  > mergePDF

la copie se nomme _merged.pdf_. Elle contient 1 page blanche au début, ceci est lié au fonctionnement du double script et aux contraintes de Ghostscript.

**linux**
Ghostscript devrait déjà être installé, il ne doit pas y avoir de problème de chemin. Placer le script dans un dossier faisant partie du chemin des exécutables comme _~/bin/_ (le vérifier dans un terminal avec la commande _echo $PATH_)

**MacOSX**
Aperçu contient des scripts qui font très bien ça, inutile d'utiliser Ghostscript. Ci-dessous un script qui appelle ces fonctionnalités scriptables de Aperçu. Placer le script (renommer l'extension .txt en .sh) dans un dossier inclus dans la variable d'environnement $PATH. Dans _/usr/local/bin_ par exemple. Personnellement, je préfère me créer dans mon dossier perso un dossier _scripts_ et modifier mon PATH en éditant le fichier caché _.bash_profile_, en y ajoutant la ligne:
  > export PATH=$PATH:~/scripts

En général il faut ajouter les droits d'exécution au script. Dans le terminal, aller avec la commande cd dans le dossier où se trouve le script (chez moi ~/scripts), puis ajouter les droits avec chmod :
  > cd ~/scripts

  > chmod a+x mergePDF.sh

Utilisation :
Lancer un terminal de commande, naviguer dans le dossier contenant les fichiers à fusionner avec la commande cd.
lancer le script interactif :
  > mergePDF


Bonne correction de copies PDF !

Script Windows (les 2 scripts sont nécessaires (mais on n'appelle que le premier, qui se charge d'appeler le deuxième), ils sont à placer au même endroit, impérativement dans un dossier du PATH) : [mergePDF.bat](https://raw.githubusercontent.com/themsou/PDF4Teachers/master/scripts/mergePDF.bat) et [mergePDF2.bat](https://raw.githubusercontent.com/themsou/PDF4Teachers/master/scripts/mergePDF2.bat)

Script MacOSX : [mergePDF.sh](https://raw.githubusercontent.com/themsou/PDF4Teachers/master/scripts/mergePDF.sh)

Script Linux : [mergePDF_gs.sh](https://raw.githubusercontent.com/themsou/PDF4Teachers/master/scripts/mergePDF_gs.sh)


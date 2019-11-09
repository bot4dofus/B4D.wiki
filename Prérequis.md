## Sous GitHub

- Créer un compte GitHub si ce n'est pas déjà fait.
- Fork du projet B4D.

## Sur votre machine
### Installer Eclipse

- Le bot est développé en java et utilise Maven. Il est donc recommandé d'utiliser [Ecplise](https://www.eclipse.org/downloads/) comme IDE.

### Installer le workspace B4D sous Eclipse

- Créer un dossier B4D à l'endroit désiré. Ce dossier contiendra tous les fichiers du projet.
- Créer un nouveau Git Repository dans le dossier du projet java (New > Other > Git > Git Repository).
- Spécifier le dépôt distant en remplissant le nom et l'URI (Pull... > New Remote) puis Finish.
- Télécharger la branche dev en spécifiant 'dev' dans le champs Reference puis finish.
- Installer la branche dev (Branches > Remote Tracking > dev (double clique))
- Importer le projet dans Eclipse (Import > Existing Project Into Workspace)

### Compiler le projet

- Run > Run As > Maven Install

***

Maintenant que tout fonctionne, tu peux commencer à coder et [créer ton premier programme](https://github.com/LucBerge/B4D/wiki/Cr%C3%A9er-un-programme).
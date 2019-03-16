## Lancer un programme
### 1. Sélection du programme
Utiliser les listes déroulantes pour sélectionner un programme :

![](https://www.pixenli.com/image/UlpVQ0Hy)
#### 2. Conditions d'arrêt
Spécifier les conditions d’arrêt du programme :
- Nombre de cycles maximums (-1 pour infini)
- Nombre de dépôts maximums (-1 pour infini)

Les options sont cumulables.

![](https://www.pixenli.com/image/6MTzWeEE)
### 3. Opération de dépôt
Lorsque l'inventaire du joueur est plein, le bot va réaliser un dépôt pour libérer des pods. Il s'agit ici de choisir ce que le bot ferra lors du dépôt. Trois options :
- Vendre un maximum d'items en hôtel de vente
- Déposer la totalité de l'inventaire en banque
- Arrêter le programme (revient à choisir un nombre maximum de dépôt égale à 1)

Les options sont cumulables et seront exécutées chronologiquement.

![](https://www.pixenli.com/image/D3Y8GE9T)
### 4. Lancement
Un simple bouton permet de lancer le programme.

_NB : Si celui-ci n'est pas visible, vous devez d'abord [configurer l'écran](https://github.com/LucBerge/B4D/wiki/Configuration#%C3%89cran) et [ajouter au moins un personnage](https://github.com/LucBerge/B4D/wiki/Configuration#personnages)._

![](https://www.pixenli.com/image/ATUFHZW8)

***

## Programmes
Voici la liste des programmes disponibles :  

_Lieux, Catégorie, Sous-catégorie, Nom : Description_
### Tests
- [Aucun, Test, Test, Test](https://github.com/LucBerge/B4D/blob/master/src/main/java/fr/B4D/programs/Test.java) : Affiche un message simple. Ce programme permet de tester et prendre en main de bot.
### Tutoriels
**API des messages**
- [Aucun, Tutorial, Message API, Tutorial 1](https://github.com/LucBerge/B4D/blob/master/src/main/java/fr/B4D/programs/tutorials/MessageAPI.java) : Affiche le prochain message du chat.
- [Aucun, Tutorial, Message API, Tutorial 2](https://github.com/LucBerge/B4D/blob/master/src/main/java/fr/B4D/programs/tutorials/MessageAPI.java) : Envoi un message privé à un partenaire et répond "ça va ?" à la prochaine réponse.
- [Aucun, Tutorial, Message API, Tutorial 3](https://github.com/LucBerge/B4D/blob/master/src/main/java/fr/B4D/programs/tutorials/MessageAPI.java) : Répond "C'est qui moi ?" aux 3 premiers messages du canal commerce contenants "moi".

**API des échanges**
- [Aucun, Tutorial, Exchange API, Tutorial 1](https://github.com/LucBerge/B4D/blob/master/src/main/java/fr/B4D/programs/tutorials/ExchangeAPI.java) : Attend qu'une personne lance un échange puis attend 100 000 kamas de sa part.

**API des transports**
- [Aucun, Tutorial, Transport API, Tutorial 1](https://github.com/LucBerge/B4D/blob/master/src/main/java/fr/B4D/programs/tutorials/TransportAPI.java) : Se rend en [4, -18] puis en [3, -19].
- [Aucun, Tutorial, Transport API, Tutorial 2](https://github.com/LucBerge/B4D/blob/master/src/main/java/fr/B4D/programs/tutorials/TransportAPI.java) : Se rend au zaap enregistré par le joueur.
### Jeux
- [Astrub, Jeux, Argent, Loto](https://github.com/LucBerge/B4D/blob/master/src/main/java/fr/B4D/programs/Loto.java) : Réalise une loterie avec des joueurs et affiche le pari des joueurs dans un googlesheet.

***

Quelque chose s'est mal passé pendant un programme ? [Signal le !](https://github.com/LucBerge/B4D/wiki/Rapports-d'erreurs)
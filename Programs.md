## Run a program
### 1. Program selection
Use the scollbox to select a program :

![](https://www.pixenli.com/image/UlpVQ0Hy)
#### 2. Stopping rules
Set the stopping conditions for the program :
- Maximum turns number (-1 for infinite)
- Maximum deposits number (-1 for infinite)

The options are cumulative.

![](https://www.pixenli.com/image/6MTzWeEE)
### 3. Deposit operations
When the inventary is full, the bot wil automaticaly empty it. You can here choose three options for a deposit :
- Sell as more items as possible in selling hostels.
- Store the full inventory at the bank.
- Stop the program (equal to a maximum deposits number of 1)

The options are cumulatives and will be executed chronogicaly.

![](https://www.pixenli.com/image/D3Y8GE9T)
### 4. Run
A simple button to start the program.

_NB : If this one is hidden, you first have to [configure the sreen](https://github.com/LucBerge/B4D/wiki/Configure#screen) and [add at least one character](https://github.com/LucBerge/B4D/wiki/Configuration#characters)._

![](https://www.pixenli.com/image/ATUFHZW8)

***

## Programs
Here is a list of all the programs :

_Place, Category, Sub-sategory, Name : Description_
### Tests
- [Aucun, Test, Test, Test](https://github.com/LucBerge/B4D/blob/master/src/main/java/fr/B4D/programs/Test.java) : Display a simple message. This program is used to test and handle the bot.
### Tutorials
**Message API**
- [Aucun, Tutorial, Message API, Tutorial 1](https://github.com/LucBerge/B4D/blob/master/src/main/java/fr/B4D/programs/tutorials/MessageAPI.java) : Display the next chat message.
- [Aucun, Tutorial, Message API, Tutorial 2](https://github.com/LucBerge/B4D/blob/master/src/main/java/fr/B4D/programs/tutorials/MessageAPI.java) : Send a private message to a friend and reply "ça va ?" after the answer.
- [Aucun, Tutorial, Message API, Tutorial 3](https://github.com/LucBerge/B4D/blob/master/src/main/java/fr/B4D/programs/tutorials/MessageAPI.java) : Answer "C'est qui moi ?" to the first 3 business messages containing "moi".

**Exchange API**
- [Aucun, Tutorial, Exchange API, Tutorial 1](https://github.com/LucBerge/B4D/blob/master/src/main/java/fr/B4D/programs/tutorials/ExchangeAPI.java) : Wait for an exchange and wait for 100 000 kamas.

**Transport API**
- [Aucun, Tutorial, Transport API, Tutorial 1](https://github.com/LucBerge/B4D/blob/master/src/main/java/fr/B4D/programs/tutorials/TransportAPI.java) : Go to [4, -18] then to [3, -19].
- [Aucun, Tutorial, Transport API, Tutorial 2](https://github.com/LucBerge/B4D/blob/master/src/main/java/fr/B4D/programs/tutorials/TransportAPI.java) : Go to the player registered zaap.
### Games
- [Astrub, Jeux, Argent, Loto](https://github.com/LucBerge/B4D/blob/master/src/main/java/fr/B4D/programs/Loto.java) : Create a lottery with players and display the bets on a googlesheet.

***

Something been wrong during the program ? [Notify it !](https://github.com/LucBerge/B4D/wiki/Errors)
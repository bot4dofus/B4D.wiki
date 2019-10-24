## Prérequis
Ce bot a été écrit en java ce qui permet de le rendre compatible avec tous les systèmes d'exploitations. Vous devez avoir java 32-bit d'installé sur votre ordinateur.
### Windows
- [Télécharger et installer WinPcap](https://www.winpcap.org/)
- [Télécharger et installer java 32-bit](https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html).

Si vous avez plusieurs version de java installées, il faut modifier la version par défaut :
- [Changer la version par défaut de java](https://java.com/en/download/help/update_runtime_settings.xml).

### Linux
- Ouvrir un terminal
- Taper `sudo apt-get install openjdk-8-jre:i386` pour télécharger et installer java 32-bit.

Si vous avez plusieurs jvm installées, il faut modifier la version par défaut :
- Taper `sudo update-alternatives --config java` et choisissez la version java 32-bit.

## Installation
### Windows
- Télécharger la [dernière version de B4D](https://github.com/LucBerge/B4D/releases).
- Télécharger le fichier `jpcap.dll` et le placer dans le même répertoire que `B4D.jar`.
- Lancer B4D en double cliquant sur B4D.jar

### Linux
- Télécharger la [dernière version de B4D](https://github.com/LucBerge/B4D/releases).
- Télécharger le fichier `libjpcap.so` et le placer dans le même répertoire que `B4D.jar`.
- Ouvrir un terminal dans le répertoire `B4D.jar`.
- Donner les droits d'exécution `sudo chmod +x B4D.jar`
- Télécharger la librairie libstdc++2.10 `sudo wget http://archive.debian.org/debian/pool/main/g/gcc-2.95/libstdc++2.10-glibc2.2_2.95.4-27_i386.deb`
- Installer la librairie `sudo dpkg -i libstdc++2.10-glibc2.2_2.95.4-27_i386.deb`
- Lancer B4D `sudo java -Djava.library.path="." -jar B4D.jar`.

### Mac
_Non compatible pour l'instant_

**Rien ne se passe en lançant B4D ?**

- Ouvrir un terminal de commandes.
- Taper `java -version`
- Si la réponse contient `Java HotSpot(TM) 64-Bit`, merci d'installer java 32-bit et de vous référer à [l'issue #5](https://github.com/LucBerge/B4D/issues/5)

***

Encore une dernière petite étape avant de pouvoir utiliser le bot. Il faut le [configurer](https://github.com/LucBerge/B4D/wiki/Configurer).
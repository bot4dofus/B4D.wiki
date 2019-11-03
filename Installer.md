## Prérequis
### Windows
- [Télécharger et installer WinPcap](https://www.winpcap.org/)
- [Télécharger et installer Java](https://www.java.com)

### Linux
- Télécharger et installer libpcap `sudo apt-get install libpcap-dev`
- [Télécharger et installer Java](https://www.java.com)

### Mac
_Si vous êtes détenteur d'un mac, vous pouvez [nous aider](https://github.com/LucBerge/B4D/issues)._

## Installation
### Windows
- Télécharger la [dernière version de B4D](https://github.com/LucBerge/B4D/releases)
- Lancer B4D en double cliquant sur `B4D-yyyy.MM.dd.jar`

### Linux
- Télécharger la [dernière version de B4D](https://github.com/LucBerge/B4D/releases)
- Télécharger le fichier `libjpcap.so` et le placer dans le même répertoire que `B4D.jar`
- Ouvrir un terminal dans le répertoire `B4D.jar`
- Donner les droits d'exécution `sudo chmod +x B4D.jar`
- Télécharger la librairie libstdc++2.10 `sudo wget http://archive.debian.org/debian/pool/main/g/gcc-2.95/libstdc++2.10-glibc2.2_2.95.4-27_i386.deb`
- Installer la librairie `sudo dpkg -i libstdc++2.10-glibc2.2_2.95.4-27_i386.deb`
- Lancer B4D `sudo java -Djava.library.path="." -jar B4D.jar`

### Mac
_Si vous êtes détenteur d'un mac, vous pouvez [nous aider](https://github.com/LucBerge/B4D/issues)._

***

Encore une dernière petite étape avant de pouvoir utiliser le bot. Il faut le [configurer](https://github.com/LucBerge/B4D/wiki/Configurer).
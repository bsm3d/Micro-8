# Micro-8 Studio : mode d'emploi

Micro-8 Studio est un programme Windows qui sert à écrire des jeux et des programmes pour la console Micro-8. Il contient un éditeur de code pour le langage Lofi, un émulateur avec un débogueur, et un éditeur pour chaque type de fichier qu'un programme charge : sprites, tuiles, cartes, images, sons, musique et écrans de texte.

Studio a été écrit pour le Micro-8, mais plusieurs de ses outils servent aussi à d'autres projets. L'éditeur de sprites, l'éditeur de cartes de tuiles, l'éditeur de wave et le tracker exportent vers des formats courants (planches PNG avec atlas JSON, cartes Tiled, en-têtes C, WAV et MIDI), et l'éditeur de code ouvre aussi les fichiers Python, C et C++.

Ce manuel comporte trois parties :

- La prise en main (chapitres 1 à 4) présente l'installation, la fenêtre principale, un premier programme et les bases du langage Lofi.
- Le tutoriel (chapitre 5) construit un jeu complet, DUNGEON HUNT, le teste et le copie sur la carte.
- La référence (chapitres 6 à 11 et annexes) décrit chaque partie de Studio en détail, avec les raccourcis, les formats de fichiers et une liste de dépannage.

Le Micro-8 et Lofi ont été créés par Franck Sauer. Le matériel, les commandes et l'API Lofi sont décrits dans son *Micro-8 User's Manual*, que Studio ouvre avec `F1`. Ce manuel-ci ne traite que de Studio.

Studio contient un AI Assistant. Il répond aux questions à partir du manuel du Micro-8, et il peut aussi travailler dans Studio : lire le code, écrire, composer, dessiner et lancer le programme.

Studio n'a ni télémétrie, ni compte, ni vérification de mise à jour. Il n'envoie rien sur vous ni sur votre travail, à une exception près : un service d'IA en ligne, si vous en choisissez un dans l'assistant. Le seul service en ligne proposé est Anthropic. Avec lui, chaque question envoie :

- la question,
- les sections du manuel trouvées pour elle,
- les derniers messages de la conversation (20 au plus),
- le code du fichier ouvert dans l'éditeur.

Quand la case *Studio* est cochée, ce qui est le réglage par défaut, l'assistant envoie aussi ce qu'il lit dans Studio : le code, le projet du tracker, les sprites, la carte de tuiles et la liste des onglets ouverts avec leurs dossiers. Quand la case *Web* est cochée, par défaut elle aussi, le service peut chercher sur le web.

L'assistant demande avant d'écrire quoi que ce soit dans Studio, et vous répondez Allow ou Deny dans le chat. Il ne demande pas avant de lire. Décocher *Studio* et *Web* limite l'envoi aux quatre éléments de la liste ci-dessus. Avec un modèle de votre ordinateur (llama.cpp), rien ne quitte l'ordinateur.

Pour en savoir plus sur le Micro-8, suivre son développement ou en acheter un, rendez-vous sur le site de Franck Sauer : [www.micro-8.com](https://www.micro-8.com).

## Sommaire

- [Sommaire](#sommaire)
- [1. Aperçu](#1-apercu)
- [2. Visite de la fenêtre](#2-visite-de-la-fenetre)
- [3. Votre premier programme](#3-votre-premier-programme)
- [4. Lofi en dix minutes](#4-lofi-en-dix-minutes)
- [5. Tutoriel : DUNGEON HUNT](#5-tutoriel-dungeon-hunt)
  - [5.1. Étape 1 : créer le projet](#51-etape-1-creer-le-projet)
  - [5.2. Étape 2 : les sprites](#52-etape-2-les-sprites)
  - [5.3. Étape 3 : le donjon et ses calques](#53-etape-3-le-donjon-et-ses-calques)
  - [5.4. Étape 4 : charger les assets et marcher](#54-etape-4-charger-les-assets-et-marcher)
  - [5.5. Étape 5 : coffres, pommes et santé](#55-etape-5-coffres-pommes-et-sante)
  - [5.6. Étape 6 : haches, fantômes et générateurs](#56-etape-6-haches-fantomes-et-generateurs)
  - [5.7. Étape 7 : écran de titre, musique et sons](#57-etape-7-ecran-de-titre-musique-et-sons)
  - [5.8. Étape 8 : déboguer et mesurer](#58-etape-8-deboguer-et-mesurer)
  - [5.9. Étape 9 : vérifier, exporter, et lancer sur la machine](#59-etape-9-verifier-exporter-et-lancer-sur-la-machine)
  - [5.10. Et ensuite](#510-et-ensuite)
- [6. Éditeur](#6-editeur)
- [7. Exécution et débogage](#7-execution-et-debogage)
- [8. Convertisseur d'images](#8-convertisseur-dimages)
- [9. Éditeurs d'assets](#9-editeurs-dassets)
  - [9.1. Sprite editor](#91-sprite-editor)
  - [9.2. Tile / map editor](#92-tile-map-editor)
  - [9.3. Bitmap editor](#93-bitmap-editor)
  - [9.4. Sound editor](#94-sound-editor)
  - [9.5. Wave editor](#95-wave-editor)
  - [9.6. Tracker](#96-tracker)
  - [9.7. Screen designer](#97-screen-designer)
  - [9.8. Bibliothèque Micro-8](#98-bibliotheque-micro-8)
  - [9.9. Projets](#99-projets)
  - [9.10. Transfert avec la machine (MIDI)](#910-transfert-avec-la-machine-midi)
  - [9.11. Table d'entités](#911-table-dentites)
- [10. Petites fenêtres](#10-petites-fenetres)
- [11. Limites connues](#11-limites-connues)
- [Annexe A. Raccourcis clavier](#annexe-a-raccourcis-clavier)
- [Annexe B. Formats de fichiers](#annexe-b-formats-de-fichiers)
- [Annexe C. Dépannage](#annexe-c-depannage)

---

## 1. Aperçu

Studio réunit cinq choses dans une seule fenêtre :

- Un éditeur qui vérifie le programme pendant la frappe. Les erreurs sont soulignées, et les règles sont celles du compilateur de la console.
- Un émulateur du Micro-8 avec un débogueur : points d'arrêt, pas à pas, variables, mémoire et registres matériels.
- Des éditeurs d'assets qui correspondent aux outils de la carte SD de la console, plus un tracker et un éditeur de wave. Ils lisent et écrivent les mêmes fichiers que la console : un fichier enregistré dans Studio s'ouvre sur la machine, et un fichier de la machine s'ouvre dans Studio.
- Des projets, qui gardent un programme et ses fichiers ensemble, les vérifient, puis les copient sur une carte ou les envoient à la machine.
- Des exports et des imports pour d'autres machines et moteurs, listés ci-dessous.

| Quoi | Formats | Section |
|---|---|---|
| Sprites | planche PNG avec son atlas | §9.1 |
| Cartes | texte, CSV, JSON Tiled, C | §9.2 |
| Musique | WAV, MIDI, VGM, événements de notes, avec un guide pour porter un morceau vers un autre système | §9.6 |
| Images | PNG, GIF, ICO, Amiga IFF, et fichiers C64, ZX Spectrum, NES, SNES et Mega Drive | §8, §9.3 |
| Imports | planches de sprites et cartes d'Aseprite, Unity, Godot et Tiled | §9.1, §9.2 |

L'éditeur de code colore aussi les fichiers Python, C, C++, assembleur et JSON (§6).

Pour installer la version portable, décompressez-la n'importe où, sur un disque ou une clé USB, puis lancez `Micro8Studio.exe`. L'installeur copie les mêmes fichiers dans Program Files ou dans le dossier de votre choix. Le dossier contient `Examples\`, où se trouvent le mode d'emploi du Micro-8 et `OS\`, la carte SD par défaut. La version portable range ses réglages dans `data\`, à côté de l'`.exe` : le dossier se copie tel quel sur un autre PC. La version installée range ses réglages dans `%APPDATA%\BSM\Micro8Studio` et votre carte dans le dossier Datas : une mise à jour du programme n'écrase donc jamais vos programmes. Studio n'écrit rien dans le registre.

**Configuration requise.** Windows 10 ou Windows 11, 64 bits. Un processeur 64 bits avec AVX2 et FMA3 (Intel Core de 4e génération ou plus récent, AMD Ryzen). Sur un processeur plus ancien, Studio ouvre une fenêtre qui indique ce qu'il faut, puis se ferme.

Le Micro-8 garde ses fichiers sur une carte SD. Dans Studio, un dossier tient lieu de carte. On l'appelle la racine. Dans la version portable, c'est `Examples\OS`, à côté de l'application. Dans la version installée, c'est `Micro8Studio\OS` dans le dossier Datas, rempli avec les exemples au premier démarrage. Chaque fichier qu'un programme ouvre (`import`, `export`, `fOpen`…) est cherché dans ce dossier, comme il le serait sur la carte. Pour utiliser un autre dossier, par exemple une copie de votre propre carte, cliquez sur `Root...` dans le panneau Files. Les noms de fichiers suivent les règles FAT de la carte : 8 caractères et une extension de 3 lettres, comme `HUNT.SRC` ou `LEVEL1.LVL`.

Studio cible l'OS 0.9 du Micro-8. La version est affichée dans la barre d'état et dans About. L'analyseur, l'émulateur et l'estimation de taille suivent les règles de ce firmware, trouvées en compilant des programmes sur la console.

Le thème se règle dans View > Dark / Light Theme ou dans Preferences. La langue de l'interface, anglais ou français, se règle dans Preferences et change après un redémarrage. Au lancement, Studio affiche un écran de démarrage avec ses étapes de chargement. Lancez-le avec `--no-splash` pour ne pas l'afficher.

**Le dossier Datas.** Il contient ce que vous créez, pour toutes mes applications. C'est le dossier donné par la variable `BSM_DATAS`, sinon celui écrit dans `%APPDATA%\BSM\datas.json` (`{"root": "E:\\Datas"}`), sinon `D:\Datas`. Quand son disque n'est pas là, Studio travaille dans `%APPDATA%\BSM\Datas` et, si votre carte était sur ce disque, le dit une fois dans le panneau Output. Un PC sans disque `D:` n'a rien à régler : la carte reste dans `%APPDATA%\BSM\Datas`. Quand le disque revient, le démarrage suivant y recopie vos fichiers. Rien n'est écrasé : un fichier différent de celui de la carte va dans un dossier `Saved without the disk`, à côté de la carte. Une nouvelle version ajoute ses nouveaux exemples à la carte et laisse tels quels les fichiers déjà là. Le désinstalleur ne supprime jamais le dossier Datas.

## 2. Visite de la fenêtre

![Studio : le panneau Files avec le projet du tutoriel, l'éditeur de code, et l'écran Micro-8 qui montre le titre du jeu](img/t_studio_running.png)

La fenêtre comporte sept zones :

- La barre de menus compte six menus : `File`, `Edit`, `View`, `Run`, `Tools` et `Help`. `File` crée, ouvre et enregistre les fichiers, liste les fichiers récents et les exemples, et contient **New Asset** (une entrée par éditeur) et **Project**. `Edit` contient les commandes d'édition, la recherche, le renommage, la mise en forme, **Insert Micro-8 Library** et les préférences. `View` affiche ou masque chaque panneau et règle le thème et le zoom. `Tools` ouvre les éditeurs, le convertisseur d'images, les options de son et le transfert vers la machine.
- La barre d'outils contient, de gauche à droite : nouveau, ouvrir et enregistrer, puis exécuter, pause, continuer, arrêter et relancer, puis pas à pas sur, dans et hors, puis point d'arrêt et vérifier le programme. Le **Image Converter** et les sept éditeurs viennent en dernier : screen designer, sprites, tiles, bitmap, sound, wave et tracker. Survolez une icône pour voir son nom et son raccourci.
- La zone d'édition, au milieu, a un onglet par fichier. Les fichiers de code et les fichiers d'assets partagent les mêmes onglets : un programme, ses sprites et sa carte peuvent être ouverts en même temps. Cliquez sur un onglet pour l'afficher. Double-cliquez dans la zone vide pour ouvrir un fichier.
- L'écran Micro-8, à droite, est l'affichage émulé de 800 x 480. Appuyez sur `F5` pour y exécuter le programme. Cliquez une fois sur l'écran pour lui donner le clavier. Les flèches, `Z` et `X` (boutons A et B), `Enter` (Start) et `Tab` (Select) servent alors de manette.
- Les panneaux de gauche sont des onglets en bas de la colonne de gauche. **Files** montre la carte sous forme d'arbre : un double clic ouvre un fichier dans l'éditeur de son type, et un clic droit crée un dossier. **Assets** liste tous les fichiers qu'utilise le programme au premier plan, ou le projet ouvert. Les fichiers sont groupés par genre, chacun avec une description de son contenu et une petite image (§9.9). **Outline** liste les fonctions et les variables du programme. Les autres onglets sont **Search**, **API**, qui liste chaque fonction de la machine avec sa signature, et l'**AI Assistant**.
- Les panneaux du bas sont **Problems**, **Output**, **Variables**, **Watch**, **Breakpoints**, **Memory**, **Memory Map** et **Hardware**. Problems liste les erreurs et les avertissements, et un clic sur l'un d'eux mène à sa ligne. Output affiche les messages du programme et de Studio. Variables, Watch et Breakpoints appartiennent au débogueur. Memory est un dump hexadécimal. Memory Map montre ce que le programme occupe en code, en données et en mémoire externe. Hardware montre les calques, le défilement, les palettes, les sprites et les registres du synthé.
- La barre d'état affiche l'état (`Ready`, `Running` ou `Paused`), la taille du fichier source, les problèmes, la position du curseur et le firmware. La taille devient rouge au-delà de la limite de l'éditeur de texte de la machine, 8 Ko par défaut. Un programme plus gros se compile quand même.

`View > Focus Mode` (`Ctrl+Shift+M`) masque tous les panneaux quand il faut de la place. Un panneau peut être détaché de la fenêtre, ou posé sur un autre écran, puis remis en place.

L'AI Assistant fonctionne avec deux fournisseurs : Anthropic, ou un modèle de votre ordinateur avec **llama.cpp**. Anthropic demande une clé d'API, que Studio garde dans ses réglages.

Pour utiliser llama.cpp, choisissez *llama.cpp (local)* et posez votre question. Studio cherche `llama-server` et un modèle sur votre ordinateur et démarre le serveur à la première question ; une jauge montre où il en est, et la question part quand le serveur est prêt. **Server...** montre ce qui a été trouvé et permet de le changer :

1. Le programme, `llama-server` : celui que vous choisissez avec *Browse*, sinon celui du PATH, sinon celui installé dans un dossier `llama...` de vos disques.
2. Un fichier modèle (`.gguf`) : celui que vous choisissez, sinon un de ceux de `Llama/models` dans votre dossier de données ou du dossier de LM Studio, d’abord un modèle fait pour le code.
3. Réglez ce que vous voulez : le contexte (`-c`), les slots (`-np`), les couches GPU (`-ngl`), la flash attention, les outils (`--jinja`), la réflexion coupée, et d'autres arguments. La ligne de commande qui sera lancée est affichée sous les réglages.
4. *Start* le démarre tout de suite. La sortie du serveur s'affiche dans la fenêtre.

Le serveur s'arrête quand vous appuyez sur *Stop* ou quand vous quittez Studio. Décochez *Start the server when I ask the assistant a question* pour ne le démarrer qu'à la main. Les cartes graphiques interdites dans `%APPDATA%\BSM\gpu.json` sont cachées au serveur. Studio ne démarre un serveur que sur cet ordinateur, à l'adresse `http://127.0.0.1:8080` par défaut. Un serveur que vous avez lancé à la main à cette adresse est utilisé, et Studio ne l'arrête jamais. Un contexte de 16384 est un bon début : plus il est grand, plus Studio joint de pages du manuel à chaque question. Avec llama.cpp, rien ne quitte l'ordinateur, et il n'y a pas de recherche web.

![La fenêtre du serveur llama.cpp : le programme, le modèle, le contexte, les couches GPU, la commande qui sera lancée et la sortie du serveur](img/10_llama_server.png)

## 3. Votre premier programme

Choisissez `File > New` (`Ctrl+N`) pour ouvrir un onglet vide, et tapez :

```c
// hello
print("Hello, Micro-8!");
```

Appuyez sur `F5`. Le texte apparaît sur l'écran Micro-8. Un programme Lofi est une liste d'instructions exécutées depuis le haut. Vous n'avez pas à écrire de fonction `main`, même si beaucoup de programmes en ont une par habitude. Une instruction finit par `;`, et `//` commence un commentaire.

Remplacez maintenant le programme par une boucle :

```c
// five lines
for(int i=1;i<=5;i++) print("Line ",i,"␍");
```

`␍` représente le caractère de contrôle « nouvelle ligne » (code 13), auquel `print` obéit. Il ne se tape pas au clavier. Insérez-le avec `Edit > Insert Control Glyph > New line`. Studio affiche ces caractères sous forme de glyphes, et le fichier est enregistré avec les mêmes octets.

Le programme suivant déplace quelque chose à l'écran. Les sprites sont de petites images que le matériel dessine pour vous. Une image de sprite fait 24 x 21 pixels de 4 bits, soit 256 octets. Ce programme fabrique un carré blanc et le déplace avec les flèches. Il ne charge aucun fichier, vous pouvez donc le taper tel quel :

```c
// a sprite you move
nat gfxModes=0x2F00;
poke(gfxModes,peek(gfxModes)|0b00000100);       // sprites on
memSet(0x3000+256,252,0x22,0x20);               // image number 1 of the sprite set: all pixels colour 2 (white)
sprPal(0,0);                                    // sprite 0 uses palette A
sprRef(0,1);                                    // and shows image 1
int x=400;
int y=240;
while(_keyDwn!=12) {                             // until ESC
	if((_padLft&0b01000000)!=0) x-=2;            // left
	if((_padLft&0b10000000)!=0) x+=2;            // right
	if((_padLft&0b00010000)!=0) y-=2;            // up
	if((_padLft&0b00100000)!=0) y+=2;            // down
	sprPos(0,x,y);
	vSync();                                     // wait for the screen to be drawn
	sprUpdt();                                   // show the sprites where they now are
}
```

Lancez-le avec `F5`, cliquez sur l'écran, déplacez le carré avec les flèches, puis appuyez sur `Esc` pour arrêter. Le programme utilise trois choses que l'on retrouve dans tous les jeux :

- `peek` et `poke` lisent et écrivent la mémoire et les registres de la machine. Le registre `0x2F00` décide des calques affichés.
- `_padLft` contient les huit boutons de la manette sous forme de bits : Right 128, Left 64, Down 32, Up 16, Start 8, Select 4, B 2, A 1. Studio associe le clavier à la manette (flèches, `Z`, `X`, `Enter`, `Tab`).
- `sprPos` ne fait que noter la position. `sprUpdt` la recopie dans le matériel une fois l'image finie, et `vSync` attend ce moment. Toute boucle de jeu sur le Micro-8 suit le même ordre : lire la manette, déplacer, attendre l'image, afficher les sprites.

Pour arrêter un programme, appuyez sur `Shift+F5`. Pour le relancer, appuyez sur `Ctrl+Shift+F5`. Studio trouve aussi les erreurs avant l'exécution. Tapez `prnt("x");` et la ligne est soulignée aussitôt. Le panneau **Problems** en donne la raison, et `F5` ne lance pas le programme tant que l'erreur n'est pas corrigée. La machine le refuserait aussi.

Pour enregistrer, appuyez sur `Ctrl+S`. Studio demande un nom sur la carte : 8 lettres au plus, puis `.SRC`. Le fichier est enregistré comme vous l'avez tapé, avec ses tabulations et ses fins de ligne, et l'éditeur de la machine l'ouvre sans rien changer.

## 4. Lofi en dix minutes

Lofi est un petit langage proche du C. Tout ce chapitre s'exécute dans Studio et sur la machine. La description complète se trouve au chapitre 6 du *Micro-8 User's Manual*. Ce chapitre présente ce qu'il faut savoir pour le chapitre 5.

### 4.1. Variables et types

```c
byte lives=3;            // 0 to 255
nat address=0x1200;      // 0 to 65535, made for addresses
int score=-120;          // -32768 to 32767
real speed=1.5;          // half-precision float: slow and imprecise, keep it for tables
bool alive=true;
text name="BSM";
```

Les entiers font 16 bits. `int a=200; int b=a*200;` ne donne pas 40000. Le résultat boucle sur -25536, et aucune erreur n'est signalée. Un produit doit rester sous 32767 : réduisez les valeurs (`>>7` plutôt que `/128`) ou gardez-les petites. C'est la surprise la plus fréquente sur cette machine, et la raison pour laquelle le jeu du tutoriel garde des nombres petits.

Une valeur d'un autre type demande un cast, comme dans `byte b=(byte)(x+3);`. Le compilateur refuse un `int` là où un `byte` est attendu. C'est pourquoi le tutoriel écrit `sprPos((byte)(3+i),x,y)`.

### 4.2. Opérateurs

```c
int a=7;
int b=a*3+1;             // + - * / %
bool big=(a>5)&&(b!=0);  // == != < > <= >=  and  && || !
int bits=a&0b0101;       // & | ^ ~ on bits (binary and hex literals: 0b0101, 0xFF)
int up=a<<2;             // shifts: by a byte, never by an int
a+=2;                    // also -= *= /= and a++ a--
print(b," ",big," ",bits,"␍");
```

### 4.3. Choix et boucles

```c
int n=0;
while(n<10) {            // while and for, with break and continue
	n++;
	if(n==3) continue;   // skip the rest of this turn
	if(n>6) break;       // leave the loop
	print(n," ");
}
if(n>6) print("stopped","␍"); else print("never","␍");
```

### 4.4. Fonctions

Une fonction doit être écrite avant la ligne qui l'appelle, parce que Lofi compile en une passe. `void` signifie que la fonction ne renvoie rien.

```c
int square(int v) {
	return v*v;
}
void show(text label,int value) {
	print(label,": ",value,"␍");
}
show("seven squared",square(7));
```

Les fonctions ne s'imbriquent pas. Elles peuvent s'appeler entre elles et s'appeler elles-mêmes. La profondeur d'appel est limitée à 64.

### 4.5. Tableaux et types à vous

```c
int table[5]={10,20,30,40,50};    // a size is a constant; the first index is 0
table[2]=99;                      // there is no bounds check: stay inside
int total=0;
for(int i=0;i<5;i++) total+=table[i];
print(total,"␍");

type pt { int x; int y; };        // a group of values
pt p={4,7};
p.x+=1;
print(p.x,",",p.y,"␍");
```

Un programme se sert de tableaux de `byte` pour garder une carte, un écran ou les octets d'un fichier. Le tutoriel lit son niveau dans
`byte level[379];` et lit une cellule avec `level[4+row*25+column]`.

### 4.6. Parler à la machine

Presque tout ce que fait le matériel s'atteint par quelques appels et quelques adresses :

| Vous voulez | Utilisez |
|---|---|
| écrire du texte | `print(...)`, `curPos(x,y)` ; l'écran de texte fait 80 x 40 caractères à `0x1200` (glyphes) et `0x1E80` (couleurs) |
| lire la manette, le clavier, la souris | `_padLft`, `_padRght`, `_keyDwn`, `_mouseX`, `_mouseY`, `_mouse` |
| dessiner des sprites | `sprRef`, `sprPos`, `sprFlip`, `sprPal`, `sprPrio`, puis `sprUpdt` |
| tester une collision | `isSprSpr`, `isSprBox`, `isSprPoint`, `isSprTile`, `sprOther` |
| afficher des tuiles | une carte dans le tampon de tuiles (`areaCpy`), les registres de défilement `0x2F01`, `0x2F02` |
| allumer des calques | registre `0x2F00` (bit 4 texte, 3 tuiles, 2 sprites, 0 bitmap) |
| attendre l'image suivante | `vSync()` |
| jouer du son | `ymVoice` et `ymNoteOn` (six voix FM), `synVoice` et `synNoteOn` (le synthé numérique) |
| lire un fichier | `import(file, address, size)` et la famille `fOpen` |
| mesurer le temps | `_time` (secondes), `clkSet()` et `_mSec` (millisecondes, revient à 0 après environ 4,4 s) |

Le panneau **API** liste chaque fonction avec sa signature, et `F1` ouvre le manuel de la machine. Pendant la frappe, la complétion (`Ctrl+Space`) et les indices de paramètres affichent les signatures.

Deux faits sont utiles avant le tutoriel :

- Un sprite caché se trouve en (0,0), et tous les sprites en (0,0) se chevauchent. Un test de collision entre deux sprites cachés est donc vrai. Le jeu du tutoriel rencontre ce bug et le traite.
- `print` repeint les couleurs des cellules qu'il écrit, en noir sur transparent par défaut. Pour obtenir un texte blanc, réglez le tampon de couleurs après l'impression, comme le fait le tutoriel.

## 5. Tutoriel : DUNGEON HUNT

Ce chapitre construit un jeu complet à partir d'un dossier vide. **DUNGEON HUNT** est un donjon d'arcade en vue de dessus, dans le style des classiques des années 1980. Un guerrier casqué de cornes parcourt un donjon, lance des haches dans la direction où il regarde, ouvre des coffres et mange des pommes pour rester en vie. Il doit détruire les générateurs, des tas d'ossements qui envoient des fantômes à sa poursuite, avant que les fantômes soient trop nombreux.

![DUNGEON HUNT : le guerrier, un fantôme, deux générateurs, des coffres et des pommes](img/t_game_play.png)

Vous allez utiliser chaque partie de Studio : les projets, l'éditeur de sprites, l'éditeur de tuiles et de cartes avec ses calques, l'éditeur de code et son analyseur, le screen designer, le tracker, le débogueur et le transfert vers la carte. Comptez environ deux heures, ou moins si vous ouvrez les fichiers terminés au lieu de les dessiner.

Voici les règles du jeu. Les flèches déplacent le guerrier, `Z` (bouton A) lance une hache, `Enter` démarre la partie et `Esc` quitte. La santé commence à 99 et baisse d'un point par seconde. Une pomme en rend 30, et la santé ne dépasse jamais 99. Un fantôme qui touche le guerrier lui retire 10 points de santé et disparaît. Une hache tue un fantôme (10 points), trois haches détruisent un générateur (100 points), et chaque coffre vaut 50 points. Vous gagnez en ouvrant les 8 coffres, et vous perdez quand la santé tombe à 0.

Le jeu se compose d'un programme et de six sortes de fichiers, chacun fait avec son propre éditeur :

| Fichier | Fait avec | Contient |
|---|---|---|
| `HUNT.SRC` | l'éditeur de code | le programme |
| `HUNT.SPR` (+ `.PLA`, `.PLB`) | éditeur de sprites | 11 images de sprites, leurs boîtes de collision, les palettes |
| `HUNT.TLS` (+ `.PAL`) | éditeur de tuiles | 4 tuiles de 16 x 16 pixels, et leur palette |
| `HUNT.LVL` | éditeur de tuiles | la carte de 25 x 15 : un numéro de tuile par cellule |
| `HUNT.LAY` | éditeur de tuiles (calques) | les 8 calques de la carte : ce qui est solide, où sont les coffres, les générateurs et les pommes |
| `HUNT.SCR` | screen designer | l'écran de titre |
| `HUNT.M8S` | tracker | la musique |
| `HUNT.M8P` | Studio | le projet : la liste de tout ce qui précède |

Il y a deux façons de suivre ce chapitre. Vous pouvez construire le jeu dans votre propre dossier, en dessinant les assets et en tapant le code. Vous pouvez aussi le lire dans le projet terminé livré avec Studio, dans le dossier `TUTORIAL` de la carte. Ouvrez-le avec `File > Project > Open Project...` et choisissez `TUTORIAL\HUNT.M8P`. Ce dossier contient tous les fichiers, plus trois points de reprise : `HUNT1.SRC`, `HUNT2.SRC` et `HUNT3.SRC` sont le programme complet à la fin des étapes 4, 5 et 6. Si une étape ne marche pas, ouvrez son point de reprise et comparez. Un test automatique joue les quatre programmes du début à la fin et vérifie les règles ci-dessus.

| Étape | Ce que vous faites | Résultat |
|---|---|---|
| 1 | créer le projet | un programme vide qui s'exécute |
| 2 | dessiner les sprites | `HUNT.SPR` |
| 3 | construire le donjon et ses calques | `HUNT.TLS`, `HUNT.LVL`, `HUNT.LAY` |
| 4 | charger les assets, marcher, ne jamais traverser un mur | `HUNT1.SRC` |
| 5 | coffres, pommes, santé, victoire et défaite | `HUNT2.SRC` |
| 6 | haches, fantômes, générateurs | `HUNT3.SRC` |
| 7 | écran de titre, musique, sons | `HUNT.SRC`, `HUNT.SCR`, `HUNT.M8S` |
| 8 | déboguer et mesurer | ce que la machine fera du jeu |
| 9 | vérifier, exporter, lancer sur la machine | un jeu sur la carte |

### 5.1. Étape 1 : créer le projet

Un projet est un dossier de la carte qui contient un programme et ses assets. Un petit fichier manifeste, `NOM.M8P`, le décrit.

1. Dans le panneau **Files**, faites un clic droit sur la racine et choisissez **New folder...**. Nommez le dossier `MYHUNT` (8 caractères au plus).
2. Choisissez `File > Project > New Project...`, sélectionnez ce dossier, et entrez le nom `HUNT` (1 à 8 lettres, chiffres ou `_`).
3. Studio écrit `HUNT.M8P` et `HUNT.SRC`, et ouvre le programme :

```c
// HUNT
// Micro-8 Studio project: the assets live next to this file on the SD card.

void main()
{
	print("HUNT␍");
}

main();
```

Appuyez sur `F5`. L'écran affiche `HUNT`.

![Le projet ouvert dans Studio : le panneau Files liste les fichiers du projet, à côté de l'écran Micro-8](img/t_studio_project.png)

Désormais, `Ctrl+S` enregistre le fichier courant, et `File > Project > Save Project` (`Ctrl+Alt+Shift+S`) enregistre tous les fichiers ouverts et le manifeste. Un fichier que vous créez dans le dossier du projet rejoint le projet de lui-même. Vous pouvez aussi en ajouter un avec **Add Current File to Project**.

> Si vous voulez seulement lire le jeu terminé, passez le dessin et la frappe : ouvrez `TUTORIAL\HUNT.M8P` et continuez à l'étape 4.

### 5.2. Étape 2 : les sprites

Un sprite matériel est une image de 24 x 21 pixels à 4 bits par pixel, ce qui donne 16 couleurs, dont la première est transparente. La machine affiche jusqu'à 32 sprites à la fois. Choisissez `File > New Asset > New Sprite set` pour ouvrir l'éditeur de sprites :

![L'éditeur de sprites : le guerrier, la liste des sprites, la palette et la boîte de collision](img/t_sprites.png)

- La liste de gauche contient les images. Le bouton **+** ajoute une image, et les autres boutons la dupliquent, la suppriment ou la déplacent. Le canevas montre l'image sélectionnée, avec la palette au-dessus (l'indice 0 est transparent). Les outils sont le crayon, la ligne, le rectangle, l'ovale, le remplissage et la pipette. `Alt` plus une flèche décale les pixels. Une grille et un onion skin sont là pour aider.
- La boîte de collision est le cadre magenta, réglé par les quatre champs *x1 y1 x2 y2*. C'est le rectangle que le matériel utilise dans `isSprSpr`, `isSprBox` et les autres tests de collision. Elle est enregistrée dans les 4 derniers octets de l'image. Les boutons **fit** la réduisent aux pixels opaques.
- `Ctrl+S` demande un nom. Entrez `HUNT.SPR`. Studio écrit aussi les deux palettes, `HUNT.PLA` (palette A) et `HUNT.PLB`.

Dessinez ces 11 images dans cet ordre, et donnez à chacune la boîte indiquée. Le programme compte sur ces nombres.

| # | Image | Boîte x1 y1 x2 y2 | Sert à |
|---|---|---|---|
| 0, 1 | le guerrier, deux images de marche | 6 5 17 16 | le joueur |
| 2, 3 | une hache, deux images qui tournent | 8 6 15 15 | une hache lancée |
| 4, 5 | un fantôme, deux images | 6 5 17 16 | les ennemis |
| 6, 7 | un tas d'ossements, yeux éteints puis rougeoyants | 4 3 19 18 | un générateur de fantômes |
| 8, 9 | un coffre, simple puis scintillant | 6 6 17 15 | le trésor |
| 10 | une pomme | 6 6 17 15 | la nourriture |

![Les deux images du générateur, et sa boîte](img/t_sprites_generator.png)

Deux habitudes simplifient la suite du chapitre. D'abord, dessinez chaque image centrée dans son canevas de 24 x 21, et centrez aussi sa boîte. Chaque boîte ci-dessus a `x1 + x2 = 23` et `y1 + y2 = 21`, et une seule formule place alors n'importe quel sprite sur une cellule de la carte. Ensuite, donnez la même boîte au guerrier et au fantôme. Les tests de murs servent alors aux deux.

La palette est celle par défaut de la machine (indice 1 noir, 2 blanc, 9 vert vif, B jaune, C orange, D rouge, E rouge sombre, F gris sombre...), celle avec laquelle tout programme démarre. Le projet terminé la garde. Le programme charge quand même `HUNT.PLA` et `HUNT.PAL`. De cette façon, il suffit de changer une couleur dans un éditeur pour la changer dans le jeu.

### 5.3. Étape 3 : le donjon et ses calques

Choisissez `File > New Asset > New Tile map` pour ouvrir l'éditeur de tuiles et de cartes. Une tuile fait 16 x 16 pixels à 4 bits par pixel. Une carte est une grille de numéros de tuiles, et l'écran montre 25 x 15 tuiles.

![L'éditeur de cartes : les 4 tuiles, le donjon, les outils de calques](img/t_map_tiles.png)

Commencez par les tuiles. Utilisez **+** pour faire quatre tuiles et dessinez-les :

- `0` est le sol de pierre, gris sombre avec des joints et des points sombres.
- `1` est le mur, en briques rouge sombre avec un mortier noir et un bord plus clair.
- `2` est le sol fissuré.
- `3` est un pilier, un bloc bleu.

La palette sous le canevas est celle des tuiles. Celle par défaut convient.

Peignez ensuite la carte. Réglez la largeur à 25 et la hauteur à 15, et cochez **Frame 25x15** pour voir le bord de l'écran. Choisissez une tuile dans la liste et peignez avec l'outil de carte. Le bouton gauche peint la tuile, et le bouton droit peint la tuile 0. Recopiez le plan ci-dessous. `#` est la tuile 1 et `o` la tuile 3. Toute autre cellule est du sol : la tuile 0, ou la tuile 2 par endroits pour les fissures. `c`, `g` et `f` sont des cellules de sol qui reçoivent une marque de calque dans la partie suivante.

```text
#########################
#...........#...........#
#.c..#####..#..#####..c.#
#....#...........#......#
#g...#..o.....o..#..c..g#
#.c..#...........#......#
#.......#######.........#
#...........#...........#
#.c.........#.......c...#
#....####...#...####....#
#....#..........#.......#
#..c.#...o.o....#...c...#
#...f#..........#.f.....#
#.......................#
#########################
```

Une carte peut porter 8 calques. Un calque est une marque, active ou non, sur chaque cellule, et les huit calques sont indépendants, comme dans MAPED, l'éditeur de cartes de la machine. L'éditeur ne donne aucun sens à un calque. C'est votre programme qui le fait. DUNGEON HUNT utilise quatre calques :

| Calque | Signification | Cellules marquées |
|---|---|---|
| 0 | solide : rien ne traverse | les murs et les piliers |
| 1 | un coffre est ici | les 8 cellules `c` |
| 2 | un générateur de fantômes se dresse ici | les 2 cellules `g` |
| 3 | une pomme est ici | les 2 cellules `f` |

![Le calque 0 affiché sur la carte : chaque cellule solide est teintée](img/t_map_layer0.png)

1. Choisissez le **calque 0** dans la liste des calques. Utilisez `Layers... > Generate from the tiles...` avec les tuiles `1` et `3` cochées. La commande marque chaque cellule qui contient l'une d'elles, ce qui complète le calque 0.
2. Choisissez le calque 1 et l'outil **Layer: paint** dans la liste d'outils. Cliquez à gauche sur les huit cellules `c`. Le bouton droit efface une cellule. Faites de même pour le calque 2 (les deux cellules `g`) et le calque 3 (les deux cellules `f`).
3. La liste à côté du calque propose **Current layer**, **All layers** et **Hidden**. *All layers* dessine un petit carré coloré par calque dans chaque cellule. Utilisez-le pour vérifier votre travail. Les autres outils de calque sont *erase*, *fill* et *rectangle*.

![Tous les calques à la fois : générateurs, coffres et pommes sont de petits carrés](img/t_map_layers_all.png)

Appuyez sur `Ctrl+S` et enregistrez sous le nom `HUNT.LVL`. Studio écrit quatre fichiers :

- `HUNT.LVL`, la carte : largeur, hauteur, puis un octet par cellule.
- `HUNT.TLS`, les tuiles.
- `HUNT.PAL`, leur palette.
- `HUNT.LAY`, les calques : largeur, hauteur, puis un octet par cellule, avec un bit par calque.

Les calques sont enregistrés à côté de la carte et chargés avec elle. Un programme les lit avec `import`, comme la carte. `HUNT.LAY` a le même format que dans MAPED : un fichier de calques fait sur la machine s'ouvre dans Studio, et un fichier fait dans Studio s'ouvre sur la machine.

### 5.4. Étape 4 : charger les assets et marcher

Tout ce dont le programme a besoin est maintenant sur la carte, et le programme peut l'afficher. Ouvrez `HUNT.SRC` et choisissez `Edit > Insert Micro-8 Library...`. Cochez **pal**, **sprites**, **tiles** et **level**, puis appuyez sur OK. Lofi n'a pas de `#include`, alors Studio colle les fonctions `loadPal`, `loadSprites`, `loadTiles` et `loadLevel` après vos commentaires, et seulement celles-là. Chacune renvoie `true` quand son fichier est chargé. Ajoutez votre code après elles. Voici le programme entier de cette étape, `HUNT1.SRC`, sans la bibliothèque :

```c
// DUNGEON HUNT, step 1: the dungeon and the warrior
// Created by Benoit (BSM) Saint-Moulin, www.bsm3d.com
// Tutorial project for Micro-8 Studio, OS 0.9

byte level[379];                 // HUNT.LVL: 4 header bytes, then 25x15 tile numbers
byte lay[379];                   // HUNT.LAY: the same shape, one bit a layer (bit 0: solid)
int hx;                          // the hero's sprite position, in 800x480 pixels
int hy;
bool faceLeft;
byte frame;

// is the point (sx,sy) of the screen inside a solid cell?
bool solidAt(int sx,int sy) {
	if(sx<0||sy<0||sx>=800||sy>=480) return true;
	int cell=(sy/32)*25+(sx/32);
	return (lay[4+cell]&1)!=0;
}

// would the hero's box (24x24, at 12,10 inside the sprite) touch a solid cell if the sprite was at px,py?
bool blocked(int px,int py) {
	int x0=px-48+12;
	int y0=py-42+10;
	return solidAt(x0,y0)||solidAt(x0+23,y0)||solidAt(x0,y0+23)||solidAt(x0+23,y0+23);
}

void setup() {
	memSet(0x1200,3200,' ');                       // an empty text screen, white letters, no background
	memSet(0x1E80,3200,0x02);
	poke(0x2F00,0b00011100);                       // text, tiles and sprites on, bitmap off
	loadPal("HUNT.PAL",0x1170);                    // tiles palette
	loadPal("HUNT.PLA",0x11D0);                    // sprites palette A
	loadTiles("HUNT.TLS",0);
	loadSprites("HUNT.SPR",0);
	loadLevel("HUNT.LVL",&level,379);
	loadLevel("HUNT.LAY",&lay,379);
	areaCpy(&level+4,25,0,0,25,15,0x2B00,32,0,0);  // the map into the tile buffer the screen shows
	for(int i=0;i<32;i++) {
		sprPal((byte)i,0);
		sprPrio((byte)i,0);
		sprPos((byte)i,0,0);                       // hidden
	}
	hx=72;                                         // cell (1,1)
	hy=68;
}

void moveHero() {
	byte pad=_padLft;
	int dx=0;
	int dy=0;
	if((pad&0b01000000)!=0) dx=-3;
	if((pad&0b10000000)!=0) dx=3;
	if((pad&0b00010000)!=0) dy=-3;
	if((pad&0b00100000)!=0) dy=3;
	if(dx!=0&&!blocked(hx+dx,hy)) hx+=dx;
	if(dy!=0&&!blocked(hx,hy+dy)) hy+=dy;
	if(dx<0) faceLeft=true;
	if(dx>0) faceLeft=false;
	if(dx!=0||dy!=0) sprRef(0,(byte)((frame>>2)&1));  // walk: the two hero frames
	sprFlip(0,faceLeft,false);
	sprPos(0,hx,hy);
}

setup();
while(_keyDwn!=12) {                             // until ESC
	moveHero();
	vSync();
	sprUpdt();
	frame++;
}
```

Appuyez sur `F5`, cliquez sur l'écran, et marchez avec les flèches. Le guerrier s'arrête à chaque mur.

![Étape 4 : le guerrier dans le donjon](img/t_step4_walk.png)

Voici comment le programme fonctionne.

Les positions de sprites utilisent la pleine résolution de l'affichage, 800 x 480, et la zone visible commence en (48, 42). Les tuiles font 16 pixels de large sur l'écran en demi-résolution : une cellule de la carte fait donc 32 unités, et la carte de 25 x 15 remplit l'écran. Une image de sprite fait 24 x 21 pixels, soit 48 x 42 unités. Comme chaque boîte est centrée dans son image, la position de sprite qui centre un sprite sur la cellule *(colonne, ligne)* est `(40+colonne*32, 36+ligne*32)`. Le guerrier part de la cellule (1, 1), à la position (72, 68).

`loadLevel("HUNT.LAY",&lay,379)` lit tout le fichier dans `lay`. Les 4 premiers octets sont l'en-tête, et la cellule *(colonne, ligne)* se trouve donc en `lay[4+ligne*25+colonne]`. `solidAt` convertit un point de l'écran en cellule et renvoie le bit 0, le calque solide. `blocked` teste si l'un des quatre coins de la boîte de 24 x 24 du guerrier tomberait dans une cellule solide. Cette boîte est la boîte de collision de l'image, 6,5 à 17,16, doublée : 12..35 sur 10..33 unités depuis le coin du sprite.

`moveHero` essaie le déplacement en x, puis le déplacement en y, séparément. Un guerrier qui marche en diagonale contre un mur glisse donc le long du mur. La manette est lue dans `_padLft`, bit par bit.

`setup()` remplit l'écran d'un calque de texte vide et allume le texte, les tuiles et les sprites (`0x2F00`). Elle charge les palettes dans leurs registres (`0x1170` pour les tuiles, `0x11D0` pour les sprites A), puis les tuiles et les sprites dans la mémoire que lit le matériel. Elle copie ensuite la carte dans le tampon de tuiles avec `areaCpy`, depuis `&level+4`, ce qui saute l'en-tête, vers `0x2B00`, le tampon que l'écran montre. La boucle principale lit la manette, déplace le guerrier, attend l'image (`vSync`) puis affiche les sprites (`sprUpdt`).

Deux essais à faire. Changez la vitesse de `3` à `5` : un mur fait 32 unités d'épaisseur, et même 10 unités par image ne permettent pas d'en sauter un. Posez ensuite un point d'arrêt (`F9`) sur `hx+=dx;` et suivez `hx` dans le panneau **Watch**.

### 5.5. Étape 5 : coffres, pommes et santé

![Étape 5 : des coffres, des pommes et une ligne d'état](img/t_step5_items.png)

La carte dit déjà où sont les objets, et le programme n'a donc pas à les énumérer. Il parcourt les calques 1 et 3. Voici les nouvelles globales, puis les fonctions. Le programme entier est `HUNT2.SRC`.

```c
byte level[379];                 // HUNT.LVL: 4 header bytes, then 25x15 tile numbers
byte lay[379];                   // HUNT.LAY: the same shape, one bit a layer: 0 solid, 1 treasure, 3 food
int hx;                          // the warrior's sprite position, in 800x480 pixels
int hy;
bool faceLeft;
byte frame;
byte state;                      // 1 playing, 2 won, 3 dead
int health;                      // drains by 1 a second, 99 at most
nat lastSec;
int treasure;                    // chests opened so far
int tx[8];                       // the 8 chests: sprites 15 to 22
int ty[8];
bool ton[8];
int foodX[2];                    // the 2 apples: sprites 23 and 24
int foodY[2];
bool foodOn[2];
```

```c
// the layers say where things lie: layer 1 for the chests, layer 3 for the apples
void placeItems() {
	int t=0;
	int f=0;
	for(int i=0;i<375;i++) {
		int x=40+(i%25)*32;                            // the sprite position that centres a sprite on the cell
		int y=36+(i/25)*32;
		if((lay[4+i]&2)!=0&&t<8) {
			tx[t]=x;
			ty[t]=y;
			ton[t]=true;
			sprPos((byte)(15+t),x,y);
			t++;
		}
		if((lay[4+i]&8)!=0&&f<2) {
			foodX[f]=x;
			foodY[f]=y;
			foodOn[f]=true;
			sprPos((byte)(23+f),x,y);
			f++;
		}
	}
}

// the warrior against every chest and apple still there
void pickItems() {
	for(int i=0;i<8;i++) {
		if(ton[i]&&isSprSpr(0,(byte)(15+i))) {
			ton[i]=false;
			sprPos((byte)(15+i),0,0);                  // gone
			treasure++;
			showStatus();
			if(treasure==8) {
				state=2;
				banner("YOU WIN!  ENTER: PLAY AGAIN");
			}
		}
	}
	for(int i=0;i<2;i++) {
		if(foodOn[i]&&isSprSpr(0,(byte)(23+i))) {
			foodOn[i]=false;
			sprPos((byte)(23+i),0,0);
			health+=30;
			if(health>99) health=99;
			showStatus();
		}
	}
}

// the dungeon drains one point of health a second
void hunger() {
	if(_time!=lastSec) {
		lastSec=_time;
		health--;
		showStatus();
		if(health<=0) {
			state=3;
			banner("YOU DIED  ENTER: PLAY AGAIN");
		}
	}
}
```

- `placeItems` parcourt les 375 cellules. Une cellule dont le bit 1 est à 1 (valeur 2) reçoit un sprite de coffre, de 15 à 22. Une cellule dont le bit 3 est à 1 (valeur 8) reçoit une pomme, sprite 23 ou 24. Déplacez un `c` dans l'éditeur de cartes, enregistrez et lancez : le coffre a bougé, et le code n'a pas changé.
- `isSprSpr(0,id)` est vrai quand les boîtes de collision du sprite 0 et du sprite `id` se recouvrent. La fonction utilise les positions que le matériel affiche à ce moment. Les positions que vous venez de régler avec `sprPos` ne comptent pas encore.
- `_time` compte les secondes. Quand sa valeur change, une seconde a passé, et `hunger` retire un point de santé.
- Un sprite caché se trouve en (0,0), et les sprites cachés se chevauchent. Juste après le début d'une partie, avant le premier `sprUpdt`, le guerrier et tous les coffres sont encore en (0,0) et se toucheraient tous. Tous les coffres seraient ramassés dès la première image. C'est pourquoi `startGame` se termine par son propre `sprUpdt()`. À l'étape 6, le même bug ferait que les fantômes blessent aussitôt le guerrier.

Le calque de texte du système dessine le texte au-dessus de tout :

```c
void showStatus() {
	memSet(0x1200,80,' ');
	curPos(2,0);
	print("HEALTH ",health,"   TREASURE ",treasure,"/8  ");
	memSet(0x1E80,80,0x12);                        // print paints black on nothing: white on black
}

// a black band with a message on the middle row
void banner(text msg) {
	nat a=0x1200+18*80+20;
	memSet(a,40,' ');
	curPos(24,18);
	print(msg);
	memSet(a+0x0C80,40,0x1B);                      // the colours sit 0xC80 after the glyphs: yellow on black
}
```

`print` peint les cellules qu'il écrit en noir sur rien, et le programme repeint donc les octets de couleur après l'impression. Le tampon de couleurs se trouve `0xC80` octets après les glyphes, en `0x1E80`. `0x12` est blanc sur noir, et `0x1B` jaune sur noir. La variable d'état (`1` en jeu, `2` gagné, `3` mort) décide de ce que fait la boucle :

```c
setup();
startGame();
while(_keyDwn!=12) {                             // until ESC
	if(state==1) {
		moveHero();
		pickItems();
		hunger();
	} else if((_padLft&0b00001100)!=0) {         // Start (Enter)
		startGame();
	}
	glint();
	vSync();
	sprUpdt();
	frame++;
}
```

À la fin d'une partie, la boucle attend seulement Start (`Enter`), puis rappelle `startGame()`. Lancez le programme. Ramassez les 8 coffres et la bannière affiche YOU WIN. Restez immobile 99 secondes et elle affiche YOU DIED.

### 5.6. Étape 6 : haches, fantômes et générateurs

![Étape 6 : une hache en vol, un fantôme sur le guerrier, un générateur de chaque côté](img/t_game_fight.png)

Cette étape ajoute trois sortes d'objets mobiles, tous des sprites : les haches (sprites 1 à 4), les fantômes (5 à 12) et les générateurs (13 et 14). La machine a 32 sprites : notez quels numéros chaque sorte utilise avant d'écrire le code. Le commentaire en tête des globales le fait.

```c
byte level[379];                 // HUNT.LVL: 4 header bytes, then 25x15 tile numbers
byte lay[379];                   // HUNT.LAY: the same shape, one bit a layer: 0 solid, 1 treasure, 2 generator, 3 food
int hx;                          // the warrior's sprite position, in 800x480 pixels
int hy;
int fdx;                         // where he faces, and where an axe flies: -1, 0 or 1 on each axis
int fdy;
bool faceLeft;
byte frame;
byte state;                      // 1 playing, 2 won, 3 dead
int health;                      // drains by 1 a second, 99 at most
nat lastSec;
int treasure;                    // chests opened so far
int score;
int tx[8];                       // the 8 chests: sprites 15 to 22
int ty[8];
bool ton[8];
int foodX[2];                    // the 2 apples: sprites 23 and 24
int foodY[2];
bool foodOn[2];
int fire;                        // frames before the next axe can be thrown
int ax[4];                       // the 4 axes in flight: sprites 1 to 4
int ay[4];
int adx[4];
int ady[4];
bool aon[4];
int gx[8];                       // the 8 ghosts: sprites 5 to 12
int gy[8];
bool gon[8];
int genX[2];                     // the 2 generators: sprites 13 and 14
int genY[2];
int genHp[2];                    // 3 axes destroy one
int genWait[2];                  // frames before the next ghost
```

Une hache vole dans la direction où le guerrier a marché en dernier. Cette direction est gardée dans `fdx` et `fdy`, réglés par `moveHero`, et les diagonales fonctionnent donc. Une hache avance de 7 unités par image. Il y en a 4 au plus en même temps, et on peut en lancer une toutes les 12 images.

```c
// button A (the Z key) throws an axe, one every 12 frames, 4 in the air at most
void throwAxe() {
	if(fire>0) {
		fire--;
		return;
	}
	if((_padLft&0b00000001)==0) return;
	for(int i=0;i<4;i++) {
		if(!aon[i]) {
			aon[i]=true;
			ax[i]=hx;
			ay[i]=hy;
			adx[i]=fdx*7;
			ady[i]=fdy*7;
			fire=12;
			return;
		}
	}
}

void killAxe(int i) {
	aon[i]=false;
	sprPos((byte)(1+i),0,0);
}

// axes fly straight, kill a ghost, wear a generator down, and break on a wall (the hits are tested first: a generator
// can stand right against a wall)
void moveAxes() {
	for(int i=0;i<4;i++) {
		if(aon[i]) {
			ax[i]+=adx[i];
			ay[i]+=ady[i];
			sprRef((byte)(1+i),(byte)(2+((frame>>1)&1)));
			sprPos((byte)(1+i),ax[i],ay[i]);
			for(int g=0;g<8;g++) {
				if(aon[i]&&gon[g]&&isSprSpr((byte)(1+i),(byte)(5+g))) {
					gon[g]=false;
					sprPos((byte)(5+g),0,0);
					killAxe(i);
					score+=10;
					showStatus();
				}
			}
			for(int g=0;g<2;g++) {
				if(aon[i]&&genHp[g]>0&&isSprSpr((byte)(1+i),(byte)(13+g))) {
					genHp[g]--;
					killAxe(i);
					if(genHp[g]==0) {
						sprPos((byte)(13+g),0,0);
						score+=100;
						showStatus();
					}
				}
			}
			if(aon[i]&&solidAt(ax[i]-48+24,ay[i]-42+21)) killAxe(i);
		}
	}
}
```

Lisez `moveAxes` dans l'ordre. La fonction déplace la hache, l'affiche, la teste contre les fantômes, la teste contre les générateurs, et seulement ensuite teste le mur. Cet ordre compte. Un générateur peut se dresser contre un mur, et une hache testée d'abord contre le mur disparaîtrait avant d'avoir touché le générateur. C'est arrivé pendant l'écriture du jeu : le générateur de gauche est contre le mur, et le test automatique qui lui tire dessus a trouvé le bug.

Chaque générateur encore debout (`genHp>0`) envoie un fantôme toutes les 100 images, tant qu'il reste une place. Un fantôme marche vers le guerrier, une direction à la fois, et glisse le long des murs :

```c
// a generator that still stands sends a ghost every 100 frames, if there is room for one
void spawn() {
	for(int g=0;g<2;g++) {
		if(genHp[g]>0) {
			genWait[g]--;
			if(genWait[g]<=0) {
				genWait[g]=100;
				for(int i=0;i<8;i++) {
					if(!gon[i]) {
						gon[i]=true;
						gx[i]=genX[g];
						gy[i]=genY[g];
						break;
					}
				}
			}
		}
	}
}

// a ghost walks to the warrior, slides along the walls, and costs him 10 health when it touches him
void moveGhosts() {
	for(int i=0;i<8;i++) {
		if(gon[i]) {
			int dx=0;
			int dy=0;
			if(hx-gx[i]>2) dx=2;
			if(hx-gx[i]<-2) dx=-2;
			if(hy-gy[i]>2) dy=2;
			if(hy-gy[i]<-2) dy=-2;
			if(dx!=0&&!blocked(gx[i]+dx,gy[i])) gx[i]+=dx;
			if(dy!=0&&!blocked(gx[i],gy[i]+dy)) gy[i]+=dy;
			sprRef((byte)(5+i),(byte)(4+((frame>>3)&1)));
			sprPos((byte)(5+i),gx[i],gy[i]);
			if(isSprSpr(0,(byte)(5+i))) {
				gon[i]=false;
				sprPos((byte)(5+i),0,0);
				health-=10;
				checkDeath();
			}
		}
	}
}
```

Un fantôme qui touche le guerrier (`isSprSpr(0, ghost)`) lui retire 10 points de santé et disparaît. Le score monte de 10 pour un fantôme, de 100 pour un générateur et de 50 pour un coffre, et `showStatus` l'affiche désormais. La mort est traitée dans une seule fonction, `checkDeath`, parce que la faim et les fantômes peuvent tous deux la causer.

La boucle principale appelle les nouvelles étapes dans cet ordre :

```c
setup();
startGame();
while(_keyDwn!=12) {                             // until ESC
	if(state==1) {
		moveHero();
		throwAxe();
		moveAxes();
		spawn();
		moveGhosts();
		if(state==1) pickItems();
		if(state==1) hunger();
	} else if((_padLft&0b00001100)!=0) {         // Start (Enter)
		startGame();
	}
	glint();
	vSync();
	sprUpdt();
	frame++;
}
```

Quelques essais à faire. Placez-vous devant un générateur et maintenez `Z`. Éloignez-vous d'un fantôme : il avance de 2 unités par image et vous de 3. Mangez une pomme quand la santé est basse. Ouvrez le panneau **Hardware** pendant que le jeu tourne : son tableau des sprites liste les 32 sprites avec leurs images, leurs positions et leurs priorités, en direct.

### 5.7. Étape 7 : écran de titre, musique et sons

Le jeu se joue maintenant. Cette étape ajoute un écran de titre, une musique et des effets sonores.

Choisissez `File > New Asset > New Screen design` pour ouvrir le screen designer. Il édite un écran de texte de 80 x 40. Chaque cellule a un glyphe, l'un des 256 de la police de la machine, avec une couleur de papier et une couleur d'encre. Choisissez un glyphe dans la palette et une couleur dans la barre, puis utilisez l'outil peindre, boîte ou remplir, ou l'outil **write** : cliquez sur une cellule, puis tapez. Le titre est fait de caractères `#`, avec `DUNGEON` en orange au-dessus de `HUNT` en rouge, et les consignes en blanc et en cyan. L'écran terminé est `HUNT.SCR`.

![Le screen designer avec l'écran de titre](img/t_screen.png)

![L'écran de titre, tel que le jeu l'affiche](img/t_game_title.png)

Un fichier `.SCR` fait 6400 octets : les 3200 glyphes, puis les 3200 couleurs, dans la même disposition que l'écran de texte dans la mémoire de la machine (`0x1200` et `0x1E80`), plus une somme de contrôle de 2 octets.

Choisissez `File > New Asset > New Tracker project` pour ouvrir le tracker. C'est une grille de 16 pas par 8 pistes : six voix FM, une piste de batterie et une piste de synthé. Chaque cellule contient une note, un instrument et une vélocité. La musique de DUNGEON HUNT tient en quatre patterns de 16 pas en la mineur, à 108 battements par minute, joués en boucle. La bande `SONG`, en bas, montre quatre cartes, une par pattern.

![Le tracker avec HUNT.M8S : basse sur FM1, lead sur FM2, batterie sur DRM](img/t_tracker.png)

- FM1 est la basse. Faites un clic droit sur l'emplacement d'instrument 0, choisissez *Load .INS into slot 0...* et chargez `TOOLS\SOUNDED\SOUNDS\BASS01.INS`. Placez une note à chaque temps (pas 0, 4, 8, 12) : la fondamentale, la fondamentale, la quinte et la fondamentale de l'accord. Deux pas après chaque note, placez la même note une octave au-dessus. Les accords sont La mineur, Fa, Sol et Mi, donc le pattern 1 est **A-3 A-3 E-4 A-3**, le pattern 2 **F-3 F-3 C-4 F-3**, le pattern 3 **G-3 G-3 D-4 G-3** et le pattern 4 **E-3 E-3 B-3 E-3**. Le tracker compte les octaves une de plus que les noms MIDI usuels : son A-3 est le la de 110 Hz.
- FM2 est le lead. Chargez `LEAD02.INS` dans l'emplacement 1. Chaque pattern est un arpège de l'accord suivi d'une tournure : pattern 1 `A-5 C-6 E-6 C-6 A-5 E-5 A-5 C-6 E-6`, pattern 2 `F-5 A-5 C-6 A-5 F-5 C-5 F-5 A-5 C-6`, pattern 3 `G-5 B-5 D-6 B-5 G-5 D-5 G-5 B-5 D-6 B-5`, pattern 4 `E-5 G#5 B-5 G#5 E-6 D-6 B-5 G#5`. Les notes tombent sur les pas 0, 2, 4 et ainsi de suite, avec quelques-unes sur les pas impairs en fin de mesure. Une cellule `OFF` termine une note.
- DRM est la piste de batterie. Elle utilise le kit DPCM du synthé numérique : une grosse caisse (entrée 0) sur les pas 0 et 8, une caisse claire (entrée 3) sur les pas 4 et 12, et un charleston fermé (entrée 8) sur chaque pas impair.
- Appuyez sur `Space` pour jouer, puis enregistrez sous `HUNT.M8S`.

Vous pouvez entrer des notes au clavier de l'ordinateur ou en cliquant sur une cellule. Au clavier, la rangée Z S X D C V... donne les touches blanches et noires d'une octave, et Q 2 W 3 E R... donne l'octave au-dessus. Le bouton **Generate** de la barre d'outils écrit pour vous un pattern de basse, de batterie ou d'arpège. Le tracker est décrit à la section 9.6. Laissez FM6, la sixième piste FM, vide : le jeu utilise cette voix pour les effets sonores, et la musique ne doit pas y jouer.

Pour jouer l'écran et la musique depuis le programme, insérez de nouveau la bibliothèque et cochez **screen** et **song**. `loadScreen` affiche le `.SCR`. `songLoad`, `songStart` et `songTick` jouent le `.M8S`. C'est le lecteur du tracker lui-même, écrit en Lofi, qui lit les événements du morceau et pilote les mêmes voix que le tracker. Appelez `songTick()` une fois par image.

Un effet sonore est une note brève sur une voix que la musique n'utilise pas :

```c
// a short sound on FM voice 6, the one the song leaves alone
void sfx(byte note) {
	ymVoice(5,1,5,3,110);
	ymNoteOn(5,note,127);
}

// the title picture drawn in the Screen designer
void title() {
	poke(0x2F00,0b00010000);                       // the text layer alone
	loadScreen("HUNT.SCR");
	state=0;
}
```

Le programme l'appelle là où les choses arrivent : lancer une hache (note 72), tuer un fantôme (60), détruire un générateur (48), être touché (40), un coffre (88), une pomme (80), gagner (96), mourir (33). Les notes sont des numéros MIDI. `title()` n'affiche que le calque de texte, et `startGame()` allume les tuiles et les sprites. La boucle principale terminée, dans `HUNT.SRC`, a trois parties de plus : la musique, le titre et une sortie propre.

```c
setup();
if(songLoad("HUNT")) songStart();                // the music of HUNT.M8S, played by M8LIB's player
title();
while(_keyDwn!=12) {                             // until ESC
	songTick();
	if(state==1) {
		moveHero();
		throwAxe();
		moveAxes();
		spawn();
		moveGhosts();
		if(state==1) pickItems();
		if(state==1) hunger();
	} else if((_padLft&0b00001100)!=0) {         // Start (Enter): the title or an end screen leads to a new game
		startGame();
	}
	if(state!=0) glint();
	vSync();
	sprUpdt();
	frame++;
}
songStop();                                      // leave the machine as it was found
ymNoteOff(5);
poke(0x2F00,0b00010001);
memSet(0x1200,3200,' ');
memSet(0x1E80,3200,0x12);
curPos(0,0);
```

Lancez tout le jeu avec `F5`. La musique démarre sur l'écran de titre et continue pendant que vous jouez. `Esc` arrête tout, fait taire les voix et remet l'écran dans son état de départ.

![Les huit coffres ouverts : YOU WIN](img/t_game_win.png)

### 5.8. Étape 8 : déboguer et mesurer

Studio exécute le programme sur un émulateur de la machine, vous pouvez donc l'arrêter et regarder dedans.

1. Posez un point d'arrêt. Cliquez dans la gouttière à côté de `health-=10;` dans `moveGhosts`, ou appuyez sur `F9`. Lancez le jeu et laissez un fantôme toucher le guerrier. Le programme s'arrête sur cette ligne, qui est surlignée.
2. Regardez le panneau **Variables**. Il liste la pile d'appels, les locales (`i`, `dx`, `dy`) et les globales (`health`, `score`, `state`, `treasure`). Les valeurs modifiées sont en orange. Ajoutez une expression à **Watch**, par exemple `gx[0]-hx`, pour voir la distance du premier fantôme.
3. Avancez pas à pas. `F10` passe par-dessus, `F11` entre dans la fonction, `Shift+F11` en sort, et `F5` continue. Faites un clic droit sur un point d'arrêt pour lui donner une condition, comme `i==2`.
4. Ajoutez un point d'arrêt mémoire avec `Run > Add Memory Breakpoint...`, ou par un clic droit sur un octet du panneau **Memory**. Le programme s'arrête quand cet octet change, quelle que soit la ligne qui l'écrit. Essayez l'adresse `0x2F00`, le registre des calques, et démarrez une partie : le programme s'arrête là où `startGame` l'écrit.
5. Ouvrez le panneau **Hardware**. Il montre les calques, le défilement, les palettes et les 32 sprites, en direct. Comparez le tableau des sprites à la carte : le sprite 13 est sur la cellule du générateur de gauche.
6. Ouvrez **Memory Map**. Le programme est compilé en bytecode, et la machine lui donne 32 Ko de code et 16 Ko de données. Pour DUNGEON HUNT, l'estimation est d'environ 8,5 Ko de code et 2 Ko de données, soit un quart du budget, avec la bibliothèque, le lecteur et les effets sonores. L'estimation vient d'un modèle ajusté sur les programmes compilés de la carte elle-même, et elle est juste à 5 % près.
7. Vérifiez la vitesse. Par défaut, l'émulateur va aussi vite que le PC. `Run > Hardware Speed (X1)` tourne à la vitesse de la machine : chaque opération de la VM coûte un temps fixe, et le programme fait donc autant de travail par image que sur la console. Si le jeu ralentit en X1, une image a trop à faire. Ici, cela représente jusqu'à huit fantômes à la poursuite, et quatre haches testées contre dix cibles. Vérifiez ce point avant d'envoyer un jeu sur une machine.
8. Activez les superpositions avec `Affichage > Superpositions`, ou avec `F7`, qui les montre ou les cache toutes. Elles dessinent sur l'écran ce que le programme ne peut pas montrer de lui-même, en marche ou en pause : les boîtes des sprites, rouges tant qu'elles touchent un autre sprite, les sprites rangés en 0,0, la grille de tuiles, les calques de collision de `HUNT.LAY`, et sous le pointeur le pixel, la tuile, le sprite et ses calques. Dans un combat, la boîte d'un générateur devient rouge quand une hache l'atteint. C'est le test que fait `isSprSpr` (section 7.2).

![DUNGEON HUNT avec les superpositions : boîtes des sprites, sprites rangés, calques et valeurs sous le pointeur](img/t_overlays.png)

### 5.9. Étape 9 : vérifier, exporter, et lancer sur la machine

- `File > Project > Check Project` signale ce que la machine refuserait : des noms qui ne sont pas en 8.3, des erreurs de compilation, un code de plus de 32 Ko, des fichiers de projet manquants, et les fichiers que vos chaînes nomment et qui ne sont pas dans le dossier. Un projet sans problème est signalé comme tel.
- `File > Project > Export Project to SD Card...` copie le manifeste, le programme et chaque asset dans `DOSSIER\` sur une carte. La commande demande avant de remplacer. Si la machine est reliée en MIDI, **Send Project to Machine...** fait la même chose sans sortir la carte (section 9.10).
- Sur la machine, mettez le dossier sur la carte, allumez la console, et tapez à l'invite :

```text
cd HUNT
compile HUNT.SRC
run HUNT.BIN
```

`cd` change de dossier, et le programme ouvre ses fichiers à partir de là. `compile` transforme la source en bytecode et indique les tailles de code et de données. `run` démarre le programme. Le jeu charge `HUNT.SPR`,
`HUNT.LVL`, `HUNT.LAY`, `HUNT.SCR` et `HUNT.M8S` depuis le dossier courant.

### 5.10. Et ensuite

- Ajoutez des niveaux. Faites `LEVEL2.LVL` et `LEVEL2.LAY` dans l'éditeur de cartes, et chargez-les quand le dernier coffre a disparu. Seuls deux noms de fichiers changent dans le programme.
- Agrandissez le donjon. Faites une carte de 80 x 24 et faites-la défiler avec les registres matériels `0x2F01` et `0x2F02`. La démo `TILES` montre comment.
- Ajoutez des portes et des clés. Le calque 4 marque les portes, un indicateur de clé laisse passer le guerrier, et le test de mur le consulte.
- Changez les fantômes. Ajoutez un type de fantôme à 2 points de vie, ou des fantômes qui ne vous voient pas quand un mur vous sépare.
- Ajoutez un second joueur. Le registre de la manette droite est `_padRght`.
- Écrivez votre propre mélodie. Ouvrez les générateurs du tracker, ou jouez vos instruments de l'éditeur de sons vers l'éditeur de wave et construisez vos propres sons (section 9.5).

Vous êtes maintenant passé par toutes les étapes : dessiner les assets dans les éditeurs, les charger depuis un programme, marquer les emplacements avec des calques, réunir les fichiers dans un projet, et faire un essai sur la machine.

## 6. Éditeur

Quand aucun document n'est ouvert, double-cliquez dans la zone vide de l'éditeur pour obtenir la boîte Open. C'est la même boîte que File > Open (`Ctrl+O`).

L'éditeur a des onglets, des numéros de ligne, et les commandes copier, couper, coller, annuler et rétablir. Il colore le code Lofi : types, mots-clés, fonctions de l'API, variables intégrées `_xxx`, nombres, textes et commentaires. Il met aussi en évidence la ligne courante, les parenthèses appariées et les occurrences du mot sous le curseur.

`Ctrl+F` cherche un texte, avec le compte des résultats et des options pour la casse, le mot entier et les regex. `Ctrl+H` remplace. `F3` et `Maj+F3` vont au résultat suivant et au précédent. `Ctrl+Maj+F` cherche dans les fichiers et `Ctrl+G` va à une ligne. `F2` pose ou retire un signet, et `Ctrl+F2` va au signet suivant.

L'éditeur indente les nouvelles lignes tout seul et ferme automatiquement les `( [ { "`. `Tab` et `Maj+Tab` indentent et désindentent une sélection. `Ctrl+/` commente des lignes, `Ctrl+D` duplique la ligne, `Ctrl+Maj+K` la supprime, et `Alt+↑/↓` déplace les lignes.

La liste de complétion s'ouvre pendant la frappe, ou avec `Ctrl+Espace`. Elle propose :

- vos fonctions, vos variables et vos types,
- toute l'API, avec les signatures du manuel du Micro-8,
- les variables intégrées et les mots-clés,
- les membres de vos types personnalisés, après `variable.` ou `tableau[i].`,
- des snippets : `for`, `while`, `if`, `ifelse`, `main`, `func`, `type`, `loop`, `sprite` et `import`.

Pour insérer un snippet, tapez son nom puis `Tab`, ou choisissez-le dans la liste. Choisir une fonction ajoute ses parenthèses. Dans un appel, une aide aux paramètres affiche la signature avec le paramètre courant en gras, pour les fonctions de l'API comme pour celles du programme.

`F12` ou `Ctrl+clic` va à la définition d'une fonction, d'un type ou d'une variable. Pour une fonction de l'API, c'est sa signature qui s'affiche. `Ctrl+R` renomme un symbole : il change les occurrences en mot entier, hors des textes et des commentaires, et une seule annulation défait le renommage. `Ctrl+Alt+L` met le document en forme. L'indentation suit les accolades et garde le style du fichier (les sources de la machine utilisent des tabulations). `Ctrl+molette` règle le zoom.

Les préférences (`Ctrl+,`) règlent le thème, la langue (English ou Français, appliquée après un redémarrage), la police et sa taille, la largeur de tabulation ou l'emploi de tabulations, la fermeture automatique des paires, la complétion et les aides, le délai de l'analyse et la mise en forme à l'enregistrement. Les menus, la barre d'outils et la fenêtre Préférences sont traduits avec Qt Linguist.

Studio analyse le programme 0,5 s après la frappe. Les erreurs et les avertissements sont soulignés et marqués dans la marge, et l'analyse remplit le panneau Problems et le plan du programme (Outline). Un programme qui contient des erreurs ne démarre pas. L'analyse applique aussi des règles du compilateur qui ont été trouvées sur la machine. Par exemple, un décalage `<<` ou `>>` se fait d'un `byte`, jamais d'un `int`. Elle estime aussi la taille du bytecode, avec un modèle ajusté sur les `.BIN` de la carte SD, à 5 % près. L'estimation est affichée dans le panneau Memory Map, avec un avertissement au-delà des 32 Ko du segment de code.

L'éditeur ouvre aussi les `.txt`, `.md`, `.py`, `.c`, `.h`, `.cpp`, `.hpp`, `.cs`, `.js`, `.asm`, `.s`, `.json` et tout autre fichier texte. L'extension décide de ce qu'est un fichier. Un `.SRC` est un programme Lofi. Les autres fichiers reçoivent les couleurs de leur langage (mots-clés, types, nombres, textes, commentaires de ligne et de bloc), une complétion faite des mots-clés et des mots du fichier, et `Ctrl+/` avec la marque de commentaire du langage. Ils ne reçoivent aucune des vérifications de Lofi : rien n'est souligné, la limite de taille ne s'applique pas, et `F5` lance le programme du projet, ou rien quand aucun projet n'est ouvert. Un tel fichier garde son encodage (UTF-8, avec ou sans marque d'ordre d'octets, ou Latin-1) et ses fins de ligne (CR LF ou LF). La barre d'état affiche le nom du langage.

L'enregistrement d'un fichier ne change aucun octet que vous n'avez pas modifié, et les fins de ligne restent ce qu'elles étaient, CR LF ou LF. Les codes de contrôle du Micro-8 dans les textes, comme la nouvelle ligne 0x0D ou les codes de couleur, s'affichent comme des « control pictures » (␍ ␐…). Edit > Insert Control Glyph en insère un.

## 7. Exécution et débogage

`F5` lance le programme sur le Micro-8 émulé. Son écran est dans le dock *Micro-8 screen*. Cliquez sur l'écran pour lui donner le clavier. Le programme reçoit aussi la souris, et la manette est au clavier : les flèches, Z pour A, X pour B, Entrée pour Start et Tab pour Select (*Exécution > Touches de la manette* les change). Le son est joué pendant que le programme tourne, et la FM est émulée par Nuked-OPN2.

Une erreur d'exécution arrête le programme sur sa ligne avec un message clair. C'est aussi le cas quand l'erreur vient d'un argument impossible : `5 >> -1`, `sqrt(-1.0)`, un pow() sans résultat réel, ou une adresse hors limites. Un réel passé là où la machine attend un entier est tronqué, comme le fait `int()`.

| Action | Touche |
|---|---|
| Lancer / continuer | `F5` (lancer sans points d'arrêt : `Ctrl+F5`) |
| Arrêter / relancer | `Maj+F5` / `Ctrl+Maj+F5` |
| Pause | `F6` |
| Pas à pas sortant / entrant / sur place | `Maj+F11` / `F11` / `F10` |
| Point d'arrêt | `F9` ou clic dans la marge (clic droit : condition, ex. `i==2`) |
| Point d'arrêt mémoire | Run > Add Memory Breakpoint..., ou clic droit sur un octet dans Memory : le programme s'arrête dès que cet octet (ou cette plage, RAM ou SRAM externe) change, quel que soit l'auteur (affectation, `poke`, fonction de l'API, interruption raster) ; Output donne l'adresse, l'ancienne -> la nouvelle valeur et la ligne qui a écrit |

Le débogueur utilise cinq panneaux :

- **Variables** montre la pile d'appels, les locaux et les globaux. Les valeurs modifiées sont en rouge.
- **Watch** évalue des expressions Lofi quand le programme est en pause, par exemple `data[i]*10`.
- **Breakpoints** liste les points d'arrêt de ligne et les points d'arrêt mémoire.
- **Memory** est un dump hexadécimal de la RAM ou de la SRAM externe. Les octets modifiés sont en surbrillance, et des raccourcis mènent aux zones utiles.
- **Hardware** montre les calques, le défilement, les pages, le raster, les palettes, les sprites et les registres du synthé.

### 7.1. Vitesse d'émulation

Par défaut, le programme tourne aussi vite que le PC le permet. Le temps machine suit l'horloge réelle, sans le temps passé en pause.

**Run > Hardware Speed (X1)** fait tourner le programme à la vitesse du vrai Micro-8. Chaque opération de la VM (un nœud d'expression, un test de boucle, un saut) coûte un temps fixe. Le temps machine est la somme de ces coûts, et l'émulateur attend l'horloge réelle quand il est en avance. Un programme fait donc autant de travail par image que sur la machine. Le réglage est mémorisé et peut être changé pendant l'exécution. La barre d'état affiche alors `Running (X1)`.

La vitesse se règle dans Preferences > Emulation > Hardware speed (X1). Elle vaut 1000 kHz par défaut (VM ≈ 1 MHz). Pour la calibrer, lancez `dev/X1BENCH.SRC` sur la vraie machine, puis saisissez le total mesuré dans Preferences pour obtenir la valeur à utiliser.

Si le PC ne suit pas, toute l'exécution ralentit, horloge et son compris, et aucun temps machine n'est sauté. La barre d'état l'indique.

Ce mode est un modèle de coût. Ce n'est pas une émulation au cycle près de l'ATmega128 et de son firmware : les appels d'API (copies mémoire, affichage) coûtent la même chose quelle que soit leur taille.

Le menu Tools contient le contrôle des indices de tableau (désactivé comme sur la vraie machine, avertissement dans Output, ou arrêt), le son, la convention de notes du synthé, la capture d'écran PNG et l'export du son de la session en WAV.

### 7.2. Superpositions

**Affichage > Superpositions** dessine des repères de débogage sur l'écran émulé. Studio les lit dans les registres et la mémoire de la machine à chaque affichage de l'écran. Ils fonctionnent donc sur un programme en marche comme sur un programme en pause. Vous pouvez vous arrêter sur un point d'arrêt, puis regarder. `F7` les cache tous, et un second appui ramène ceux que vous aviez choisis. Le choix est mémorisé.

| Superposition | Ce qu'elle montre |
|---|---|
| Boîtes des sprites | La boîte de collision de chaque sprite qui est à l'écran (les quatre octets à la fin de son image, réglés dans l'éditeur de sprites), avec le numéro du sprite, dans le contour pointillé de son image 24 x 21. La boîte est verte, et rouge tant qu'elle touche un autre sprite, ce qui est la réponse de `isSprSpr`. |
| Sprites rangés en 0,0 | Les sprites laissés en X=0, Y=0, qui est la façon de cacher un sprite, listés dans une bande en bas. Ils sont tous au même endroit, donc un test de collision entre deux d'entre eux est vrai tant que l'un d'eux n'est pas placé (annexe C). |
| Grille de tuiles | Les tuiles 16 x 16 (32 x 32 pixels d'écran, 25 x 15) avec leurs numéros de colonne et de ligne, selon les registres de défilement. |
| Calques de collision | Les calques d'un fichier `.LAY` sur les cases, avec la couleur de chaque calque dans l'éditeur de carte (jaune, bleu, vert, rouge, violet, turquoise, orange, blanc). Studio prend le `.LAY` à côté du programme qui tourne, celui qui porte son nom en premier. **Fichier de calques** en choisit un autre, et chaque entrée **Calque** active ou coupe un calque. Une case dans plusieurs calques est rayée. |
| Valeurs sous le pointeur | Une barre en bas de l'écran : le pixel, le même point en unités de sprite (X + 48, Y + 42, ce que prend `sprPos`), la case de tuile et son numéro dans le tampon de tuiles, la case de texte (80 x 40), les sprites dont la boîte est sous le pointeur, et les calques de la case. |

Un fichier `.LAY` est une donnée de votre propre programme, et Studio ne peut pas savoir où le programme en garde sa copie. Les calques sont donc dessinés depuis la première case de tuile, et ils ne suivent que les registres de défilement. Un programme qui déplace une carte plus grande que l'écran avec son propre décalage montre ses calques au mauvais endroit.

## 8. Convertisseur d'images

`Ctrl+Maj+I` ouvre la fenêtre *Image tools*. Glissez-y une image (PNG, JPG, GIF, TGA…).

![Convertisseur d'images : ajustement, palette, tramage, comparaison avant/après](img/02_image_tool.png)

Le convertisseur produit, au choix :

- Un bitmap 400×240 : un `.BMP` (48000 octets, 4 bits par pixel) et un `.PAL` (48 octets, 3 bits par composante).
- Des sprites 24×21 : un `.SPR` (252 octets de pixels et une boîte de collision AABB calculée) et un `.PAL`.
- Des tuiles 16×16 : un `.TLS` et un `.PAL`.
- Des tuiles et une carte : l'image est découpée et les tuiles identiques sont fusionnées, ce qui donne un `.TLS`, un `.LVL` (un octet par case) et un `.PAL`.

Le convertisseur avertit au-delà de 256 tuiles ou de 256 sprites.

Les réglages sont l'ajustement (fit, fill, stretch ou 1:1), le rééchantillonnage, la luminosité, le contraste, la saturation, la palette, le tramage (aucun, Floyd-Steinberg ou Bayer 4×4) et la transparence de l'indice 0. La palette est optimisée pour l'image, ou chargée depuis un `.PAL`, ou éditée à la main : cliquez sur une couleur pour en choisir une parmi les 512 couleurs. Une comparaison original / converti et un zoom montrent le résultat. La molette de la souris sur l'aperçu zoome autour du pointeur, jusqu'à x48, et un glissé déplace l'image.

Les fichiers sont exportés dans le dossier de votre choix, avec du code Lofi prêt à coller : les appels `import(...)`, les adresses de palette et l'activation des calques.

L'onglet **Asset browser** liste, à gauche, les fichiers du projet ouvert, ou ceux du programme au premier plan quand il n'y a pas de projet : code, sprites, tuiles et cartes, images, palettes, sons et musique. C'est la liste du panneau **Assets** (§9.9), avec un grand aperçu à côté :

- Un clic montre le fichier : les images avec leur palette, qu'il retrouve automatiquement, et les boîtes de collision des sprites en magenta.
- Chaque type a son aperçu. Une **carte** est dessinée avec son jeu de tuiles ; si elle n'a pas d'en-tête, **Width** donne sa largeur en tuiles, proposée d'après son contenu. Un **morceau** est dessiné en entier, une piste par ligne (FM1 à FM6, DRM, SYN), et **Play** le fait entendre ; **Play** joue aussi une note d'un instrument `.INS`, ou un fichier `.WAV`. Une **palette** est montrée en grandes cases. Un **texte** se lit, et un autre fichier montre ses premiers octets.
- Une palette sur laquelle vous cliquez, ou que vous ouvrez avec **Palette...**, reste en place pour les fichiers qui n'en ont pas.
- Un double clic, ou **Open in editor**, ouvre le fichier dans l'éditeur fait pour lui. La fenêtre de Studio passe devant et le navigateur reste ouvert derrière. Une image que vous y enregistrez est à jour quand vous revenez.
- **Open asset...** montre un fichier `.BMP`, `.SPR` ou `.TLS` pris ailleurs. Il s'ouvre sur le dossier `DEMOS` de la carte, puis sur le dernier dossier utilisé. Si vous avez ouvert un projet ou choisi une autre racine, il s'ouvre là.
- **Save as PNG...** écrit l'image telle que vous la voyez.

Les formats ont été vérifiés sur les fichiers de la carte SD : le `.BMP` de MOUNTAIN se reconvertit à l'identique, et les sprites aussi.

Le convertisseur lit et écrit aussi les images d'autres systèmes. Outre PNG, JPG, GIF, TGA, PCX, ICO et WebP, il ouvre les images Amiga IFF (`.iff`), Commodore 64 Koala (`.kla`) et ZX Spectrum (`.scr`). **Export for other systems...** écrit l'image convertie dans l'un de ces formats :

- PNG (indexé, avec transparence), GIF, BMP, TGA, PCX ou JPEG,
- une icône ICO à plusieurs tailles,
- un Amiga IFF ILBM (32 couleurs au plus),
- un C64 Koala (160×200, palette du C64, 4 couleurs par case),
- un écran ZX Spectrum (256×192, conflit de couleurs),
- des planches de tuiles pour la NES (CHR, 2 bits), la Game Boy (2 bits), la Super Nintendo (4 bits planaire), la Mega Drive (4 bits compacté) et la Master System / Game Gear, chacune avec sa palette dans les octets du système.

Les 3 bits par couleur du Micro-8 sont aussi la profondeur de la Mega Drive, et la palette Mega Drive est donc exacte. Avant d'écrire, la fenêtre dit ce qui sera perdu : trop de couleurs, côtés qui ne sont pas des multiples de 8, taille du pixel, indice 0 pour les pixels transparents, tramage.

## 9. Éditeurs d'assets

Ces éditeurs sont les équivalents sur PC des outils de la carte SD (SPRITED, MAPED, IMAGED, SOUNDED, SCREENED et le tracker embarqué).

Chaque éditeur s'ouvre dans un onglet, à côté du code. Ouvrez-en un depuis la barre d'outils, depuis Tools ou File > New Asset, par un double-clic sur un fichier de l'arborescence, ou par un glisser-déposer. `Ctrl+S` enregistre, et annuler, rétablir, copier et coller sont dans le menu Edit. Un fichier de la carte SD qu'un éditeur lit puis réécrit est identique à l'original. Les tests le vérifient. Certains éditeurs écrivent plusieurs fichiers de même nom, comme une image et sa palette. Si l'un d'eux est déjà dans le dossier sans avoir été ouvert dans l'onglet, Studio demande avant de le remplacer, et `No` n'écrit rien.

### 9.1. Sprite editor

Le sprite editor travaille sur un fichier `.SPR` avec ses palettes `.PLA` et `.PLB`. Un fichier contient jusqu'à 256 sprites de 24×21.

![Sprite editor : zone de dessin, palette, boîte de collision AABB, transformation, aperçu d'animation](img/03_sprite_editor.png)

- La liste de vignettes propose nouveau, dupliquer, supprimer et déplacer.
- Vous dessinez pixel par pixel avec le crayon, la gomme, la ligne, le rectangle, l'ovale, le remplissage et la pipette, et avec une sélection qui se déplace, se copie et se colle. Il y a des miroirs X et Y, des pinceaux de 1 à 4, un zoom à la molette, une grille, et un papier d'oignon qui montre le sprite précédent en transparence.
- L'annulation est tenue par sprite. L'éditeur de palette a 512 couleurs et édite les palettes A et B.
- La boîte de collision AABB se règle dans ses champs ou s'ajuste automatiquement. L'éditeur retourne aussi le sprite, et remplace ou échange des couleurs.
- L'aperçu d'animation prend une plage et un nombre d'images par seconde. L'éditeur importe une planche et exporte en PNG.

Le bouton d'import lit une planche venue d'un autre outil. Il accepte :

- un fichier Aseprite (`.ase`, `.aseprite`) : ses images, nommées d'après ses tags, avec les calques aplatis,
- une image (PNG, GIF, ICO, IFF...) avec la description trouvée à côté : un JSON d'Aseprite ou de TexturePacker, un `.png.meta` d'Unity, un `.tres` de Godot ou un `.tsx` de Tiled,
- une grille régulière,
- le fichier de tuiles d'une console : `.chr` NES, `.2bpp` Game Boy, `.4bpp` SNES, `.bin` Mega Drive ou Master System, avec le `.pal` à côté pour les couleurs.

La fenêtre compte les cellules qu'elle trouve. Elle permet de régler la grille (taille de cellule, marge, espacement), d'omettre les cellules vides et d'ajuster chaque cellule à 24×21. Un agrandissement par un nombre entier garde les pixels nets.

Le menu du bouton d'export écrit le jeu de sprites pour d'autres outils :

- Une planche PNG transparente avec son atlas JSON (`NOM.png` + `NOM.json`). C'est le format « frames » de TexturePacker et d'Aseprite, que lisent les moteurs 2D et leurs importeurs. Il donne la place de chaque sprite, nommé `NOM_00`, `NOM_01`..., et sa boîte de collision.
- La même planche découpée en sprites pour Unity (`NOM.png` + `NOM.png.meta`), en mode Multiple, filtre point et sans compression. Copiez les deux fichiers dans le dossier Assets.
- Un en-tête C avec les pixels, les boîtes et les palettes.

Un pixel peut être agrandi (1 à 16) dans la planche.

### 9.2. Tile / map editor

Le tile / map editor travaille sur un jeu de tuiles `.TLS`, sa palette `.PAL` et une carte `.LVL`. Un jeu contient jusqu'à 256 tuiles de 16×16.

![Tile / map editor : jeu de tuiles, carte peinte, cadre d'écran guide](img/04_map_editor.png)

- Les tuiles s'éditent pixel par pixel. La carte se peint avec peindre, remplir, la pipette, et une sélection qui se copie et se colle.
- La carte peut être redimensionnée. Il y a un guide pour le cadre d'écran de 25×15, une grille et un zoom.
- Supprimer une tuile renumérote la carte automatiquement.
- Une image peut être importée en tuiles et en carte, avec fusion des tuiles identiques. L'éditeur exporte en PNG.

Le menu du bouton d'export écrit la carte pour d'autres outils :

- Texte (`.txt`) : un caractère par tuile, `.` pour la tuile 0, puis `1`-`9`, `A`-`Z`, `a`-`z`.
- CSV (`.csv`) : les numéros de tuile.
- JSON (`.json`) : le format de carte de l'éditeur Tiled, avec les tuiles écrites à côté en planche PNG, `NOM_tiles.png`. Le numéro de tuile vaut un de plus que dans Studio, puisque 0 veut dire pas de tuile pour Tiled. Les calques qui contiennent quelque chose sont écrits comme des calques cachés de 0 et de 1.
- Un en-tête C (`.h`) : la carte, les calques, les tuiles et la palette en tableaux.

Le bouton d'import relit une carte depuis du texte, du CSV, du JSON (celui de Studio, ou une carte faite avec Tiled), un `.tmx` de Tiled (calques en CSV, base64, zlib ou gzip) ou un `.tscn` de Godot. Pour Godot 4, Studio demande le nombre de colonnes de tuiles de l'image du jeu de tuiles. Godot 3 stocke les numéros de tuile.

**A tile set from a sheet...**, sur le même bouton, fabrique les tuiles depuis une image de jeu de tuiles avec sa description Tiled, Godot ou Unity, depuis une grille régulière, ou depuis le fichier de tuiles d'une console. Les tuiles de 8×8 sont doublées en 16×16, ou groupées 2×2 (les métatuiles d'une console). La carte est conservée.

L'éditeur lit deux formes de chaque fichier. Un `.TLS` est brut, avec son `.PAL` à côté, ou a la forme de l'éditeur de tuiles, avec une palette de 48 octets devant. Un `.LVL` a un en-tête de 4 octets (largeur, hauteur) ou est brut. Pour un fichier brut, Studio demande la largeur, comme pour le niveau 80×24 de la démo TILES.

La carte a 8 calques, comme le MAPED de la machine. Ils peuvent porter des collisions, des chemins ou des déclencheurs. Le sens d'un calque est celui que lui donne votre programme. Choisissez le calque dans la liste **Layer**, où chacun a sa couleur, puis utilisez les quatre outils de calque : peindre, effacer, remplir et rectangle. Le bouton gauche pose une cellule et le bouton droit l'efface. La liste à côté affiche le calque courant, tous les calques en petits carrés, ou aucun. Le menu **Layers...** génère un calque depuis les tuiles cochées (toutes les cellules qui en contiennent une), inverse ou vide le calque, et charge ou enregistre un fichier `.LAY`. Les calques suivent la carte quand vous la redimensionnez, et annuler et rétablir les rendent avec les tuiles.

Un fichier `.LAY` suit le format de MAPED : largeur, hauteur, puis un octet par cellule, avec un bit par calque. Il est enregistré à côté de la carte (`LEVEL.LVL` donne `LEVEL.LAY`) et rechargé avec elle. Un programme le lit avec `import`, comme la carte.

### 9.3. Bitmap editor

Le bitmap editor travaille sur un `.BMP` de 400×240 et son `.PAL`. Il a les mêmes outils que le sprite editor, appliqués à toute l'image.

![Bitmap editor : toute la zone 400x240, palette, grille guide](img/05_bitmap_editor.png)

- Il a une palette de 16 couleurs et une grille guide de 16×16.
- Une image peut être importée avec ajustement, tramage et palette optimisée.
- Une image peut être collée depuis le presse-papiers. L'éditeur exporte en PNG.

Le groupe **Layers** tient une liste de calques. Le premier est le fond. Les commandes sont nouveau, dupliquer, supprimer, monter, descendre, fusionner vers le bas et aplatir. Cochez un calque pour l'afficher ou le masquer, et double-cliquez dessus pour le renommer. Les outils dessinent sur le calque en cours. Au-dessus du fond, la gomme fait des pixels transparents (le damier apparaît) et la pipette prend la couleur visible. Sélection, déplacement et collage agissent sur le calque. Chaque changement des calques est une étape d'annulation.

L'enregistrement écrit le résultat des calques. Le `.BMP` contient l'image fusionnée, qui est ce que lit la machine. `NOM.LAYERS.json`, à côté, garde les calques : le fichier se rouvre avec eux tant que le fichier d'image n'a pas été modifié par un autre outil. La machine ignore `NOM.LAYERS.json`.

*Import > Picture on a new layer...* (ou *Clipboard picture on a new layer*) place un PNG, GIF, ICO, IFF, Koala... sur un calque à part. L'image est ajustée au canevas, et ce qu'elle ne couvre pas reste vide. Vous composez ainsi une image avec plusieurs images, puis vous les déplacez avec l'outil Select. L'image garde la palette actuelle, ou construit les 16 meilleures couleurs, ce qui change aussi les autres calques.

*Canvas size* règle la taille de l'image. Les choix sont le bitmap Micro-8 (400×240), une icône (tailles officielles seulement : 16, 24, 32, 48, 64, 128, 256 ou 512), un sprite, une tuile, ou une taille quelconque jusqu'à 1024. Il règle aussi la transparence du fond.

Paint ouvre et enregistre les fichiers ICO, PNG, GIF, TGA, PCX et Amiga IFF, et ouvre les images C64 Koala et ZX Spectrum. Un ICO est écrit avec les tailles officielles (16, 24, 32, 48, 64, 128, 256) qui tiennent dans l'image, et les tailles du fichier ouvert sont gardées. Une image qui n'est pas carrée est centrée sur un carré. Un ICO s'arrête à 256, et une icône de 512 s'enregistre donc en PNG. La transparence est gardée. Seule une image de 400×240 s'enregistre en `.BMP` Micro-8. Tout ce qui est ouvert est converti dans les 16 couleurs de 3 bits du Micro-8, et l'enregistrement écrit cette version. Utilisez Export pour garder le format d'origine.

**Export for other systems...** écrit l'image dans n'importe quel format du §8 (PNG, GIF, TGA, PCX, JPEG, ICO avec les tailles cochées, Amiga IFF, C64, ZX Spectrum, NES, Game Boy, SNES, Mega Drive, Master System), avec un avertissement sur ce qui sera perdu.

### 9.4. Sound editor

Le sound editor travaille sur une banque de 10 instruments YM2612. Un instrument est un fichier `.INS` de 54 octets, et un préréglage du synthé numérique est un fichier `.SYN` de 16 octets.

![Sound editor : schéma de l'algorithme FM, enveloppes des opérateurs, clavier de test](img/06_sound_editor.png)

- L'éditeur a les 54 paramètres d'un instrument. Chacun des 4 opérateurs a detune, multiplicateur, niveau total, rate scaling, attaque, AM, decay, sustain rate, sustain level et release.
- L'algorithme est montré par un schéma, avec les porteuses en rouge. À côté se trouvent le feedback, le LFO et les opérateurs actifs.
- Chaque opérateur a une courbe d'enveloppe. Le clavier de test se joue à la souris ou avec les touches Z S X D C V… et Q 2 W 3 E R…, et sonne aussitôt par Nuked-OPN2. La forme d'onde et le spectre du son sont affichés.
- Les commandes sont copier, coller, initialiser, hasard et mutation. Un `.INS` peut être chargé dans un emplacement, et une banque fait 10 fichiers.
- L'onglet du synthé numérique a les oscillateurs, la batterie DPCM (20 sons), les enveloppes, le LFO, le filtre SVF, les gains et le panoramique, et les 16 registres de 0x1110. Le préréglage s'enregistre en `.SYN` (16 octets, format propre au studio).

### 9.5. Wave editor

Le wave editor travaille sur des fichiers `.wav`. Il montre la forme d'onde avec une sélection, un zoom, un défilement et une vue du spectre.

![Wave editor : forme d'onde, sélection, vue spectrale](img/07_wave_editor.png)

- Les commandes d'édition sont couper, copier, coller, supprimer, rogner, silence, inverser, gain, normaliser, fondus, retrait de la composante continue et mono.
- L'éditeur a aussi le ré-échantillonnage (8-48 kHz), l'écrêtage en N bits (la batterie DPCM du synthé est en 4 bits), des générateurs de signaux, la lecture en boucle et l'export WAV.

Le bouton d'envoi de l'éditeur de sons transforme un instrument FM ou un son du synthé numérique en sample. Il demande la note, la durée de la tenue, la durée du son entier et le format d'ouverture : PCM à 44,1, 32 ou 16 kHz, ou converti en DPCM du Micro-8 (voir ci-dessous). Tools > Sound of this Run alimente l'éditeur de waves de la même façon, avec le son d'un programme.

Le DPCM Micro-8 (4 bits) est le format de la batterie de la machine. Le son est ré-échantillonné à la fréquence du kit (32 kHz, ou 16 kHz pour les grosses caisses), mis en mono et normalisé, puis transformé en codes de 4 bits. Chaque code est un des 16 pas que le matériel ajoute à un accumulateur de 8 bits, et l'accumulateur est le signal. Ce que l'éditeur montre et joue ensuite est donc ce que les codes donnent à l'oreille. Le rapport signal sur bruit est affiché, et Annuler redonne l'original. **Enregistrer en `.DPC`** écrit les codes, deux par octet, le fort d'abord, sans en-tête. Un `.DPC` se rouvre dans l'éditeur de waves à 32 kHz (utilisez Resample pour une grosse caisse). La batterie de la machine est dans la ROM du FPGA, et aucun programme n'y charge donc un `.DPC`. Le fichier vous donne le format, pour votre propre lecteur ou vos outils.

### 9.6. Tracker

Le tracker est le séquenceur musical intégré du Micro-8. Un projet est un seul fichier `.M8S`, compressé comme sur C64 : les pistes sont des listes d'événements, et les pistes répétées ou transposées sont stockées comme des références. Le format est décrit dans la documentation du Tracker.

![Tracker : grille de pattern, liste d'instruments, un effet glide (G) sur FM1](img/08_tracker.png)

- Il y a 8 pistes : 6 voix FM, une piste de batterie et d'oscillateur « DRM », et une piste « SYN ».
- Une cellule contient une note, un instrument et une vélocité. Un pattern a de 16 à 256 pas (des blocs sont réclamés et libérés).
- Un morceau est une séquence de patterns transposables, et il peut boucler. La vue est par page ou continue. Pendant la lecture du morceau, la grille suit le pattern qui joue. En choisir un autre à la main l'affiche jusqu'à l'entrée suivante.
- Le bandeau **SONG** a une carte par entrée, sur 2 rangées de 16, comme les banques d'un Elektron. Le pattern s'y lit en banque (`A01`…`D16`, 16 patterns par banque) avec son numéro en hexadécimal. Une entrée qui se répète est une seule carte marquée « ×N », ce qui est le REP d'Elektron. Utilisez `Ctrl`+molette ou le bouton de copie pour ajouter ou retirer une répétition, et le clic droit pour un nombre exact. La carte qui joue indique la répétition en cours (« 2/3 »). Au-delà de 32 cartes, il y a des boutons de page (« 0-31 », « 32-63 »…). La page suit la lecture, et survoler un bouton de page en glissant une carte ouvre cette page. Sur une carte, la molette change le pattern, `Maj`+molette transpose, un glisser déplace la carte avec ses répétitions, et un double-clic joue à partir de là.
- L'édition est dans le style d'OctaMED. Sélectionnez une plage avec Maj+flèches ou la souris, puis transposez-la, copiez-la, coupez-la ou collez-la, inversez-la, étendez-la ou réduisez-la, ou donnez-lui une vélocité fixe, en rampe ou aléatoire.
- Chaque piste a un oscilloscope. Cliquez sur une piste pour la rendre muette, et double-cliquez pour l'écouter seule. Les deux agissent aussitôt, et la note en cours est coupée.
- Pendant la lecture d'un pattern, en choisir un autre le joue tout de suite, au même pas de la mesure, sans attendre la fin du pattern. C'est le saut direct des Elektron. Les trackers et le lecteur embarqués font de même sur la machine.

Les générateurs sont les rythmes euclidiens, les polyrythmies, 20 préréglages de batterie, des presets de basse, de pad, d'arpège et aléatoires, et 12 presets FM. Ils n'écrivent que des notes, et ce qu'ils produisent est donc entièrement compatible avec la machine réelle.

Les effets Studio sont arpège, retrigger, delay, cut, probabilité, LFO YM, swing, glide et longueurs de piste. Ils ne s'entendent que dans Studio et peuvent être désactivés. La lecture sur la machine reste celle du tracker embarqué. Le tracker exporte en MIDI, en WAV et en pistes séparées (stems). `.EXT.json` est un fichier annexe pour les longueurs de pattern et les effets, et la machine ne le lit pas.

Le menu d'export écrit aussi deux sortes de fichiers pour un autre système, en plus de WAV, stems et MIDI (un fichier, ou un par piste). La première contient les événements de notes du morceau, en JSON ou en CSV : le tempo, les pistes, les instruments FM en champs nommés, et chaque note avec son instant, sa durée, sa note MIDI et sa hauteur en Hz. Les arpèges et les autres effets y sont déjà écrits comme des notes. La seconde est un fichier VGM, qui contient chaque écriture de registre du YM2612 des six pistes FM, avec un point de boucle. Il se joue tel quel sur une Mega Drive ou dans n'importe quel lecteur de VGM. Le guide *Porter une musique du tracker Micro-8 vers un autre système* (`PORTING_MUSIC_fr.md`) dit ce que contient chaque fichier et comment s'en servir. Il contient la carte des registres du YM2612 et une recette pour la Mega Drive, la NES, le C64, la Game Boy, l'Amiga et les moteurs de jeu.

Les fichiers ont été comparés à ceux des deux versions du tracker embarqué et du lecteur, et ils sont identiques. Un projet fait dans Studio s'ouvre inchangé sur la machine réelle, et un projet de la machine s'ouvre inchangé dans Studio.

### 9.7. Screen designer

Le screen designer édite les fichiers `.SCR`. C'est un éditeur générique pour l'écran de texte 80×40, avec ses glyphes et ses couleurs, dans le style des outils système (SPRITED, SOUNDED, MAPED).

![Screen designer : palette de glyphes, barre papier/encre, outils de dessin](img/09_screen_designer.png)

- La palette de glyphes contient les 256 glyphes de la police de la machine. La barre de couleurs papier et encre utilise la palette de texte par défaut de la machine.
- Les outils sont peindre, cadre, cercle, remplir et écrire, avec une pipette, un zoom et annuler/rétablir. Écrire fonctionne comme une machine à écrire : un clic place un curseur, puis vous tapez.
- `Ctrl+←/→` fait défiler la couleur d'encre, et `Ctrl+↑/↓` la couleur de papier.

Un fichier `.SCR` fait 6400 octets : 3200 glyphes, puis 3200 couleurs. N'importe quel programme Lofi l'affiche avec `import(nom,0x1200,6400)`. Un fichier corrompu est refusé au chargement.

### 9.8. Bibliothèque Micro-8

Edit > Insert Micro-8 Library... colle dans le programme courant des fonctions Lofi prêtes à l'emploi. Sur la machine, ces fonctions lisent et écrivent les fichiers produits par les éditeurs de Studio. Elles viennent de `lib/M8LIB.SRC`. Lofi n'a pas de `#include` et compile en une passe. Les blocs cochés, plus ceux dont ils ont besoin, sont donc insérés après les commentaires d'en-tête, dans l'ordre de la bibliothèque. Un bloc déjà présent dans le programme n'est pas recopié, et une seule annulation retire l'insertion.

| Bloc | Fonctions | Fichier |
|---|---|---|
| `pal` | `loadPal` / `savePal` | `.PAL` 48 octets (16 R, 16 V, 16 B, 0-7) vers une adresse de palette |
| `bitmap` | `loadBitmap` / `saveBitmap` | `.BMP` 48000 octets, page bitmap affichée (0x2F05) |
| `sprites` | `loadSprites` / `saveSprites` | `.SPR`, 256 octets par sprite, à partir d'un numéro |
| `tiles` | `loadTiles` / `saveTiles` | `.TLS`, 128 octets par tuile 16x16 |
| `level` | `loadLevel` / `saveLevel` | `.LVL`, un numéro de tuile par case, dans un tableau d'octets |
| `screen` | `loadScreen` / `saveScreen` | `.SCR` 3200 glyphes + 3200 couleurs (celle du Screen designer) |
| `song` | `songLoad` / `songStart` / `songTick` / `songStop` | projet tracker `.M8S`, joué par le coeur du PLAYER |

Toutes ces fonctions renvoient `true` en cas de succès (`_fError` à 0). Un `.SCR` abîmé est refusé. La fin de `M8LIB.SRC` (`//@main`) est un auto-test à lancer tel quel (F5). Il écrit puis relit chaque type de fichier, essaie ceux des blocs de jeu ci-dessous qui n'ont besoin ni de manette ni de son, et joue `NEWSONG.M8S` s'il existe.

Le même menu propose des blocs de jeu, pour le code que presque tout jeu récrit. Lofi n'a pas de structures, et leurs données sont donc dans des tableaux globaux. Chaque nom commence par le préfixe de son bloc (`pad`, `tm`, `st`, `lay`, `phys`, `ent`, `hud`, `sfx`), pour ne pas entrer en conflit avec les vôtres.

| Bloc | Fonctions | Ce qu'il fait |
|---|---|---|
| `pad` | `padRead` / `padDown` / `padHit` / `padUp` | la manette avec ses fronts. Appelez `padRead()` une fois par image, puis testez un masque (A 1, B 2, Select 4, Start 8, Haut 16, Bas 32, Gauche 64, Droite 128). `padHit` n'est vrai que sur l'image où un bouton s'enfonce |
| `timer` | `tmSet` / `tmTick` / `tmDone` / `tmEvery` | 8 minuteries en images. `tmEvery(i,12)` est vrai une fois toutes les 12 images, pour une cadence de tir ou un générateur |
| `state` | `stGo` / `stTick` / `stIs` | l'état du jeu (titre, partie, fin) dans `st`, et le nombre d'images qu'il dure dans `stAge` |
| `layer` | `layLoad` / `layCell` / `layPoint` / `layBox` / `layFind` / `layCount` / `layX` / `layY` | collisions et placement d'après le `.LAY` d'une carte de 25 x 15 (`layCell(col,row)` donne les bits de calques d'une case). `layBox(px,py,12,10,24,24,1)` demande si une boîte de 24 x 24 dans un sprite placé en `px,py` touche le calque 0 (hors de l'écran compte comme un mur). `layFind(2,0)` est la première case du calque 1, et `layX`, `layY` donnent la position de sprite qui centre un sprite sur une case |
| `phys` | `physPlace` / `physStep` / `physJump` / `physTouch` / `physBox` / `physBlocked` / `physRebound` | gravité, sauts, murs et rebonds pour des sprites sur un calque du `.LAY` (il amène `layer`). Un corps est un sprite de 0 à 31, sa position et sa vitesse sont en 1/16 de pixel (`physX[i]/16` est la position de `sprPos`). `physStep(i,mask)` applique la gravité et la traînée, puis déplace le corps pixel par pixel et l'arrête aux cases des calques de `mask`. Le corps ne traverse jamais un mur, quelle que soit sa vitesse, et `physGnd[i]` dit s'il repose sur quelque chose. `physJump(i,88)` saute de 38 pixels, depuis le sol seulement. `physTouch(i,mask)` dit si le corps recouvre un calque (pièces, pointes). `physBox` règle la boîte qui heurte les murs. `physGrav`, `physFall`, `physDrag` et `physBounce` (0 à 16) sont de simples globales, et `physGrav=0` donne un jeu vu de dessus qui glisse le long des murs. `physBlocked` et `physRebound` sont ses aides. Il n'y a ni pentes ni plateformes mobiles : un corps ne rencontre que des cases entières. `Examples/OS/BSMCODE/GRAVITY/GRAVITY.SRC` est un jeu fait avec ce bloc. Un robot marche, saute et vole à travers sept pièces, chacune avec sa gravité (terre, lune, lourd, glace, ressorts, une tempête qui change le monde, l'espace sans aucune). Il prend les cellules d'énergie, évite des drones faits avec la table d'entités de la section 9.11 et rejoint la sortie. Son tutoriel est sur le site web |
| `ent` | `entNew` / `entKill` / `entStep` / `entTouch` / `entClear` / `entCount` | tirs et ennemis en réserve de sprites, chacun avec une vitesse. `entNew(1,4,2,x,y,7,0)` prend le premier sprite libre de 1 à 4, `entStep` les déplace tous, `entTouch(0,5,8)` est le premier vivant parmi les sprites 5 à 12 qui touche le sprite 0 |
| `hud` | `hudFill` / `hudPrint` | du texte avec sa couleur, puisque `print` peint en noir sur rien. La couleur vaut fond * 16 + lettres |
| `sfx` | `sfxPlay` / `sfxTick` | un son court sur la voix FM 5, coupé après le nombre d'images donné |

Cette boucle déplace un guerrier qui marche et lance des haches. Elle demande que `pad`, `timer` et `ent` soient cochés :

```c
int hx=100;
int hy=200;
sprPos(0,hx,hy);
while(_keyDwn!=12) {                             // until ESC
	padRead();
	tmTick();
	if(padDown(0b10000000)) hx+=3;               // right
	if(padDown(0b01000000)) hx-=3;               // left
	if(padHit(0b00000001)&&tmDone(0)) {          // A: a shot in sprites 1 to 4, one every 10 frames at most
		entNew(1,4,2,hx,hy,7,0);
		tmSet(0,10);
	}
	entStep(1,4);
	for(int i=1;i<5;i++) {
		if(entOn[i]&&entX[i]>850) entKill(i);    // gone off the right side
	}
	sprPos(0,hx,hy);
	vSync();
	sprUpdt();
}
```

Un jeu de plateformes utilise la même boucle avec `pad` et `phys` cochés. Le calque 0 de `LEVEL.LAY` sert de sol et de murs :

```c
layLoad("LEVEL.LAY");
physPlace(0,100,100);
while(_keyDwn!=12) {                             // until ESC
	padRead();
	physVx[0]=0;
	if(padDown(0b10000000)) physVx[0]=40;        // right: 2.5 pixels a frame
	if(padDown(0b01000000)) physVx[0]=-40;       // left
	if(padHit(0b00000001)) physJump(0,88);       // A: 38 pixels high, only from the ground
	physStep(0,1);                               // gravity and walls: layer 0
	vSync();
	sprUpdt();
}
```

Les tests de collision voient l'image du dernier `sprUpdt()`. Une chose tuée va en 0,0, où les sprites cachés se touchent tous. C'est pourquoi `entTouch` ne regarde que les vivantes. `Affichage > Superpositions` le montre (section 7.2).

### 9.9. Projets

File > Project contient les commandes de projet. Un projet est un dossier de la carte SD qui contient un programme et ses assets. Un petit manifeste JSON, `NOM.M8P`, le décrit. Le manifeste a un nom 8.3 et peut donc aller sur la carte avec les autres fichiers. Il garde le programme principal, les fichiers du projet, les onglets ouverts, l'onglet courant et le réglage X1.

- **New Project...** demande le dossier et le nom (1 à 8 lettres, chiffres ou `_`). Il crée `NOM.SRC` s'il n'existe pas, et les assets déjà présents dans le dossier rejoignent le projet.
- **Open Project...** (`Ctrl+Maj+O`) rouvre les onglets et le mode X1. Au démarrage, Studio rouvre le projet qui était ouvert à la fermeture.
- **Save Project** (`Ctrl+Alt+Maj+S`) enregistre tous les fichiers ouverts et le manifeste. Un fichier ouvert depuis le dossier du projet rejoint le projet, et **Add Current File to Project** ajoute le fichier au premier plan. Un nouveau fichier est proposé par défaut dans le dossier du projet.
- **Close Project** ferme seulement les onglets du projet.
- **Check Project** liste ce que la vraie machine refuserait : les noms qui ne sont pas en 8.3 pour sa FAT32, les erreurs de compilation, le code au-delà du segment de 32 Ko et les fichiers du projet manquants. Il liste aussi les fichiers que le programme nomme dans ses textes et qui ne sont pas dans le dossier. Ce n'est qu'une note, car le programme peut les écrire lui-même.
- **Export Project to SD Card...** copie le manifeste, le programme et ses fichiers dans `CARTE/DOSSIER/`. Il demande avant de remplacer un fichier. **Send Project to Machine...** fait la même chose par MIDI (§9.10).
- **Tools > Write System to SD Card...** écrit la carte livrée avec Studio (fichiers système, exemples et leurs programmes compilés) sur une vraie carte SD pour la machine. Un résumé liste les fichiers nouveaux, remplacés et identiques avant d'écrire. Le presse-papiers et l'annulation de la machine déjà présents sur la carte sont conservés. La cible doit être un lecteur amovible, jamais un disque fixe ni le dossier de Studio.

`F5` avec un éditeur d'asset au premier plan lance le programme du projet.

Le dossier du projet doit être sous la racine de l'arbre Files (la carte émulée), pour que les chemins du programme se résolvent comme sur la machine. Si ce n'est pas le cas, la racine remonte au dossier parent du projet.

Le panneau **Assets**, dans la colonne de gauche, liste tous les fichiers du projet et tous ceux que nomment ses sources. Les fichiers sont groupés par genre : code, sprites, tuiles et cartes, images, palettes, sons, musique et données. Un double clic ouvre un fichier dans l'éditeur fait pour lui. Sans projet, le panneau montre les fichiers du programme au premier plan :

- les noms écrits dans sa source (`"HERO.SPR"`, `songLoad("TUNE")`, `#include "game.h"`),
- leurs compagnons (les palettes d'un jeu de sprites, les calques et les tuiles d'une carte),
- les fichiers qui portent le nom du programme.

Un fichier que la source nomme et qui n'est pas sur le disque est listé en rouge, comme manquant. Le panneau lit tous les formats que Studio ouvre. Une colonne *Details* dit ce que contient chaque fichier (3 sprites, un bitmap 400 x 240, les tailles d'une icône, 133 BPM, la durée d'un wave...), et les images (bitmaps, sprites, tuiles, PNG, ICO, IFF, Koala...) ont une vignette. Le bouton dossier passe la liste à tous les fichiers que Studio ouvre dans le dossier du projet ou du programme, sous-dossiers compris (3 niveaux, 400 fichiers).

### 9.10. Transfert avec la machine (MIDI)

Tools > Transfer with Machine... envoie, récupère et liste les fichiers de la carte SD d'un vrai Micro-8, par ses prises MIDI et n'importe quelle interface USB-MIDI. La machine doit exécuter `LINK.SRC` (`lib/LINK.SRC`).

1. Copiez `LINK.SRC` sur la carte, avec le bouton **Copy LINK.SRC to the SD Card** ou à la main, et lancez-le sur la machine.
2. Reliez le MIDI OUT du PC au MIDI IN du Micro-8, et le MIDI OUT du Micro-8 au MIDI IN du PC.
3. Choisissez le port de sortie et le port d'entrée, puis appuyez sur **Test Connection**.
4. Utilisez **List**, **Send Files...**, **Send Project** ou **Fetch Selected...**. List montre un dossier de la carte, et un double-clic entre dans un dossier. Send Project copie le projet dans son `/DOSSIER` sur la carte, sous-dossiers compris.

Sans la machine, choisissez **Emulator** et appuyez sur **Start LINK in the Emulator**. Tout fonctionne alors de la même façon avec l'émulateur.

Le débit est d'environ 1,3 Ko/s, et une image de 48 000 octets prend donc 40 s environ. Un fichier peut faire 64 Ko au plus et doit avoir un nom 8.3. Un fichier reçu ne remplace la cible qu'une fois complet, et une coupure n'abîme donc jamais la cible.

Le clavier MIDI choisi dans Tools > MIDI Input joue aussi dans le programme en cours, comme sur la machine.

### 9.11. Table d'entités

Un jeu déplace toujours les mêmes quelques sortes de choses, comme des ennemis, des tirs et des objets. Chaque sorte demande le même code : une réserve de sprites, une façon de bouger, des coups et une animation. **Tools > New Entity table** (ou un fichier `NOM.ENT`) liste les sortes dans un tableau, une ligne chacune. Studio écrit alors ce code pour vous, au-dessus des blocs `ent`, `layer` et `phys` de la bibliothèque (section 9.8).

| Colonne | Ce qu'elle règle |
|---|---|
| Name | le nom de la sorte, une lettre minuscule puis des lettres ou des chiffres. Les noms de ses fonctions commencent par lui (`ghost` donne `ghostSpawn`, `ghostUpdate`...) |
| First sprite, Sprites | la plage de sprites qu'elle possède, qui est aussi le maximum qui peut exister en même temps. Les sprites 5 à 12 sont 5 et 8. Deux sortes ne partagent jamais un sprite |
| Image, Frames, Every | le numéro d'image dans le `.SPR`, le nombre d'images parcourues à partir de là, et le nombre d'images d'écran entre deux d'entre elles |
| Kind | comment elle bouge, voir plus bas |
| Speed | des pixels par image |
| Walls | les calques du `.LAY` qui l'arrêtent, en somme : 1 est le calque 0, 2 le calque 1, 4 le calque 2, 8 le calque 3 et ainsi de suite jusqu'à 128 pour le calque 7 |
| Hits | les coups qu'il faut pour en tuer un |
| Box x,y,w,h | la boîte qui heurte les murs, dans le sprite (largeur et hauteur jusqu'à 32). La boîte réglée dans l'éditeur de sprites est celle de `isSprSpr` pour les contacts, et celle-ci sert aux murs |
| Place on layer | en met un sur chaque case de ce calque au début de la partie, autant qu'il a de sprites (coffres, générateurs). Avec none, le programme les fait apparaître |
| Face | tourne le sprite vers la gauche quand il va vers la gauche |

La colonne Kind prend l'une de ces valeurs :

- **static** reste où elle est et s'anime (objets, générateurs).
- **walker** marche dans la direction donnée et fait demi-tour aux murs.
- **chaser** marche vers `entTargetX`, `entTargetY` et glisse le long des murs, comme les fantômes du tutoriel.
- **shot** vole droit et disparaît à un mur ou au bord de l'écran.
- **faller** tombe sous la gravité, marche et fait demi-tour aux murs. Il utilise le bloc `phys`, avec une seule boîte de murs pour tous ses corps.

Les murs sont les cases des calques donnés dans la colonne Walls. Le bord de l'écran arrête toujours un walker, un chaser, un shot ou un faller.

Pour une sorte appelée `ghost`, Studio écrit ces fonctions :

| Fonction | Ce qu'elle fait |
|---|---|
| `ghostSpawn(x,y,dx,dy)` | un nouveau dans le premier sprite libre, à la position `sprPos` `x,y`, et pour les sortes qui bougent, dans la direction `dx,dy` (chacun -1, 0 ou 1) à sa vitesse. Elle renvoie le numéro du sprite, ou -1 quand tous servent |
| `ghostUpdate()` | déplace et anime chaque fantôme qui existe (`entitiesUpdate()` l'appelle) |
| `ghostHit(i)` | un coup sur le fantôme `i`. Elle renvoie vrai si c'était le dernier et que le fantôme a disparu |
| `ghostTouch(s)` | le premier fantôme qui touche le sprite `s`, ou -1 (un sprite du héros, une hache) |
| `ghostCount()`, `ghostClear()` | combien existent, et les retirer tous |
| `ghostPlace()` | un sur chaque case de son calque (`entitiesPlace()` l'appelle) |

Studio écrit aussi `entitiesUpdate()`, `entitiesClear()` et `entitiesPlace()`, qui font la même chose pour chaque sorte du tableau.

Pour utiliser le tableau :

1. Remplissez le tableau et enregistrez-le sous `GAME.ENT` à côté de `GAME.SRC`, ou dans le projet.
2. Cliquez sur **Generate into the program**, ou choisissez Tools > Generate Entities into the Program. Studio ajoute les blocs dont le tableau a besoin quand ils manquent, et écrit le code entre deux lignes repères, `//@entities begin` et `//@entities end`.
3. Au début d'une partie, appelez `layLoad("LEVEL.LAY")`, `entitiesClear()` et `entitiesPlace()`.
4. À chaque image, réglez `entTargetX` et `entTargetY` s'il y a des chasers, appelez `entitiesUpdate()`, puis `sprUpdt()`.

Le code entre les repères appartient à Studio. Pour le changer, changez le tableau et générez de nouveau, sans jamais modifier le code lui-même. Tout ce qui est hors des repères reste comme c'était, une seule annulation reprend tout le changement, et générer deux fois ne change rien.

Voici le tableau de DUNGEON HUNT :

| Name | First sprite | Sprites | Image | Frames | Every | Kind | Speed | Walls | Hits | Box x,y,w,h | Place on layer | Face |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| axe | 1 | 4 | 2 | 2 | 4 | shot | 7 | 1 | 1 | 23,20,2,2 | none | no |
| ghost | 5 | 8 | 4 | 2 | 8 | chaser | 2 | 1 | 1 | 12,10,24,24 | none | yes |
| generator | 13 | 2 | 6 | 2 | 8 | static | 0 | 0 | 3 | 12,10,24,24 | 2 | no |
| chest | 15 | 8 | 8 | 2 | 16 | static | 0 | 0 | 1 | 12,10,24,24 | 1 | no |
| apple | 23 | 2 | 10 | 1 | 1 | static | 0 | 0 | 1 | 12,10,24,24 | 3 | no |

Voici la boucle principale d'un jeu qui l'utilise, avec `sprites`, `pad` et `timer` cochés :

```c
loadSprites("HUNT.SPR",0);
layLoad("HUNT.LAY");
entitiesClear();
entitiesPlace();
int hx=72;
int hy=68;
sprPos(0,hx,hy);
while(_keyDwn!=12) {                             // until ESC
	padRead();
	tmTick();
	if(padDown(0b10000000)) hx+=3;               // right
	if(padDown(0b01000000)) hx-=3;               // left
	if(padHit(0b00000001)&&tmDone(0)) {          // A: an axe flies to the right, one every 12 frames
		axeSpawn(hx,hy,1,0);
		tmSet(0,12);
	}
	if(tmEvery(1,100)) ghostSpawn(entX[13],entY[13],0,0);        // a generator sends a ghost every 100 frames
	entTargetX=hx;                               // the ghosts walk to the warrior
	entTargetY=hy;
	entitiesUpdate();
	for(int a=1;a<5;a++) {
		if(entOn[a]) {
			int g=ghostTouch(a);                 // an axe that touches a ghost kills both
			if(g>=0) {
				ghostHit(g);
				axeHit(a);
			}
		}
	}
	sprPos(0,hx,hy);
	vSync();
	sprUpdt();
}
```

La machine compte 1 pour chaque fonction et chaque paramètre, et refuse un programme au-dessus de 254. L'éditeur dit combien le tableau en utilise, et refuse un tableau qui serait déjà trop à lui seul. Le tableau est un fichier de Studio, et la machine ne le lit jamais.

## 10. Petites fenêtres

Chaque éditeur et chaque panneau s'adapte à une fenêtre étroite au lieu d'être coupé. Les barres d'outils passent sur plusieurs lignes, l'éditeur de sons empile ses zones (voix, opérateurs, clavier, oscilloscope) selon la largeur, et les panneaux du bas défilent. `Ctrl+Maj+M` (Focus Mode) masque tous les panneaux pour gagner de la place.

## 11. Limites connues

Le débogueur travaille ligne par ligne, une instruction à la fois. Un `for(a;b;c)` ne s'arrête pas sur ses trois parties séparément.

## Annexe A. Raccourcis clavier

| Action | Touche |
|---|---|
| Nouveau, ouvrir, enregistrer, enregistrer sous, tout enregistrer | `Ctrl+N`, `Ctrl+O`, `Ctrl+S`, `Ctrl+Shift+S`, `Ctrl+Alt+S` |
| Ouvrir un exemple | `Ctrl+Shift+E` |
| Fermer l'onglet, détacher l'éditeur | `Ctrl+W`, `Ctrl+Shift+D` |
| Ouvrir un projet, enregistrer le projet | `Ctrl+Shift+O`, `Ctrl+Alt+Shift+S` |
| Annuler, rétablir | `Ctrl+Z`, `Ctrl+Y` |
| Couper, copier, coller, tout sélectionner | `Ctrl+X`, `Ctrl+C`, `Ctrl+V`, `Ctrl+A` |
| Chercher, remplacer, suivant, précédent | `Ctrl+F`, `Ctrl+H`, `F3`, `Shift+F3` |
| Chercher dans les fichiers, aller à la ligne | `Ctrl+Shift+F`, `Ctrl+G` |
| Commenter, dupliquer la ligne, supprimer la ligne | `Ctrl+/`, `Ctrl+D`, `Ctrl+Shift+K` |
| Déplacer des lignes | `Alt+Up`, `Alt+Down` |
| Indenter, désindenter une sélection | `Tab`, `Shift+Tab` |
| Complétion | à la frappe, ou `Ctrl+Space` |
| Aller à la définition, renommer, mettre en forme | `F12` (ou `Ctrl+clic`), `Ctrl+R`, `Ctrl+Alt+L` |
| Signets : basculer, suivant, précédent | `F2`, `Ctrl+F2`, `Ctrl+Shift+F2` |
| Zoom de l'éditeur | `Ctrl+molette`, `Ctrl+=`, `Ctrl+-` |
| Préférences | `Ctrl+,` |
| Mode concentration (masque tous les panneaux) | `Ctrl+Shift+M` |
| Exécuter, exécuter sans points d'arrêt | `F5`, `Ctrl+F5` |
| Arrêter, relancer, pause, continuer | `Shift+F5`, `Ctrl+Shift+F5`, `F6`, `F8` |
| Pas à pas sur, dans, hors | `F10`, `F11`, `Shift+F11` |
| Basculer un point d'arrêt | `F9` (ou clic dans la gouttière) |
| Vérifier le programme | `Ctrl+Shift+B` |
| Montrer ou cacher les superpositions de l'écran | `F7` |
| Convertisseur d'images | `Ctrl+Shift+I` |
| Le manuel de la machine | `F1` |

La manette de la machine émulée est sur les flèches, `Z` (A), `X` (B), `Enter` (Start) et `Tab` (Select), et *Exécution > Touches de la manette* change ces touches. Dans les éditeurs, `Ctrl+Z` et `Ctrl+Y` annulent et rétablissent, `Ctrl+C`, `Ctrl+X` et `Ctrl+V` copient, coupent et collent, et `Ctrl+S` enregistre. Le tracker a ses propres touches, données par ses infobulles : `Space` joue, les rangées du clavier jouent des notes, et `,` et `.` changent de pattern.

## Annexe B. Formats de fichiers

Studio lit et écrit les fichiers de la machine dans le format de la machine : un fichier enregistré dans Studio s'ouvre sur la console, et un fichier de la console s'ouvre dans Studio. Le tableau liste aussi les fichiers que seul Studio utilise, et les fichiers d'autres systèmes.

| Fichier | Taille et organisation |
|---|---|
| `.SRC` | texte source Lofi, un octet par caractère (Latin-1). Fins de ligne conservées telles quelles. |
| `.BIN` | bytecode compilé, fait par la commande `compile` de la machine |
| `.PAL`, `.PLA`, `.PLB` | 48 octets : 16 rouges, 16 verts, 16 bleus, valeurs de 0 à 7. `.PAL` est une palette de tuiles ou de bitmap, `.PLA` et `.PLB` les palettes de sprites A et B |
| `.SPR` | 256 octets par sprite : 252 octets de pixels (24 x 21, 4 bits par pixel, deux pixels par octet avec celui de gauche dans le quartet de poids fort, ligne par ligne), puis 4 octets pour la boîte de collision : x1, y1, x2, y2 en pixels de sprite |
| `.TLS` | 128 octets par tuile (16 x 16, 4 bits par pixel comme ci-dessus) ; jusqu'à 256 tuiles. Studio lit aussi un fichier précédé d'une palette de 48 octets |
| `.LVL`, `.MAP` | la carte : largeur (2 octets, petit boutiste), hauteur (2 octets), puis un octet par cellule, le numéro de tuile. Un fichier sans l'en-tête de 4 octets est lu comme une grille brute (Studio demande sa largeur) |
| `.LAY` | les calques d'une carte, même en-tête que `.LVL`, puis un octet par cellule, **un bit par calque** (le bit 0 est le calque 0, jusqu'à 8 calques) |
| `.BMP` | 48000 octets : l'image de 400 x 240, 4 bits par pixel |
| `.SCR` | 6400 octets : 3200 glyphes puis 3200 couleurs (quartet haut papier, quartet bas encre) de l'écran de texte 80 x 40, suivis de 2 octets de somme de contrôle (Fletcher-16) |
| `.INS` | 54 octets : un instrument YM2612 |
| `.SYN` | 16 octets : les registres du synthé numérique (format propre à Studio) |
| `.M8S` | un projet de tracker : commence par `M8S1`, puis les réglages du morceau, les patterns (pistes en listes d'événements, pistes répétées ou transposées stockées en références) et la banque d'instruments |
| `.DPC` | DPCM Micro-8 brut : codes de 4 bits, deux par octet, le fort en premier, 32 kHz ou 16 kHz |
| `.WAV` | audio PCM |
| `.EXT.json`, `.NOTES.json` | compagnons propres à Studio d'un `.M8S` : longueurs de patterns et effets, notes de pas. La machine les ignore |
| `.LAYERS.json` | compagnon propre à Studio d'une image de Paint : ses calques (zlib, base64), leurs noms, leur visibilité et la palette, et l'empreinte du fichier d'image auquel ils correspondent. La machine l'ignore |
| `.events.json`, `.events.csv`, `.vgm` | exports du tracker pour un portage : événements de notes (§9.6), et un fichier VGM 1.50 des écritures de registre du YM2612 de FM1 à FM6 |
| `.ico`, `.png`, `.gif`, `.tga`, `.pcx`, `.iff`, `.kla`, `.scr` | images que Paint et les Image tools ouvrent et écrivent : icône Windows, PNG, GIF, TGA, PCX, Amiga IFF ILBM, C64 Koala (10003 octets, 160 x 200), écran ZX Spectrum (6912 octets, 256 x 192) |
| `.chr`, `.2bpp`, `.4bpp`, `.bin`, `.sms` | fichiers de tuiles de console que le convertisseur écrit et que les éditeurs de sprites et de tuiles lisent : NES (2 bits, 16 octets par tuile), Game Boy (2 bits), SNES (4 bits planaire, 32 octets), Mega Drive (4 bits compacté), Master System ; la palette va dans un `.pal` aux octets du système |
| `.M8P` | un projet Studio : un petit manifeste JSON, au nom 8.3 |
| `.ENT` | une table d'entités Studio (section 9.11) : du texte JSON, un enregistrement par sorte de chose. La machine ne la lit jamais |

## Annexe C. Dépannage

**Le programme ne s'exécute pas, F5 ne fait rien.**

Le panneau **Problems** liste ce que le compilateur de la machine refuserait. Cliquez sur une entrée pour aller à sa ligne. Studio ne lance pas un programme que la vraie machine rejetterait.

**Les flèches ne bougent rien.**

Cliquez une fois sur l'écran Micro-8. Le clavier va au panneau qui a le focus.

**Un sprite n'est pas à l'écran.**

Vérifiez ces points, dans cet ordre :

1. Le calque de sprites est allumé (`poke(0x2F00,...)` avec le bit 2).
2. `sprUpdt()` a été appelé après `sprPos`.
3. La position est dans la zone visible, X de 48 à 847 et Y de 42 à 521. (0,0) cache un sprite.
4. Le numéro d'image existe.
5. La palette du sprite contient les couleurs que vous croyez. L'indice 0 est transparent.

Le panneau **Hardware** montre les valeurs des registres.

**Deux sprites « se touchent » au début du jeu.**

Les sprites cachés sont en (0,0), où ils se chevauchent. Assurez-vous qu'un sprite a été placé et affiché (`sprUpdt()`) avant de le tester, comme le fait le tutoriel à la fin de `startGame`. `Affichage > Superpositions` le montre : *Sprites rangés en 0,0* les liste, et *Boîtes des sprites* met en rouge ce qui se touche.

**Les couleurs sont fausses.**

Les palettes de sprites, de tuiles et de bitmap démarrent avec les valeurs par défaut de la machine, qui ne sont pas celles de votre image. Chargez un `.PAL` ou `.PLA` (`loadPal`), ou réglez les valeurs avec `poke` en `0x1170` (tuiles), `0x11A0` (bitmap), `0x11D0` et `0x2FA0` (sprites).

**Un nombre devient négatif, ou boucle, sans raison.**

Les entiers font 16 bits, et 200 * 200 donne donc -25536. Gardez les produits sous 32767, ou réduisez les valeurs. Un décalage coûte moins qu'une division.

**« int to byte needs an explicit (byte) cast ».**

Ajoutez le cast : `sprPos((byte)(3+i),x,y)`. Le compilateur de la machine refuse la ligne sans lui, et Studio aussi.

**Le texte affiché est noir.**

`print` écrit en noir sur transparent. Réglez les octets de couleur (`0x1E80`) après l'impression, ou utilisez les glyphes de contrôle de couleur du `print` de la machine.

**Un fichier est introuvable sur la machine.**

Les noms sont en 8.3 (`HUNT.SPR`), et le programme doit être lancé depuis le dossier qui contient les fichiers (`cd HUNT`). `Check Project` signale les noms que le système de fichiers de la carte refuserait.

**La taille de la source devient rouge dans la barre d'état.**

La taille dépasse la limite de l'éditeur de texte de la machine, qui est de 8 Ko par défaut et se change dans Preferences. Un programme plus gros se compile et s'exécute quand même. Pour l'éditer sur la console elle-même, découpez-le en plusieurs fichiers.

**Le jeu est lent en Hardware Speed (X1).**

Une image fait trop de travail. Sortez du travail de la boucle (précalculez des tables, testez moins de choses), et utilisez `byte` et `int` plutôt que `real`.

**Pas de son.**

`Tools > Sound` doit être actif. Pour les sons FM, un programme doit appeler `ymInit()` et `ymVoice()` avant `ymNoteOn()`. Pour les morceaux, `songLoad()` s'en charge.

**Les couleurs de calques sont difficiles à voir sur ma carte.**

Chaque calque a une couleur fixe (jaune, bleu, vert, rouge, violet, turquoise, orange, blanc). Utilisez *All layers* pour voir de petits carrés, ou utilisez un autre calque pour les mêmes données.

**Où sont les réglages de Studio ?**

Dans la version portable, ils sont dans le dossier `data` à côté de `Micro8Studio.exe`, et le dossier entier se déplace tel quel sur un autre PC. Dans la version installée, ils sont dans `%APPDATA%\BSM\Micro8Studio`, et votre carte est dans le dossier Datas (§1).

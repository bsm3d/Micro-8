# Micro-8 Studio: User Manual

Micro-8 Studio is a Windows program for writing games and programs for the Micro-8 console. It has a code editor for the Lofi language, an emulator with a debugger, and an editor for each kind of file a program loads: sprites, tiles, maps, pictures, sounds, music and text screens.

Studio was written for the Micro-8, but several of its tools are useful on other projects. The sprite editor, the tile map editor, the wave editor and the tracker export to common formats (PNG sheets with a JSON atlas, Tiled maps, C headers, WAV and MIDI), and the code editor also opens Python, C and C++ files.

This manual has three parts:

- Getting started (chapters 1 to 4) covers the installation, the main window, a first program and the basics of the Lofi language.
- The tutorial (chapter 5) builds a complete game, DUNGEON HUNT, tests it and copies it to the card.
- The reference (chapters 6 to 11 and the appendices) describes each part of Studio in detail, with the shortcuts, the file formats and a troubleshooting list.

The Micro-8 and Lofi were created by Franck Sauer. The hardware, the commands and the Lofi API are described in his *Micro-8 User's Manual*, which Studio opens with `F1`. This manual only covers Studio.

Studio includes an AI Assistant. It answers questions from the Micro-8 manual, and it can also work in Studio: read the code, write, compose, draw and run the program.

Studio has no telemetry, no account and no update check. It sends nothing about you or your work, with one exception: an online AI service, if you choose one in the assistant. The one online service offered is Anthropic. With it, each question sends:

- the question,
- the sections of the manual found for it,
- the last messages of the conversation (20 at most),
- the code of the file open in the editor.

When the *Studio* box is ticked, which is the default, the assistant also sends what it reads in Studio: the code, the tracker project, the sprites, the tile map, and the list of open tabs with their folders. When the *Web* box is ticked, also the default, the service may search the web.

The assistant asks before it writes anything in Studio, and you answer Allow or Deny in the chat. It does not ask before reading. Unticking *Studio* and *Web* limits what is sent to the four items listed above. With a model on your own computer (llama.cpp), nothing leaves the computer.

To learn more about the Micro-8, follow its development or buy one, visit the website of Franck Sauer: [www.micro-8.com](https://www.micro-8.com).

## Contents

- [1. Overview](#1-overview)
- [2. A tour of the window](#2-a-tour-of-the-window)
- [3. Your first program](#3-your-first-program)
- [4. Lofi in ten minutes](#4-lofi-in-ten-minutes)
- [5. Tutorial: DUNGEON HUNT](#5-tutorial-dungeon-hunt)
  - [5.1. Step 1: create the project](#51-step-1-create-the-project)
  - [5.2. Step 2: the sprites](#52-step-2-the-sprites)
  - [5.3. Step 3: the dungeon, with its layers](#53-step-3-the-dungeon-with-its-layers)
  - [5.4. Step 4: load the assets and walk](#54-step-4-load-the-assets-and-walk)
  - [5.5. Step 5: chests, apples and health](#55-step-5-chests-apples-and-health)
  - [5.6. Step 6: axes, ghosts and generators](#56-step-6-axes-ghosts-and-generators)
  - [5.7. Step 7: title screen, music and sound](#57-step-7-title-screen-music-and-sound)
  - [5.8. Step 8: debug and measure](#58-step-8-debug-and-measure)
  - [5.9. Step 9: check, export, and run on the machine](#59-step-9-check-export-and-run-on-the-machine)
  - [5.10. Where to go from here](#510-where-to-go-from-here)
- [6. Editor](#6-editor)
- [7. Run &amp; Debug](#7-run-debug)
- [8. Image Converter](#8-image-converter)
- [9. Asset Editors](#9-asset-editors)
  - [9.1. Sprite editor](#91-sprite-editor)
  - [9.2. Tile / map editor](#92-tile-map-editor)
  - [9.3. Bitmap editor](#93-bitmap-editor)
  - [9.4. Sound editor](#94-sound-editor)
  - [9.5. Wave editor](#95-wave-editor)
  - [9.6. Tracker](#96-tracker)
  - [9.7. Screen designer](#97-screen-designer)
  - [9.8. Micro-8 Library](#98-micro-8-library)
  - [9.9. Projects](#99-projects)
  - [9.10. Transfer with the Machine (MIDI)](#910-transfer-with-the-machine-midi)
  - [9.11. Entity table](#911-entity-table)
- [10. Small Windows](#10-small-windows)
- [11. Known Limitations](#11-known-limitations)
- [Appendix A. Keyboard shortcuts](#appendix-a-keyboard-shortcuts)
- [Appendix B. File formats](#appendix-b-file-formats)
- [Appendix C. Troubleshooting](#appendix-c-troubleshooting)

---

## 1. Overview

Studio brings five things together in one window:

- An editor that checks the program while you type. Errors are underlined, and the rules are those of the compiler on the console.
- An emulator of the Micro-8 with a debugger: breakpoints, stepping, variables, memory and hardware registers.
- Asset editors that match the tools on the console's SD card, plus a tracker and a wave editor. They read and write the same files as the console, so a file saved in Studio opens on the machine, and a file from the machine opens in Studio.
- Projects, which keep a program and its files together, check them, and copy them to a card or send them to the machine.
- Exports and imports for other machines and engines, listed below.

| What | Formats | Section |
|---|---|---|
| Sprites | PNG sheet with its atlas | §9.1 |
| Maps | text, CSV, Tiled JSON, C | §9.2 |
| Music | WAV, MIDI, VGM, note events, with a guide to porting a song to another system | §9.6 |
| Pictures | PNG, GIF, ICO, Amiga IFF, and C64, ZX Spectrum, NES, SNES and Mega Drive files | §8, §9.3 |
| Imports | sprite sheets and maps from Aseprite, Unity, Godot and Tiled | §9.1, §9.2 |

The code editor also colors Python, C, C++, assembly and JSON files (§6).

To install the portable version, unzip it anywhere, on a drive or a USB stick, and run `Micro8Studio.exe`. The installer copies the same files to Program Files or to a folder you choose. The folder contains `Examples\`, which holds the Micro-8 user manual and `OS\`, the default SD card. The portable version stores its settings in `data\`, next to the `.exe`, so the folder can be copied to another PC as it is. The installed version stores its settings in `%APPDATA%\BSM\Micro8Studio` and your card in the Datas folder, so an update of the program never writes over your programs. Studio writes nothing to the registry.

**System requirements.** Windows 10 or Windows 11, 64-bit. A 64-bit processor with AVX2 and FMA3 (Intel Core 4th generation or newer, AMD Ryzen). On an older processor, Studio opens a window that says what it needs, then closes.

The Micro-8 keeps its files on an SD card. In Studio a folder stands for the card. It is called the root. In the portable version it is `Examples\OS`, next to the application. In the installed version it is `Micro8Studio\OS` in the Datas folder, filled with the examples at the first start. Every file a program opens (`import`, `export`, `fOpen`...) is looked for in that folder, as it would be on the card. To use another folder, for example a copy of your own card, click `Root...` in the Files panel. File names follow the FAT rules of the card: 8 characters and an extension of 3 letters, as in `HUNT.SRC` or `LEVEL1.LVL`.

Studio targets Micro-8 OS 0.9. The version is shown in the status bar and in About. The checker, the emulator and the size estimate follow the rules of that firmware, which were found by compiling programs on the console.

The theme is set in View > Dark / Light Theme or in Preferences. The language of the interface, English or French, is set in Preferences and changes after a restart. At startup Studio shows a splash screen with its loading steps. Start it with `--no-splash` to skip that screen.

**The Datas folder.** It holds what you make, for all my applications. It is the folder named by the `BSM_DATAS` variable, else the one written in `%APPDATA%\BSM\datas.json` (`{"root": "E:\\Datas"}`), else `D:\Datas`. When its disk is not there, Studio works in `%APPDATA%\BSM\Datas` and, if your card was on that disk, says so once in the Output panel. A PC without a `D:` disk needs nothing: the card stays in `%APPDATA%\BSM\Datas`. When the disk is back, the next start copies your files to it. It writes over nothing: a file that differs from the one on the card goes to a `Saved without the disk` folder, next to the card. A new version adds its new examples to the card and leaves the files already there as they are. The uninstaller never deletes the Datas folder.

## 2. A tour of the window

![Studio: the Files panel with the tutorial project, the code editor, and the Micro-8 screen running the game's title](img/t_studio_running.png)

The window has seven areas:

- The menu bar has six menus: `File`, `Edit`, `View`, `Run`, `Tools` and `Help`. `File` creates, opens and saves files, lists the recent files and the examples, and contains **New Asset** (one entry per editor) and **Project**. `Edit` contains the editing commands, find, rename, format, **Insert Micro-8 Library** and the preferences. `View` shows or hides each panel and sets the theme and the zoom. `Tools` opens the editors, the image converter, the sound options and the transfer to the machine.
- The toolbar holds, from left to right: new, open and save, then run, pause, continue, stop and restart, then step over, step into and step out, then toggle breakpoint and check the program. The **Image Converter** and the seven editors come last: screen designer, sprites, tiles, bitmap, sound, wave and tracker. Hover over an icon to see its name and its shortcut.
- The editor area, in the middle, has one tab per file. Code files and asset files share the same tabs, so a program, its sprites and its map can be open at the same time. Click a tab to show it. Double-click the empty area to open a file.
- The Micro-8 screen, on the right, is the emulated 800 x 480 display. Press `F5` to run the program in it. Click the screen once to give it the keyboard. The arrow keys, `Z` and `X` (buttons A and B), `Enter` (Start) and `Tab` (Select) then act as the game pad.
- The left panels are tabs at the bottom of the left column. **Files** shows the card as a tree: double-click a file to open it in the editor for its type, and right-click to create a folder. **Assets** lists every file used by the program in front, or by the open project. The files are grouped by kind, each with a description of its content and a small picture (§9.9). **Outline** lists the functions and variables of the program. The other tabs are **Search**, **API**, which lists every function of the machine with its signature, and the **AI Assistant**.
- The bottom panels are **Problems**, **Output**, **Variables**, **Watch**, **Breakpoints**, **Memory**, **Memory Map** and **Hardware**. Problems lists the errors and warnings, and a click on one goes to its line. Output shows the messages of the program and of Studio. Variables, Watch and Breakpoints belong to the debugger. Memory is a hex dump. Memory Map shows how much of the code, data and external memory the program uses. Hardware shows the layers, scrolling, palettes, sprites and synth registers.
- The status bar shows the state (`Ready`, `Running` or `Paused`), the size of the source file, the problems, the cursor position and the firmware. The size turns red above the limit of the machine's own text editor, 8 KB by default. A larger program still compiles.

`View > Focus Mode` (`Ctrl+Shift+M`) hides every panel when you need the room. A panel can be dragged out of the window, or onto another monitor, and put back.

The AI Assistant works with two providers: Anthropic, or a model on your own computer through **llama.cpp**. Anthropic needs an API key, which Studio keeps in its settings.

To use llama.cpp, choose *llama.cpp (local)* and ask. Studio looks for `llama-server` and for a model on your computer and starts the server with your first question; a gauge shows how far it is, and the question goes when the server is ready. **Server...** shows what was found and lets you change it:

1. The program, `llama-server`: the one you choose with *Browse*, else the one on the PATH, else one installed in a `llama...` folder of your disks.
2. A model file (`.gguf`): the one you choose, else one found in `Llama/models` of your data folder or in the folder of LM Studio, a model made for code first.
3. Set the options you want: the context (`-c`), the slots (`-np`), the GPU layers (`-ngl`), flash attention, tools (`--jinja`), thinking off, and any other arguments. The command line that will run is shown under the settings.
4. *Start* starts it at once. The output of the server appears in the window.

The server stops when you press *Stop* or quit Studio. Untick *Start the server when I ask the assistant a question* to start it only by hand. Graphics cards listed as forbidden in `%APPDATA%\BSM\gpu.json` are hidden from the server. Studio only starts a server on this computer, at `http://127.0.0.1:8080` by default. A server you started by hand at that address is used, and Studio never stops it. A context of 16384 is a good start: the larger it is, the more of the manual goes with each question. With llama.cpp nothing leaves the computer, and there is no web search.

![The llama.cpp server window: the program, the model, the context, the GPU layers, the command that will run, and the server's output](img/10_llama_server.png)

## 3. Your first program

Choose `File > New` (`Ctrl+N`) to open an empty tab, and type:

```c
// hello
print("Hello, Micro-8!");
```

Press `F5`. The text appears on the Micro-8 screen. A Lofi program is a list of statements that run from the top. You do not have to write a `main` function, although many programs have one out of habit. A statement ends with `;`, and `//` starts a comment.

Now replace the program with a loop:

```c
// five lines
for(int i=1;i<=5;i++) print("Line ",i,"␍");
```

`␍` stands for the control character "new line" (code 13), which `print` obeys. You cannot type it on the keyboard. Insert it with `Edit > Insert Control Glyph > New line`. Studio shows such characters as glyphs, so the file is saved with the same bytes.

The next program moves something on the screen. Sprites are small images that the hardware draws for you. A sprite image is 24 x 21 pixels of 4 bits each, 256 bytes in all. This program makes a white square and moves it with the arrow keys. It loads no file, so you can type it as it is:

```c
// a sprite you move
nat gfxModes=0x2F00;
poke(gfxModes,peek(gfxModes)|0b00000100);       // sprites on
memSet(0x3000+256,252,0x22,0x20);               // image number 1 of the sprite set: all pixels color 2 (white)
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

Run it with `F5`, click the screen, move the square with the arrow keys, and press `Esc` to stop. The program uses three things that come back in every game:

- `peek` and `poke` read and write the memory and the registers of the machine. The register at `0x2F00` decides which layers are shown.
- `_padLft` holds the eight buttons of the game pad as bits: Right 128, Left 64, Down 32, Up 16, Start 8, Select 4, B 2, A 1. Studio maps the keyboard to the pad (arrows, `Z`, `X`, `Enter`, `Tab`).
- `sprPos` only records the position. `sprUpdt` copies it to the hardware when the frame is finished, and `vSync` waits for that moment. Every game loop on the Micro-8 follows the same order: read the pad, move things, wait for the frame, show the sprites.

To stop a program, press `Shift+F5`. To restart it, press `Ctrl+Shift+F5`. Studio also finds errors before the program runs. Type `prnt("x");` and the line is underlined at once. The **Problems** panel gives the reason, and `F5` does not run the program until the error is fixed. The machine would refuse the program too.

To save, press `Ctrl+S`. Studio asks for a name on the card: 8 letters at most, then `.SRC`. The file is saved as you typed it, with its tabs and line endings, so the editor of the machine opens it unchanged.

## 4. Lofi in ten minutes

Lofi is a small language that looks like C. Everything in this chapter runs in Studio and on the machine. The complete description is in chapter 6
of the *Micro-8 User's Manual*. This chapter covers the part you need for chapter 5.

### 4.1. Variables and types

```c
byte lives=3;            // 0 to 255
nat address=0x1200;      // 0 to 65535, made for addresses
int score=-120;          // -32768 to 32767
real speed=1.5;          // half-precision float: slow and imprecise, keep it for tables
bool alive=true;
text name="BSM";
```

Integers are 16 bits. `int a=200; int b=a*200;` does not give 40000. The result wraps to -25536, and no error is reported. A product must stay under 32767, so scale the values down (`>>7` instead of `/128`) or keep them small. This is the most common surprise on this machine, and it is why the tutorial game keeps its numbers small.

A value of another type needs a cast, as in `byte b=(byte)(x+3);`. The compiler refuses an `int` where a `byte` is expected. That is why the tutorial writes `sprPos((byte)(3+i),x,y)`.

### 4.2. Operators

```c
int a=7;
int b=a*3+1;             // + - * / %
bool big=(a>5)&&(b!=0);  // == != < > <= >=  and  && || !
int bits=a&0b0101;       // & | ^ ~ on bits (binary and hex literals: 0b0101, 0xFF)
int up=a<<2;             // shifts: by a byte, never by an int
a+=2;                    // also -= *= /= and a++ a--
print(b," ",big," ",bits,"␍");
```

### 4.3. Choices and loops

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

### 4.4. Functions

A function must be written before the line that calls it, because Lofi compiles in one pass. `void` means that the function returns nothing.

```c
int square(int v) {
	return v*v;
}
void show(text label,int value) {
	print(label,": ",value,"␍");
}
show("seven squared",square(7));
```

Functions cannot be nested. They can call each other and call themselves. The call depth is limited to 64.

### 4.5. Arrays and your own types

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

A program uses arrays of `byte` to hold a map, a screen or the bytes of a file. The tutorial reads its level into
`byte level[379];` and reads a cell with `level[4+row*25+column]`.

### 4.6. Talking to the machine

Most of what the hardware does is reached through a few calls and a few addresses:

| You want | Use |
|---|---|
| to write text | `print(...)`, `curPos(x,y)`; the text screen is 80 x 40 characters at `0x1200` (glyphs) and `0x1E80` (colors) |
| to read the pad, keys, mouse | `_padLft`, `_padRght`, `_keyDwn`, `_mouseX`, `_mouseY`, `_mouse` |
| to draw sprites | `sprRef`, `sprPos`, `sprFlip`, `sprPal`, `sprPrio`, then `sprUpdt` |
| to test a collision | `isSprSpr`, `isSprBox`, `isSprPoint`, `isSprTile`, `sprOther` |
| to show tiles | a map in the tile buffer (`areaCpy`), the hardware scroll registers `0x2F01`, `0x2F02` |
| to switch layers | register `0x2F00` (bit 4 text, 3 tiles, 2 sprites, 0 bitmap) |
| to wait for the next frame | `vSync()` |
| to play sound | `ymVoice` and `ymNoteOn` (six FM voices), `synVoice` and `synNoteOn` (the digital synth) |
| to read a file | `import(file, address, size)` and the `fOpen` family |
| to keep time | `_time` (seconds), `clkSet()` and `_mSec` (milliseconds, back to 0 after about 4.4 s) |

The **API** panel lists every function with its signature, and `F1` opens the manual of the machine. While you type, completion (`Ctrl+Space`) and parameter hints show the signatures.

Two facts are useful before the tutorial:

- A hidden sprite sits at (0,0), and all the sprites at (0,0) overlap. A collision test between two hidden sprites is therefore true. The tutorial game runs into this bug and handles it.
- `print` repaints the colors of the cells it writes, black on transparent by default. To get white text, set the color buffer after printing, as the tutorial does.

## 5. Tutorial: DUNGEON HUNT

This chapter builds a complete game from an empty folder. **DUNGEON HUNT** is a top-down arcade dungeon in the style of the 1980s classics. A horned warrior walks through a dungeon, throws axes in the direction he faces, opens treasure chests and eats apples to stay alive. He must destroy the generators, heaps of bones that send ghosts after him, before the ghosts become too many.

![DUNGEON HUNT: the warrior, a ghost, two generators, chests and apples](img/t_game_play.png)

You will use every part of Studio: projects, the sprite editor, the tile and map editor with its layers, the code editor and its checker, the screen designer, the tracker, the debugger, and the transfer to the card. Allow about two hours, or less if you open the finished files instead of drawing them.

The rules of the game are these. The arrow keys move the warrior, `Z` (button A) throws an axe, `Enter` starts the game and `Esc` quits. Health starts at 99 and drops by one every second. An apple gives 30, and health never goes above 99. A ghost that touches the warrior takes 10 from his health and dies. An axe kills a ghost (10 points), three axes destroy a generator (100 points), and each chest is worth 50 points. You win by opening the 8 chests, and you lose when health reaches 0.

The game is one program and six kinds of files, each made with its own editor:

| File | Made with | Holds |
|---|---|---|
| `HUNT.SRC` | the code editor | the program |
| `HUNT.SPR` (+ `.PLA`, `.PLB`) | sprite editor | 11 sprite images, their collision boxes, the palettes |
| `HUNT.TLS` (+ `.PAL`) | tile editor | 4 tiles of 16 x 16 pixels, and their palette |
| `HUNT.LVL` | tile editor | the 25 x 15 map: a tile number per cell |
| `HUNT.LAY` | tile editor (layers) | the map's 8 layers: what is solid, where the chests, generators and apples lie |
| `HUNT.SCR` | screen designer | the title screen |
| `HUNT.M8S` | tracker | the music |
| `HUNT.M8P` | Studio | the project: the list of all of the above |

There are two ways to follow this chapter. You can build the game in your own folder, drawing the assets and typing the code. Or you can read it in the finished project that ships with Studio, in the `TUTORIAL` folder of the card. Open it with `File > Project > Open Project...` and choose `TUTORIAL\HUNT.M8P`. That folder holds every file, plus three checkpoints: `HUNT1.SRC`, `HUNT2.SRC` and `HUNT3.SRC` are the complete program at the end of steps 4, 5 and 6. If a step does not work, open its checkpoint and compare. An automated test plays the four programs from start to finish and checks the rules above.

| Step | What you do | Result |
|---|---|---|
| 1 | create the project | an empty program that runs |
| 2 | draw the sprites | `HUNT.SPR` |
| 3 | build the dungeon and its layers | `HUNT.TLS`, `HUNT.LVL`, `HUNT.LAY` |
| 4 | load the assets, walk, never cross a wall | `HUNT1.SRC` |
| 5 | chests, apples, health, win and lose | `HUNT2.SRC` |
| 6 | axes, ghosts, generators | `HUNT3.SRC` |
| 7 | title screen, music, sounds | `HUNT.SRC`, `HUNT.SCR`, `HUNT.M8S` |
| 8 | debug and measure | what the machine will do with it |
| 9 | check, export, run on the machine | a game on the card |

### 5.1. Step 1: create the project

A project is one folder of the card that holds a program and its assets. A small manifest file, `NAME.M8P`, describes it.

1. In the **Files** panel, right-click the root and choose **New folder...**. Name the folder `MYHUNT` (8 characters at most).
2. Choose `File > Project > New Project...`, pick that folder, and enter the name `HUNT` (1 to 8 letters, digits or `_`).
3. Studio writes `HUNT.M8P` and `HUNT.SRC`, and opens the program:

```c
// HUNT
// Micro-8 Studio project: the assets live next to this file on the SD card.

void main()
{
	print("HUNT␍");
}

main();
```

Press `F5`. The screen shows `HUNT`.

![The project open in Studio: the Files panel lists the project's files, next to the Micro-8 screen](img/t_studio_project.png)

From now on, `Ctrl+S` saves the current file, and `File > Project > Save Project`
(`Ctrl+Alt+Shift+S`) saves every open file and the manifest. A file that you create in the folder of the project joins the project by itself. You can also add one with **Add Current File to Project**.

> If you only want to read the finished game, skip the drawing and the typing: open `TUTORIAL\HUNT.M8P` and go on to step 4.

### 5.2. Step 2: the sprites

A hardware sprite is an image of 24 x 21 pixels with 4 bits per pixel, which gives 16 colors, the first one transparent. The machine shows up to 32 sprites at once. Choose `File > New Asset > New Sprite set` to open the sprite editor:

![The sprite editor: the warrior, the list of sprites, the palette and the collision box](img/t_sprites.png)

- The list on the left holds the images. The **+** button adds an image, and the other buttons duplicate, delete or move it. The canvas shows the selected image, with the palette above it (index 0 is transparent). The tools are the pencil, line, rectangle, oval, fill and eyedropper. `Alt` plus an arrow key shifts the pixels. A grid and an onion skin are there to help.
- The collision box is the magenta frame, set with the four fields *x1 y1 x2 y2*. It is the rectangle that the hardware uses in `isSprSpr`, `isSprBox` and the other collision tests. It is saved in the last 4 bytes of the image. The **fit** buttons shrink it to the opaque pixels.
- `Ctrl+S` asks for a name. Enter `HUNT.SPR`. Studio also writes the two palettes, `HUNT.PLA` (palette A) and `HUNT.PLB`.

Draw these 11 images in this order, and give each one the box shown. The program relies on these numbers.

| # | Image | Box x1 y1 x2 y2 | Used for |
|---|---|---|---|
| 0, 1 | the warrior, two walking frames | 6 5 17 16 | the player |
| 2, 3 | an axe, two turning frames | 8 6 15 15 | a thrown axe |
| 4, 5 | a ghost, two frames | 6 5 17 16 | the enemies |
| 6, 7 | a pile of bones, eyes dark then glowing | 4 3 19 18 | a ghost generator |
| 8, 9 | a chest, plain then glinting | 6 6 17 15 | the treasure |
| 10 | an apple | 6 6 17 15 | the food |

![The generator's two frames, and its box](img/t_sprites_generator.png)

Two habits keep the rest of the chapter simple. First, draw every image centered in its 24 x 21 canvas, and center its box too. Each box above has `x1 + x2 = 23` and `y1 + y2 = 21`, so one formula places any sprite on a map cell. Second, give the warrior and the ghost the same box. The wall tests then work for both.

The palette is the default palette of the machine (index 1 black, 2 white, 9 bright green, B yellow, C orange, D red, E dark red, F dark gray...), which every program starts with. The finished project keeps it. The program loads `HUNT.PLA` and `HUNT.PAL` anyway. That way, changing a color in an editor is enough to change it in the game.

### 5.3. Step 3: the dungeon, with its layers

Choose `File > New Asset > New Tile map` to open the tile and map editor. A tile is 16 x 16 pixels with 4 bits per pixel. A map is a grid of tile numbers, and the screen shows 25 x 15 tiles.

![The map editor: the 4 tiles, the dungeon, the layer tools](img/t_map_tiles.png)

Start with the tiles. Use **+** to make four tiles and draw them:

- `0` is the stone floor, dark gray with dark joints and specks.
- `1` is the wall, dark red bricks with black mortar and a lighter edge.
- `2` is the floor with a crack.
- `3` is a pillar, a blue block.

The palette below the canvas is the tiles palette. The default one is fine.

Then paint the map. Set the width to 25 and the height to 15, and tick **Frame 25x15** to see the edge of the screen. Pick a tile in the list and paint with the map tool. The left button paints the tile, and the right button paints tile 0. Copy the plan below. `#` is tile 1 and `o` is tile 3. Every other cell is floor: tile 0, or tile 2 in a few places for the cracks. `c`, `g` and `f` are floor cells that get a layer mark in the next part.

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

A map can carry 8 layers. A layer is an on/off mark on each cell, and the eight layers are independent, as in MAPED, the map editor of the machine. The editor gives a layer no meaning. Your program does. DUNGEON HUNT uses four layers:

| Layer | Meaning | Marked cells |
|---|---|---|
| 0 | solid: nothing walks through | the walls and the pillars |
| 1 | a chest lies here | the 8 cells `c` |
| 2 | a ghost generator stands here | the 2 cells `g` |
| 3 | an apple lies here | the 2 cells `f` |

![Layer 0 shown over the map: every solid cell is tinted](img/t_map_layer0.png)

1. Choose **Layer 0** in the layer list. Use `Layers... > Generate from the tiles...` with tiles `1` and `3` ticked. It marks every cell that holds one of them, which completes layer 0.
2. Choose layer 1 and the **Layer: paint** tool in the tool list. Left-click the eight `c` cells. The right button clears a cell. Do the same for layer 2 (the two `g` cells) and layer 3 (the two `f` cells).
3. The list next to the layer offers **Current layer**, **All layers** and **Hidden**. *All layers* draws a small colored square per layer in each cell. Use it to check your work. The other layer tools are *erase*, *fill* and *rectangle*.

![All the layers at once: generators, chests and apples are small squares](img/t_map_layers_all.png)

Press `Ctrl+S` and save as `HUNT.LVL`. Studio writes four files:

- `HUNT.LVL`, the map: width, height, then one byte per cell.
- `HUNT.TLS`, the tiles.
- `HUNT.PAL`, their palette.
- `HUNT.LAY`, the layers: width, height, then one byte per cell, with one bit per layer.

The layers are saved next to the map and loaded with it. A program reads them with `import`, like the map. `HUNT.LAY` has the same format as in MAPED, so a layer file made on the machine opens in Studio, and a file made in Studio opens on the machine.

### 5.4. Step 4: load the assets and walk

Everything the program needs is now on the card, and the program can display it. Open `HUNT.SRC` and choose `Edit > Insert Micro-8 Library...`. Tick **pal**, **sprites**, **tiles** and **level**, and press OK. Lofi has no `#include`, so Studio pastes the functions `loadPal`, `loadSprites`, `loadTiles` and `loadLevel` after your comments, and no others. Each returns `true` when its file was loaded. Add your own code after them. Here is the whole program of this step, `HUNT1.SRC`, without the library:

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

Press `F5`, click the screen, and walk with the arrow keys. The warrior stops at every wall.

![Step 4: the warrior in the dungeon](img/t_step4_walk.png)

Here is how the program works.

Sprite positions use the full resolution of the display, 800 x 480, and the visible area starts at (48, 42). Tiles are 16 pixels wide on the half-resolution screen, so a map cell is 32 units and the 25 x 15 map fills the screen. A sprite image is 24 x 21 pixels, which is 48 x 42 units. Because every box is centered in its image, the sprite position that centers a sprite on the cell *(column, row)* is `(40+column*32, 36+row*32)`. The warrior starts in cell (1, 1), at position (72, 68).

`loadLevel("HUNT.LAY",&lay,379)` reads the whole file into `lay`. The first 4 bytes are the header, so the cell *(column, row)* is at `lay[4+row*25+column]`. `solidAt` converts a screen point into a cell and returns bit 0, the solid layer. `blocked` tests whether one of the four corners of the warrior's 24 x 24 box would be in a solid cell. That box is the collision box of the image, 6,5 to 17,16, doubled: 12..35 by 10..33 units from the corner of the sprite.

`moveHero` tries the move in x, then the move in y, separately. A warrior who walks diagonally into a wall therefore slides along it. The pad is read from `_padLft`, bit by bit.

`setup()` fills the screen with an empty text layer and turns on text, tiles and sprites (`0x2F00`). It loads the palettes into their registers (`0x1170` for the tiles, `0x11D0` for sprites A), and the tiles and the sprites into the memory the hardware reads. It then copies the map into the tile buffer with `areaCpy`, from `&level+4`, which skips the header, to `0x2B00`, the buffer the screen shows. The main loop reads the pad, moves the warrior, waits for the frame (`vSync`) and then shows the sprites (`sprUpdt`).

Two things to try. Change the speed from `3` to `5`: a wall is 32 units thick, so even 10 units per frame cannot jump over one. Then set a breakpoint (`F9`) on `hx+=dx;` and watch `hx` in the **Watch** panel.

### 5.5. Step 5: chests, apples and health

![Step 5: chests, apples and a status line](img/t_step5_items.png)

The map already says where the objects are, so the program does not list them. It scans layers 1 and 3 instead. Here are the new globals, then the functions. The whole program is `HUNT2.SRC`.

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
		int x=40+(i%25)*32;                            // the sprite position that centers a sprite on the cell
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

- `placeItems` goes through the 375 cells. A cell with bit 1 set (value 2) gets a chest sprite, from 15 to 22. A cell with bit 3 set (value 8) gets an apple, sprite 23 or 24. Move a `c` in the map editor, save and run: the chest has moved, and the code has not changed.
- `isSprSpr(0,id)` is true when the collision boxes of sprite 0 and sprite `id` overlap. It uses the positions that the hardware currently shows. The positions you have just set with `sprPos` do not count yet.
- `_time` counts seconds. When its value changes, one second has passed, and `hunger` takes one point of health.
- A hidden sprite sits at (0,0), and hidden sprites overlap one another. Right after a game starts, before the first `sprUpdt`, the warrior and every chest are still at (0,0) and would all touch. Every chest would be picked up in the first frame. That is why `startGame` ends with its own `sprUpdt()`. In step 6, the same bug would make the ghosts hurt the warrior at once.

The system's text layer draws the text on top of everything:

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
	memSet(a+0x0C80,40,0x1B);                      // the colors sit 0xC80 after the glyphs: yellow on black
}
```

`print` paints the cells it writes black on nothing, so the program repaints the color bytes after printing. The color buffer is `0xC80` bytes after the glyphs, at `0x1E80`. `0x12` is white on black, and `0x1B` is yellow on black. The state variable (`1` playing, `2` won, `3` dead) decides what the loop does:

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

At the end of a game, the loop only waits for Start (`Enter`) and then calls `startGame()` again. Run the program. Collect the 8 chests and the banner says YOU WIN. Stand still for 99 seconds and it says YOU DIED.

### 5.6. Step 6: axes, ghosts and generators

![Step 6: an axe in flight, a ghost on the warrior, a generator on each side](img/t_game_fight.png)

This step adds three kinds of moving objects, all of them sprites: the axes (sprites 1 to 4), the ghosts (5 to 12) and the generators (13 and 14). The machine has 32 sprites, so write down which numbers each kind uses before you write the code. The header comment of the globals does that.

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

An axe flies in the direction the warrior last walked. That direction is kept in `fdx` and `fdy`, which `moveHero` sets, so diagonals work. An axe moves 7 units per frame. There are at most 4 at a time, and one can be thrown every 12 frames.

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

Read `moveAxes` in order. It moves the axe, shows it, tests it against the ghosts, tests it against the generators, and only then tests the wall. The order matters. A generator can stand against a wall, and an axe tested against the wall first would disappear before it touched the generator. This happened while the game was being written: the left generator is against the wall, and the automated test that shoots at it found the bug.

Every generator that still stands (`genHp>0`) sends a ghost every 100 frames, as long as a slot is free. A ghost walks toward the warrior, one axis at a time, and slides along the walls:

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

A ghost that touches the warrior (`isSprSpr(0, ghost)`) takes 10 from his health and disappears. The score goes up by 10 for a ghost, 100 for a generator and 50 for a chest, and `showStatus` now displays it. Death is handled in one function, `checkDeath`, because hunger and ghosts can both cause it.

The main loop calls the new steps in this order:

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

Some things to try. Stand in front of a generator and hold `Z`. Walk away from a ghost: it moves 2 units per frame and you move 3. Eat an apple when health is low. Open the **Hardware** panel while the game runs: its sprites table lists the 32 sprites with their images, positions and priorities, live.

### 5.7. Step 7: title screen, music and sound

The game now plays. This step adds a title screen, music and sound effects.

Choose `File > New Asset > New Screen design` to open the screen designer. It edits an 80 x 40 text screen. Each cell has a glyph, one of the 256 of the machine's font, with a paper color and an ink color. Pick a glyph in the palette and a color in the bar, then use the paint, box or fill tool, or the **write** tool: click a cell, then type. The title is built from `#` characters, with `DUNGEON` in orange over `HUNT` in red, and the instructions in white and cyan. The finished screen is `HUNT.SCR`.

![The screen designer with the title screen](img/t_screen.png)

![The title screen, as the game shows it](img/t_game_title.png)

A `.SCR` file is 6400 bytes: the 3200 glyphs, then the 3200 colors, in the same layout as the text screen in the machine's memory (`0x1200` and `0x1E80`), plus a 2-byte checksum.

Choose `File > New Asset > New Tracker project` to open the tracker. It is a grid of 16 steps by 8 tracks: six FM voices, a drum track and a synth track. Each cell holds a note, an instrument and a velocity. The tune of DUNGEON HUNT is four patterns of 16 steps in A minor, at 108 beats per minute, played in a loop. The `SONG` band at the bottom shows four cards, one per pattern.

![The tracker with HUNT.M8S: bass on FM1, lead on FM2, drums on DRM](img/t_tracker.png)

- FM1 is the bass. Right-click instrument slot 0, choose *Load .INS into slot 0...* and load `TOOLS\SOUNDED\SOUNDS\BASS01.INS`. Put one note on every beat (steps 0, 4, 8, 12): the root, the root, the fifth and the root of the chord. Two steps after each note, put the same note one octave higher. The chords are Am, F, G and E, so pattern 1 is **A-3 A-3 E-4 A-3**, pattern 2 is **F-3 F-3 C-4 F-3**, pattern 3 is **G-3 G-3 D-4 G-3** and pattern 4 is **E-3 E-3 B-3 E-3**. The tracker counts octaves one higher than the usual MIDI names: its A-3 is the A of 110 Hz.
- FM2 is the lead. Load `LEAD02.INS` into slot 1. Each pattern is an arpeggio of the chord followed by a turn: pattern 1 `A-5 C-6 E-6 C-6 A-5 E-5 A-5 C-6 E-6`, pattern 2 `F-5 A-5 C-6 A-5 F-5 C-5 F-5 A-5 C-6`, pattern 3 `G-5 B-5 D-6 B-5 G-5 D-5 G-5 B-5 D-6 B-5`, pattern 4 `E-5 G#5 B-5 G#5 E-6 D-6 B-5 G#5`. The notes are on steps 0, 2, 4 and so on, with a few on the odd steps at the end of the bar. An `OFF` cell ends a note.
- DRM is the drum track. It uses the DPCM kit of the digital synth: a kick (entry 0) on steps 0 and 8, a snare (entry 3) on steps 4 and 12, and a closed hat (entry 8) on every odd step.
- Press `Space` to play, then save as `HUNT.M8S`.

You can enter notes with the computer keyboard or by clicking a cell. On the keyboard, the Z S X D C V... row gives the white and black keys of one octave, and Q 2 W 3 E R... gives the octave above. The **Generate** button of the toolbar writes a bass, a drum or an arpeggio pattern for you. The tracker is described in section 9.6. Leave FM6, the sixth FM track, empty: the game uses that voice for sound effects, and the music must not play on it.

To play the screen and the song from the program, insert the library again and tick **screen** and **song**. `loadScreen` shows the `.SCR`. `songLoad`, `songStart` and `songTick` play the `.M8S`. They are the tracker's own player, written in Lofi, which reads the events of the song and drives the same voices as the tracker. Call `songTick()` once per frame.

A sound effect is a short note on a voice the music does not use:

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

The program calls it where things happen: throwing an axe (note 72), killing a ghost (60), destroying a generator (48), being hit (40), a chest (88), an apple (80), winning (96), dying (33). The notes are MIDI numbers. `title()` shows only the text layer, and `startGame()` turns the tiles and the sprites on. The finished main loop, in `HUNT.SRC`, has three more parts: the song, the title and a clean exit.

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

Run the whole game with `F5`. The music starts on the title screen and goes on while you play. `Esc` stops everything, silences the voices and restores the screen as it was.

![All eight chests opened: YOU WIN](img/t_game_win.png)

### 5.8. Step 8: debug and measure

Studio runs the program on an emulator of the machine, so you can stop it and look inside.

1. Set a breakpoint. Click in the gutter next to `health-=10;` in `moveGhosts`, or press `F9`. Run the game and let a ghost touch the warrior. The program stops on that line, which is highlighted.
2. Look at the **Variables** panel. It lists the call stack, the locals (`i`, `dx`, `dy`) and the globals (`health`, `score`, `state`, `treasure`). Changed values are shown in orange. Add an expression to **Watch**, for instance `gx[0]-hx`, to see the distance of the first ghost.
3. Step through the code. `F10` steps over, `F11` steps into, `Shift+F11` steps out, and `F5` goes on. Right-click a breakpoint to give it a condition, such as `i==2`.
4. Add a memory breakpoint with `Run > Add Memory Breakpoint...`, or by right-clicking a byte in the **Memory** panel. The program stops when that byte changes, whichever line wrote it. Try address `0x2F00`, the layer register, and start a game: the program stops where `startGame` writes it.
5. Open the **Hardware** panel. It shows the layers, the scroll, the palettes and the 32 sprites, live. Compare the sprite table with the map: sprite 13 is at the cell of the left generator.
6. Open **Memory Map**. The program is compiled to bytecode, and the machine gives it 32 KB of code and 16 KB of data. For DUNGEON HUNT the estimate is about 8.5 KB of code and 2 KB of data, a quarter of the budget, with the library, the player and the sound effects. The estimate comes from a model fitted on the card's own compiled programs, and is within 5%.
7. Check the speed. By default the emulator runs as fast as the PC. `Run > Hardware Speed (X1)` runs at the speed of the machine: every VM operation costs a fixed time, so the program does as much work per frame as on the console. If the game slows down in X1, a frame has too much to do. Here that means up to eight ghosts chasing, and four axes tested against ten targets. Check this before you send a game to a machine.
8. Turn on the overlays with `View > Overlays`, or with `F7`, which shows or hides them all. They draw over the screen what the program cannot show about itself, running or paused: the sprite boxes, red while they touch another sprite, the sprites parked at 0,0, the tile grid, the collision layers of `HUNT.LAY`, and under the pointer the pixel, the tile, the sprite and its layers. In a fight, the box of a generator turns red when an axe reaches it. That is the test `isSprSpr` makes (section 7.2).

![DUNGEON HUNT with the overlays on: sprite boxes, parked sprites, layers and the readout under the pointer](img/t_overlays.png)

### 5.9. Step 9: check, export, and run on the machine

- `File > Project > Check Project` reports what the machine would refuse: names that are not 8.3, compile errors, code over 32 KB, project files that are missing, and the files your strings name that are not in the folder. A project without problems is reported as such.
- `File > Project > Export Project to SD Card...` copies the manifest, the program and every asset into `FOLDER\` on a card. It asks before replacing. If the machine is connected by MIDI, **Send Project to Machine...** does the same without taking the card out (section 9.10).
- On the machine, put the folder on the card, switch the console on, and type at the prompt:

```text
cd HUNT
compile HUNT.SRC
run HUNT.BIN
```

`cd` changes to the folder, and the program opens its files from there. `compile` turns the source into bytecode and reports the code and data sizes. `run` starts the program. The game
loads `HUNT.SPR`, `HUNT.LVL`, `HUNT.LAY`, `HUNT.SCR` and `HUNT.M8S` from the current folder.

### 5.10. Where to go from here

- Add levels. Make `LEVEL2.LVL` and `LEVEL2.LAY` in the map editor, and load them when the last chest is gone. Only two file names change in the program.
- Make a bigger dungeon. Make the map 80 x 24 and scroll it with the hardware registers `0x2F01` and `0x2F02`. The `TILES` demo shows how.
- Add doors and keys. Layer 4 marks the doors, a key flag lets the warrior through, and the wall test checks it.
- Change the ghosts. Add a ghost type with 2 hit points, or ghosts that cannot see you when a wall is in between.
- Add a second player. The right pad register is `_padRght`.
- Write your own tune. Open the tracker's generators, or play your instruments from the sound editor into the wave editor and build your own sounds (section 9.5).

You have now been through every stage: drawing the assets in the editors, loading them from a program, marking places with layers, keeping the files in a project, and testing on the machine.

## 6. Editor

When no document is open, double-click the empty editor area to get the Open dialog. It is the same dialog as File > Open (`Ctrl+O`).

The editor has tabs, line numbers, and cut, copy, paste, undo and redo. It colors Lofi code: types, keywords, API functions, the `_xxx` built-in variables, numbers, text and comments. It also highlights the current line, the matching parentheses and the occurrences of the word under the cursor.

`Ctrl+F` finds text, with a count of the matches and options for case, whole word and regex. `Ctrl+H` replaces. `F3` and `Shift+F3` go to the next and the previous match. `Ctrl+Shift+F` finds in files and `Ctrl+G` goes to a line. `F2` sets or removes a bookmark, and `Ctrl+F2` goes to the next bookmark.

The editor indents new lines by itself and closes `( [ { "` automatically. `Tab` and `Shift+Tab` indent and unindent a selection. `Ctrl+/` comments lines, `Ctrl+D` duplicates the line, `Ctrl+Shift+K` deletes it, and `Alt+↑/↓` moves lines.

The completion list opens as you type, or with `Ctrl+Space`. It offers:

- your functions, variables and types,
- the whole API, with the signatures of the Micro-8 manual,
- the built-in variables and the keywords,
- the members of your custom types, after `variable.` or `array[i].`,
- snippets: `for`, `while`, `if`, `ifelse`, `main`, `func`, `type`, `loop`, `sprite` and `import`.

To insert a snippet, type its name and press `Tab`, or pick it in the list. Picking a function adds its parentheses. Inside a call, a parameter hint shows the signature with the current parameter in bold, for the functions of the API and for those of the program.

`F12` or `Ctrl+click` goes to the definition of a function, a type or a variable. For a function of the API, it shows the signature. `Ctrl+R` renames a symbol: it changes the whole-word occurrences outside text and comments, and a single undo takes the rename back. `Ctrl+Alt+L` formats the document. The indentation follows the braces and keeps the style of the file (the sources of the machine use tabs). `Ctrl+wheel` zooms.

The preferences (`Ctrl+,`) set the theme, the language (English or Français, applied after a restart), the font and its size, the tab width or the use of tabs, the automatic closing of pairs, the completion and the hints, the delay of the analysis, and formatting on save. The menus, the toolbar and the Preferences window are translated with Qt Linguist.

Studio analyses the program 0.5 s after you type. Errors and warnings are underlined and marked in the gutter, and the analysis fills the Problems panel and the outline of the program. A program with errors does not run. The analysis also applies rules of the compiler that were found on the machine. For example, a `<<` or `>>` shift is by a `byte`, never an `int`. It also estimates the size of the bytecode, with a model fitted on the `.BIN` files of the SD card, within 5%. The estimate is shown in the Memory Map panel, with a warning past the 32 KB of the code segment.

The editor also opens `.txt`, `.md`, `.py`, `.c`, `.h`, `.cpp`, `.hpp`, `.cs`, `.js`, `.asm`, `.s`, `.json` and any other text file. The extension decides what a file is. A `.SRC` is a Lofi program. The other files get the colors of their language (keywords, types, numbers, strings, line and block comments), a completion made of the keywords and of the words of the file, and `Ctrl+/` with the comment mark of the language. They get none of the checks of Lofi: nothing is underlined, the size limit does not apply, and `F5` runs the program of the project, or nothing when no project is open. Such a file keeps its encoding (UTF-8, with or without a byte order mark, or Latin-1) and its line ends (CR LF or LF). The status bar shows the name of the language.

Saving a file changes no byte that you did not edit, and the line endings stay as they were, CR LF or LF. The control codes of the Micro-8 inside text literals, such as the newline 0x0D or the color codes, are shown as control pictures (␍ ␐…). Edit > Insert Control Glyph inserts one.

## 7. Run & Debug

`F5` runs the program on the emulated Micro-8. Its screen is in the *Micro-8 screen* dock. Click the screen to give it the keyboard. The program also gets the mouse, and the game pad is on the keyboard: the arrows, Z for A, X for B, Enter for Start and Tab for Select (*Run > Joystick Keys* changes them). The sound plays while the program runs, and FM is emulated by Nuked-OPN2.

A run-time error stops the program on its line with a plain message. This also happens when the error comes from an impossible argument: `5 >> -1`, `sqrt(-1.0)`, a pow() with no real result, or an address out of range. A real passed where the machine expects an integer is truncated, as `int()` does.

| Action | Key |
|---|---|
| Run / continue | `F5` (run without breakpoints: `Ctrl+F5`) |
| Stop / restart | `Shift+F5` / `Ctrl+Shift+F5` |
| Pause | `F6` |
| Step out / into / over | `Shift+F11` / `F11` / `F10` |
| Breakpoint | `F9` or click the gutter (right-click: a condition, e.g. `i==2`) |
| Memory breakpoint | Run > Add Memory Breakpoint..., or right-click a byte in Memory: the program stops as soon as that byte (or range, RAM or external SRAM) changes, whatever wrote it (an assignment, `poke`, an API function, the raster handler); Output shows the address, old -> new value and the line that wrote |

The debugger uses five panels:

- **Variables** shows the call stack, the locals and the globals. The values that changed are in red.
- **Watch** evaluates Lofi expressions while the program is paused, for example `data[i]*10`.
- **Breakpoints** lists the line breakpoints and the memory breakpoints.
- **Memory** is a hex dump of the RAM or of the external SRAM. The bytes that changed are highlighted, and shortcuts lead to the useful zones.
- **Hardware** shows the layers, the scrolling, the pages, the raster, the palettes, the sprites and the synth registers.

### 7.1. Emulation speed

By default the program runs as fast as the PC allows. Machine time follows the real clock, without the time spent paused.

**Run > Hardware Speed (X1)** runs the program at the speed of the real Micro-8. Every operation of the VM (an expression node, a loop test, a jump) costs a fixed time. Machine time is the sum of those costs, and the emulator waits for the real clock whenever it is ahead. A program therefore does as much work per frame as on the machine. The setting is remembered and can be switched while the program runs. The status bar then shows `Running (X1)`.

The speed is set in Preferences > Emulation > Hardware speed (X1). It is 1000 kHz by default (VM ≈ 1 MHz). To calibrate it, run `dev/X1BENCH.SRC` on the real machine, then enter the measured total in Preferences to get the value to use.

If the PC cannot keep up, the whole run slows down, clock and sound included, and no machine time is skipped. The status bar says so.

This mode is a cost model. It is not a cycle-exact emulation of the ATmega128 and its firmware: API calls (memory copies, drawing) cost the same whatever their size.

The Tools menu contains the array-index checking (disabled as on the real machine, a warning in Output, or a stop), the sound, the note convention of the synth, the PNG screenshot and the export of the session's sound as WAV.

### 7.2. Overlays

**View > Overlays** draws debugging marks over the emulated screen. Studio reads them from the registers and the memory of the machine each time the screen is drawn, so they work on a running program and on a paused one. You can stop at a breakpoint, then look. `F7` hides all of them, and pressed again it brings back the ones you had chosen. The choice is remembered.

| Overlay | What it shows |
|---|---|
| Sprite boxes | The collision box of every sprite that is on the screen (the four bytes at the end of its image, set in the sprite editor), with the sprite's number, inside the dotted outline of its 24 x 21 image. The box is green, and red while it touches another sprite, which is what `isSprSpr` answers. |
| Sprites parked at 0,0 | The sprites left at X=0, Y=0, which is how a sprite is hidden, listed in a strip at the bottom. They all sit on top of each other, so a collision test between two of them is true until one of them is placed (appendix C). |
| Tile grid | The 16 x 16 tiles (32 x 32 screen pixels, 25 x 15) with their column and row numbers, following the scroll registers. |
| Collision layers | The layers of a `.LAY` file over the cells, with the color each layer has in the tile map editor (yellow, blue, green, red, purple, teal, orange, white). Studio takes the `.LAY` next to the program that runs, the one named like it first. **Layers file** picks another, and each **Layer** entry turns one layer on or off. A cell in several layers is striped. |
| Readout under the pointer | A bar at the bottom of the screen: the pixel, the same point in sprite units (X + 48, Y + 42, what `sprPos` takes), the tile cell and its number in the tile buffer, the text cell (80 x 40), the sprites whose box is under the pointer, and the layers of the cell. |

A `.LAY` file is data of your own program, and Studio cannot know where the program keeps its copy. The layers are therefore drawn from the first tile cell, and they only follow the scroll registers. A program that moves a map bigger than the screen with its own offset shows its layers out of place.

## 8. Image Converter

`Ctrl+Shift+I` opens the *Image tools* window. Drag and drop an image on it (PNG, JPG, GIF, TGA…).

![Image Converter: fit, palette, dithering, before/after comparison](img/02_image_tool.png)

The converter turns the image into one of these:

- A 400×240 bitmap: a `.BMP` (48000 bytes, 4 bits per pixel) and a `.PAL` (48 bytes, 3 bits per component).
- 24×21 sprites: a `.SPR` (252 pixel bytes and a computed AABB collision box) and a `.PAL`.
- 16×16 tiles: a `.TLS` and a `.PAL`.
- Tiles and a map: the image is sliced and identical tiles are merged, which gives a `.TLS`, a `.LVL` (one byte per cell) and a `.PAL`.

The converter warns past 256 tiles or 256 sprites.

The settings are the fit (fit, fill, stretch or 1:1), the resampling, the brightness, the contrast, the saturation, the palette, the dithering (none, Floyd-Steinberg or Bayer 4×4) and the transparency of index 0. The palette is optimized for the image, or loaded from a `.PAL`, or edited by hand: click a color to pick one of the 512 colors. A before/after comparison and a zoom show the result. The mouse wheel over the preview zooms around the pointer, up to x48, and dragging moves the picture.

The files are exported to a folder you choose, with Lofi code ready to paste: the `import(...)` calls, the palette addresses and the activation of the layers.

The **Asset browser** tab lists, on the left, the files of the open project, or those of the program in front when there is no project: code, sprites, tiles and maps, pictures, palettes, sounds and music. It is the list of the **Assets** panel (§9.9), with a large preview beside it:

- One click shows the file: the pictures with their palette, which it finds automatically, and the collision boxes of the sprites in magenta.
- Each kind has its preview. A **map** is drawn with its tile-set; when it has no header, **Width** is its width in tiles, proposed from what it holds. A **tune** is drawn whole, a track a line (FM1 to FM6, DRM, SYN), and **Play** plays it; **Play** also plays a note of an `.INS` instrument, or a `.WAV` file. A **palette** is shown as large squares. A **text** can be read, and any other file shows its first bytes.
- A palette you click, or open with **Palette...**, stays for the files that have none.
- A double click, or **Open in editor**, opens the file in the editor made for it. The window of Studio comes in front, and the browser stays open behind it. A picture you save there is up to date when you come back.
- **Open asset...** shows a `.BMP`, `.SPR` or `.TLS` file from anywhere else. It begins in the `DEMOS` folder of the card, then in the last folder you used. If you opened a project or chose another root, it begins there.
- **Save as PNG...** writes the picture as you see it.

The formats were checked on the files of the SD card: the `.BMP` of MOUNTAIN converts back to an identical file, and so do the sprites.

The converter also reads and writes pictures of other systems. Besides PNG, JPG, GIF, TGA, PCX, ICO and WebP, it opens Amiga IFF (`.iff`), Commodore 64 Koala (`.kla`) and ZX Spectrum (`.scr`) pictures. **Export for other systems...** writes the converted picture as one of these:

- PNG (indexed, with transparency), GIF, BMP, TGA, PCX or JPEG,
- an ICO icon with several sizes,
- an Amiga IFF ILBM (up to 32 colors),
- a C64 Koala (160×200, the C64 palette, 4 colors a cell),
- a ZX Spectrum screen (256×192, color clash),
- tile sheets for the NES (CHR, 2 bits), the Game Boy (2 bits), the Super Nintendo (4 bits planar), the Mega Drive (4 bits packed) and the Master System / Game Gear, each with its palette in the bytes of the system.

The 3 bits a color of the Micro-8 are also the depth of the Mega Drive, so a Mega Drive palette is exact. Before it writes, the dialog says what will be lost: too many colors, sizes that are not a multiple of 8, a pixel size, index 0 for transparent pixels, dithering.

## 9. Asset Editors

These editors are the desktop equivalents of the tools on the SD card (SPRITED, MAPED, IMAGED, SOUNDED, SCREENED and the built-in tracker).

Each editor opens in a tab next to the code. Open one from the toolbar, from Tools or File > New Asset, with a double-click on a file in the tree, or with a drag and drop. `Ctrl+S` saves, and undo, redo, copy and paste are in the Edit menu. A file of the SD card that is read and then written back by an editor is identical to the original. The tests check it. Some editors write several files of the same name, such as a picture and its palette. When one of them is already in the folder and was not opened in the tab, Studio asks before it replaces it, and `No` writes nothing.

### 9.1. Sprite editor

The sprite editor works on a `.SPR` file with its `.PLA` and `.PLB` palettes. A file holds up to 256 sprites of 24×21.

![Sprite editor: canvas, palette, AABB collision box, transform, animation preview](img/03_sprite_editor.png)

- The list of thumbnails has new, duplicate, delete and move.
- You draw pixel by pixel with the pencil, eraser, line, rectangle, oval, fill and eyedropper, and with a selection that moves, copies and pastes. There are X and Y mirrors, brush sizes 1 to 4, a zoom with the wheel, a grid, and an onion skin that shows the previous sprite transparently.
- Undo is kept per sprite. The palette editor has 512 colors and edits palettes A and B.
- The AABB collision box is set in its fields or fitted automatically. The editor also flips the sprite and replaces or swaps colors.
- The animation preview takes a range and a number of frames per second. The editor imports a sheet and exports to PNG.

The import button reads a sheet from another tool. It takes:

- an Aseprite file (`.ase`, `.aseprite`): its frames, named after its tags, with the layers flattened,
- a picture (PNG, GIF, ICO, IFF...) with the description found next to it: an Aseprite or TexturePacker JSON, a Unity `.png.meta`, a Godot `.tres` or a Tiled `.tsx`,
- a plain grid,
- the tile file of a console: NES `.chr`, Game Boy `.2bpp`, SNES `.4bpp`, Mega Drive or Master System `.bin`, with the `.pal` next to it for the colors.

The dialog counts the cells it finds. It lets you set the grid (cell size, margin, spacing), leave out the empty cells and fit each cell to 24×21. An enlargement by a whole number keeps the pixels sharp.

The menu of the export button writes the set for other tools:

- A PNG sheet with transparency and its JSON atlas (`NAME.png` + `NAME.json`). This is the "frames" format of TexturePacker and Aseprite, which the 2D engines and their importers read. It gives the place of every sprite, named `NAME_00`, `NAME_01`..., and its collision box.
- The same sheet cut into sprites for Unity (`NAME.png` + `NAME.png.meta`), with sprite mode Multiple, point filter and no compression. Copy both files into the Assets folder.
- A C header with the pixels, the boxes and the palettes.

A pixel can be enlarged (1 to 16) in the sheet.

### 9.2. Tile / map editor

The tile and map editor works on a `.TLS` tile set, its `.PAL` palette and a `.LVL` map. A tile set holds up to 256 tiles of 16×16.

![Tile / map editor: tile set, painted map, screen frame guide](img/04_map_editor.png)

- Tiles are edited pixel by pixel. The map is painted with paint, fill, the eyedropper, and a selection that copies and pastes.
- The map can be resized. There are a guide for the 25×15 screen frame, a grid and a zoom.
- Deleting a tile renumbers the map automatically.
- An image can be imported as tiles and a map, with identical tiles merged. The editor exports to PNG.

The menu of the export button writes the map for other tools:

- Text (`.txt`): one character a tile, `.` for tile 0, then `1`-`9`, `A`-`Z`, `a`-`z`.
- CSV (`.csv`): the tile numbers.
- JSON (`.json`): the map format of the Tiled editor, with the tiles written beside it as a PNG sheet, `NAME_tiles.png`. The tile number is one more than in Studio, since 0 means no tile for Tiled. The layers that hold something are written as hidden layers of 0 and 1.
- A C header (`.h`): the map, the layers, the tiles and the palette as arrays.

The import button reads a map back from text, CSV, JSON (Studio's own, or a map made with Tiled), a Tiled `.tmx` (CSV, base64, zlib or gzip layers) or a Godot `.tscn`. For Godot 4, Studio asks for the number of tile columns of the tile set picture. Godot 3 stores the tile numbers.

**A tile set from a sheet...**, on the same button, makes the tiles from a tile set picture with its Tiled, Godot or Unity description, from a plain grid, or from the tile file of a console. 8×8 tiles are doubled to 16×16, or grouped 2×2 (the metatiles of a console). The map is kept.

The editor reads two shapes of each file. A `.TLS` is raw, with its `.PAL` beside it, or has the tile editor's own shape, with a 48-byte palette in front. A `.LVL` has a 4-byte header (width, height) or is raw. For a raw file Studio asks for the width, as with the 80×24 level of the TILES demo.

The map has 8 layers, like MAPED on the machine. They can hold collision, paths or triggers. What a layer means is up to your program. Pick the layer in the **Layer** list, where each has its own color, then use the four layer tools: paint, erase, fill and rectangle. The left button sets a cell and the right button clears it. The list next to it shows the current layer, all of them as small squares, or none. The **Layers...** menu generates a layer from the tiles you tick (every cell that holds one of them), inverts or clears the layer, and loads or saves a `.LAY` file. Layers follow the map when it is resized, and undo and redo bring them back with the tiles.

A `.LAY` file has the MAPED format: width, height, then one byte per cell, with one bit per layer. It is saved next to the map (`LEVEL.LVL` gives `LEVEL.LAY`) and loaded with it. A program reads it with `import`, like the map.

### 9.3. Bitmap editor

The bitmap editor works on a 400×240 `.BMP` and its `.PAL`. It has the same tools as the sprite editor, across the whole image.

![Bitmap editor: full 400x240 canvas, palette, guide grid](img/05_bitmap_editor.png)

- It has a 16-color palette and a 16×16 guide grid.
- An image can be imported with fitting, dithering and an optimized palette.
- An image can be pasted from the clipboard. The editor exports to PNG.

The **Layers** group keeps a list of layers. The first one is the background. The commands are new, duplicate, delete, up, down, merge down and flatten. Tick a layer to show or hide it, and double-click it to rename it. The tools draw on the current layer. Above the background, the eraser makes transparent pixels (the checkerboard shows through) and the picker takes the color that shows. Select, move and paste work on the layer. Every change of the layers is an undo step.

Saving writes the result of the layers. The `.BMP` holds the merged picture, which is what the machine reads. `NAME.LAYERS.json`, next to it, keeps the layers, so the file opens with them again as long as the picture file has not been changed by another tool. The machine ignores `NAME.LAYERS.json`.

*Import > Picture on a new layer...* (or *Clipboard picture on a new layer*) puts a PNG, GIF, ICO, IFF, Koala... on a layer of its own. The picture is fitted to the canvas, and what it does not cover is left empty. Several pictures are composed this way, then moved with the Select tool. The picture keeps the current palette, or builds the best 16 colors, which changes the other layers too.

*Canvas size* sets the size of the picture. The choices are the Micro-8 bitmap (400×240), an icon (official sizes only: 16, 24, 32, 48, 64, 128, 256 or 512), a sprite, a tile, or any size up to 1024. It also sets whether the background is transparent.

Paint opens and saves ICO, PNG, GIF, TGA, PCX and Amiga IFF, and opens C64 Koala and ZX Spectrum pictures. An ICO is written with the official sizes (16, 24, 32, 48, 64, 128, 256) that fit the picture, and the sizes of the opened file are kept. A picture that is not square is centered on a square. An ICO stops at 256, so a 512 icon is saved as PNG. The transparency is kept. Only a 400×240 picture can be saved as a Micro-8 `.BMP`. Whatever is opened is converted to the 16 colors of 3 bits of the Micro-8, and saving writes that version. Use Export to keep the original format.

**Export for other systems...** writes the picture in any format of §8 (PNG, GIF, TGA, PCX, JPEG, ICO with the sizes ticked, Amiga IFF, C64, ZX Spectrum, NES, Game Boy, SNES, Mega Drive, Master System), with a warning for what will be lost.

### 9.4. Sound editor

The sound editor works on a bank of 10 YM2612 instruments. An instrument is an `.INS` file of 54 bytes, and a preset of the digital synth is a `.SYN` file of 16 bytes.

![Sound editor: FM algorithm diagram, operator envelopes, test keyboard](img/06_sound_editor.png)

- The editor has the 54 parameters of an instrument. Each of the 4 operators has detune, multiplier, total level, rate scaling, attack, AM, decay, sustain rate, sustain level and release.
- The algorithm is shown as a diagram, with the carriers in red. Next to it are the feedback, the LFO and the active operators.
- Each operator has an envelope curve. The test keyboard is played with the mouse or with the Z S X D C V… and Q 2 W 3 E R… keys, and sounds at once through Nuked-OPN2. The waveform and the spectrum of the sound are shown.
- The commands are copy, paste, init, randomize and mutate. An `.INS` can be loaded into a slot, and a bank is 10 files.
- The digital synth tab has the oscillators, the DPCM drums (20 sounds), the envelopes, the LFO, the SVF filter, the gains and panning, and the 16 registers at 0x1110. The preset is saved as a `.SYN` (16 bytes, the studio's own format).

### 9.5. Wave editor

The wave editor works on `.wav` files. It shows the waveform with a selection, a zoom, scrolling and a spectrum view.

![Wave editor: waveform, selection, spectrum view](img/07_wave_editor.png)

- The editing commands are cut, copy, paste, delete, trim, silence, reverse, gain, normalize, fades, DC-offset removal and mono.
- The editor also has resampling (8-48 kHz), N-bit clipping (the DPCM drums of the synth are 4-bit), signal generators, looped playback and WAV export.

The send button of the sound editor turns an FM instrument or a sound of the digital synth into a sample. It asks for the note, how long it is held, how long the whole sound is, and the format it opens in: PCM at 44.1, 32 or 16 kHz, or converted to the DPCM of the Micro-8 (see below). Tools > Sound of this Run feeds the wave editor with the sound of a program in the same way.

Micro-8 DPCM (4-bit) is the format of the drum kit. The sound is resampled to the rate of the kit (32 kHz, or 16 kHz for the kicks), mixed down to mono and normalized, then turned into 4-bit codes. Each code is one of the 16 steps that the hardware adds to an 8-bit accumulator, and the accumulator is the audio. What the editor then shows and plays is therefore what the codes sound like. The signal to noise ratio is shown, and the Undo button gives the original back. **Save as `.DPC`** writes the codes, two a byte, the high one first, with no header. A `.DPC` opens again in the wave editor at 32 kHz (use Resample for a kick). The drum kit of the machine is in the ROM of the FPGA, so no program loads a `.DPC` into it. The file gives you the format, for your own player or tools.

### 9.6. Tracker

The tracker is the built-in music sequencer of the Micro-8. A project is one `.M8S` file, compressed the C64 way: tracks are lists of events, and repeated or transposed tracks are stored as references. The format is described in the Tracker documentation.

![Tracker: pattern grid, instrument list, a glide effect (G) in FM1](img/08_tracker.png)

- There are 8 tracks: 6 FM voices, a drum and oscillator track "DRM", and a "SYN" track.
- A cell holds a note, an instrument and a velocity. A pattern has 16 to 256 steps (blocks are claimed and released).
- A song is a sequence of patterns that can be transposed, and it can loop. The view is by page or continuous. While the song plays, the grid follows the pattern that is playing. Picking another one by hand shows it until the next entry.
- The **SONG** band has one card per entry, in 2 rows of 16, like the banks of an Elektron. The pattern reads as a bank (`A01`…`D16`, 16 patterns a bank) with its number in hex. An entry that repeats is a single card marked "×N", which is Elektron's REP. Use `Ctrl`+wheel or the copy button to add or remove a repeat, and right-click for an exact count. The card that plays shows which repeat it is at ("2/3"). Past 32 cards there are page buttons ("0-31", "32-63"...). The page follows playback, and hovering a page button while dragging a card opens that page. On a card, the wheel changes the pattern, `Shift`+wheel transposes, a drag moves the card with its repeats, and a double-click plays from there.
- Editing is in the style of OctaMED. Select a range with Shift+arrows or the mouse, then transpose it, copy, cut or paste it, reverse it, expand or shrink it, or give it a fixed, ramp or random velocity.
- Each track has a scope. Click a track to mute it and double-click to solo it. Both act at once, and the note that sounds is cut.
- While a pattern plays, picking another one plays it at once, at the same step of the bar, without waiting for the end of the pattern. This is Elektron's direct jump. The on-device trackers and player do the same on the machine.

The generators are Euclidean rhythms, polyrhythms, 20 drum presets, bass, pad, arp and random presets, and 12 FM presets. They only write notes, so what they make is fully compatible with the real machine.

The Studio FX are arp, retrigger, delay, cut, probability, YM LFO, swing, glide and track lengths. They are heard in Studio only and can be turned off. Playback on the machine stays that of the on-device tracker. The tracker exports MIDI, WAV and stems. `.EXT.json` is a sidecar file for the pattern lengths and the FX, and the machine does not read it.

The export menu also writes two kinds of files for another system, besides WAV, stems and MIDI (one file, or one per track). The first is the note events of the song, as JSON or CSV: the tempo, the tracks, the FM instruments as named fields, and every note with its time, length, MIDI note and pitch in Hz. Arpeggios and the other effects are already written as notes. The second is a VGM file, which holds every YM2612 register write of the six FM tracks, with a loop point. It plays unchanged on a Mega Drive or in any VGM player. The guide *Porting a Micro-8 tracker song to another system* (`PORTING_MUSIC_en.md`) tells what each file holds and how to use it. It has the YM2612 register map and a recipe for the Mega Drive, NES, C64, Game Boy, Amiga and game engines.

The files were compared with those of the two versions of the on-device tracker and of the player, and they are identical. A project made in Studio opens unchanged on the real machine, and a project from the machine opens unchanged in Studio.

### 9.7. Screen designer

The screen designer edits `.SCR` files. It is a generic editor for the 80×40 text screen, with its glyphs and colors, in the style of the system tools (SPRITED, SOUNDED, MAPED).

![Screen designer: glyph palette, paper/ink color bar, paint tools](img/09_screen_designer.png)

- The glyph palette has all 256 glyphs of the font of the machine. The paper and ink color bar uses the default text palette of the machine.
- The tools are paint, box, circle, fill and write, with an eyedropper, a zoom and undo/redo. Write works like a typewriter: a click places a cursor, then you type.
- `Ctrl+←/→` cycles the ink color, and `Ctrl+↑/↓` the paper color.

A `.SCR` file is 6400 bytes: 3200 glyphs, then 3200 colors. Any Lofi program displays it with `import(name,0x1200,6400)`. A corrupted file is refused on load.

### 9.8. Micro-8 Library

Edit > Insert Micro-8 Library... pastes ready-made Lofi functions into the current program. On the machine, these functions read and write the files that the Studio editors produce. They come from `lib/M8LIB.SRC`. Lofi has no `#include` and compiles in one pass, so the blocks you tick, plus the ones they need, go after the opening comments, in the order of the library. A block already in the program is not copied again, and a single undo removes the insert.

| Block | Functions | File |
|---|---|---|
| `pal` | `loadPal` / `savePal` | 48-byte `.PAL` (16 R, 16 G, 16 B, 0-7) to a palette address |
| `bitmap` | `loadBitmap` / `saveBitmap` | 48000-byte `.BMP`, the displayed bitmap page (0x2F05) |
| `sprites` | `loadSprites` / `saveSprites` | `.SPR`, 256 bytes a sprite, from a given number |
| `tiles` | `loadTiles` / `saveTiles` | `.TLS`, 128 bytes a 16x16 tile |
| `level` | `loadLevel` / `saveLevel` | `.LVL`, one tile number a cell, in a byte array |
| `screen` | `loadScreen` / `saveScreen` | `.SCR` 3200 glyphs + 3200 colors (the Screen designer's) |
| `song` | `songLoad` / `songStart` / `songTick` / `songStop` | tracker project `.M8S`, played by the PLAYER core |

All these functions return `true` on success (`_fError` is 0). A damaged `.SCR` is refused. The end of `M8LIB.SRC` (`//@main`) is a self-test that runs as it is (F5). It writes and reads back every kind of file, tries the game blocks below that need neither a pad nor a sound, and plays `NEWSONG.M8S` when there is one.

The same menu has game blocks, for the code that almost every game writes again. Lofi has no structs, so their data sits in global arrays. Every name starts with the prefix of its block (`pad`, `tm`, `st`, `lay`, `phys`, `ent`, `hud`, `sfx`), so that it cannot clash with yours.

| Block | Functions | What it does |
|---|---|---|
| `pad` | `padRead` / `padDown` / `padHit` / `padUp` | the pad with edges. Call `padRead()` once a frame, then test a mask (A 1, B 2, Select 4, Start 8, Up 16, Down 32, Left 64, Right 128). `padHit` is true only on the frame a button goes down |
| `timer` | `tmSet` / `tmTick` / `tmDone` / `tmEvery` | 8 countdown timers in frames. `tmEvery(i,12)` is true once every 12 frames, for a rate of fire or a spawner |
| `state` | `stGo` / `stTick` / `stIs` | the state of the game (title, play, game over) in `st`, and the frames it has lasted in `stAge` |
| `layer` | `layLoad` / `layCell` / `layPoint` / `layBox` / `layFind` / `layCount` / `layX` / `layY` | collisions and placement from the `.LAY` of a 25 x 15 map (`layCell(col,row)` gives the layer bits of a cell). `layBox(px,py,12,10,24,24,1)` asks whether a 24 x 24 box inside a sprite placed at `px,py` touches layer 0 (outside the screen counts as a wall). `layFind(2,0)` is the first cell of layer 1, and `layX`, `layY` give the sprite position that centers a sprite on a cell |
| `phys` | `physPlace` / `physStep` / `physJump` / `physTouch` / `physBox` / `physBlocked` / `physRebound` | gravity, jumps, walls and bounces for sprites on a layer of the `.LAY` (it brings `layer`). A body is a sprite from 0 to 31, its position and speed are in 1/16 pixel (`physX[i]/16` is the `sprPos` position). `physStep(i,mask)` applies gravity and drag, then moves the body one pixel at a time and stops it at the cells of the layers in `mask`. The body never goes through a wall, whatever its speed, and `physGnd[i]` tells whether it stands on something. `physJump(i,88)` jumps 38 pixels high, from the ground only. `physTouch(i,mask)` tells whether the body overlaps a layer (coins, spikes). `physBox` sets the box that hits walls. `physGrav`, `physFall`, `physDrag` and `physBounce` (0 to 16) are plain globals, and `physGrav=0` gives a top-down game that slides along the walls. `physBlocked` and `physRebound` are its helpers. There are no slopes and no moving platforms: a body meets whole cells. `Examples/OS/BSMCODE/GRAVITY/GRAVITY.SRC` is a game made with it. A robot walks, jumps and flies through seven rooms, each with its own gravity (earth, moon, heavy, ice, springs, a storm that changes the world, space with none). It takes the energy cells, avoids drones made with the entity table of section 9.11 and reaches the exit. Its tutorial is on the website |
| `ent` | `entNew` / `entKill` / `entStep` / `entTouch` / `entClear` / `entCount` | shots and enemies as a pool of sprites, each with a speed. `entNew(1,4,2,x,y,7,0)` takes the first free sprite from 1 to 4, `entStep` moves them all, `entTouch(0,5,8)` is the first live one among sprites 5 to 12 that touches sprite 0 |
| `hud` | `hudFill` / `hudPrint` | text with its color, since `print` paints black on nothing. The color is background * 16 + letters |
| `sfx` | `sfxPlay` / `sfxTick` | a short sound on FM voice 5, cut after the number of frames you give |

This loop moves a warrior that walks and throws axes. It needs `pad`, `timer` and `ent` ticked:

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

A platformer uses the same loop with `pad` and `phys` ticked. Layer 0 of `LEVEL.LAY` is the ground and the walls:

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

The collision tests see the picture of the last `sprUpdt()`. A thing that is killed goes to 0,0, where the hidden sprites all touch each other. For that reason `entTouch` only looks at live things. `View > Overlays` shows it (section 7.2).

### 9.9. Projects

File > Project holds the project commands. A project is one folder of the SD card that holds a program and its assets. A small JSON manifest, `NAME.M8P`, describes it. The manifest has an 8.3 name, so it can go on the card with the other files. It keeps the main program, the files of the project, the open tabs, the current tab and the X1 setting.

- **New Project...** asks for the folder and the name (1 to 8 letters, digits or `_`). It creates `NAME.SRC` when it is missing, and the assets already in the folder join the project.
- **Open Project...** (`Ctrl+Shift+O`) reopens the tabs and the X1 mode. At startup, Studio reopens the project that was open when it closed.
- **Save Project** (`Ctrl+Alt+Shift+S`) saves every open file and the manifest. A file opened from the project folder joins the project, and **Add Current File to Project** adds the file in front. A new file is offered in the project folder by default.
- **Close Project** closes only the tabs of the project.
- **Check Project** lists what the real machine would refuse: names that are not 8.3 for its FAT32, compile errors, code over the 32 KB segment and missing project files. It also lists the files that the program names in its strings and that are not in the folder. That is only a note, because the program may write them itself.
- **Export Project to SD Card...** copies the manifest, the program and its files into `CARD/FOLDER/`. It asks before it replaces a file. **Send Project to Machine...** does the same over MIDI (§9.10).
- **Tools > Write System to SD Card...** writes the card shipped with Studio (system files, examples and their compiled programs) onto a real SD card for the machine. A summary lists the new, replaced and identical files before writing. The clipboard and the undo of the machine that are already on the card are kept. The target must be a removable drive, never a fixed disk nor Studio's own folder.

`F5` with an asset editor in front runs the program of the project.

The project folder must be under the root of the Files tree (the emulated card), so that the paths of the program resolve as on the machine. When it is not, the root moves up to the parent of the project folder.

The **Assets** panel, in the left column, lists every file of the project and every file its sources name. The files are grouped by kind: code, sprites, tiles and maps, pictures, palettes, sounds, music and data. A double click opens a file in the editor made for it. Without a project, the panel shows the files of the program in front:

- the names written in its source (`"HERO.SPR"`, `songLoad("TUNE")`, `#include "game.h"`),
- their companions (the palettes of a sprite set, the layers and tiles of a map),
- the files that bear the name of the program.

A file that the source names and that is not on the disk is listed in red, as missing. The panel reads every format Studio opens. A *Details* column says what each file holds (3 sprites, a 400 x 240 bitmap, the sizes of an icon, 133 BPM, the length of a wave...), and the pictures (bitmaps, sprites, tiles, PNG, ICO, IFF, Koala...) have a thumbnail. The folder button switches the list to every file Studio opens in the folder of the project or of the program, sub-folders included (3 levels, 400 files).

### 9.10. Transfer with the Machine (MIDI)

Tools > Transfer with Machine... sends, fetches and lists the files on the SD card of a real Micro-8, through its MIDI ports and any USB-MIDI interface. The machine must run `LINK.SRC` (`lib/LINK.SRC`).

1. Copy `LINK.SRC` to the card, with the **Copy LINK.SRC to the SD Card** button or by hand, and run it on the machine.
2. Cable the MIDI OUT of the PC to the MIDI IN of the Micro-8, and the MIDI OUT of the Micro-8 to the MIDI IN of the PC.
3. Pick the output port and the input port, then press **Test Connection**.
4. Use **List**, **Send Files...**, **Send Project** or **Fetch Selected...**. List shows a folder of the card, and a double click enters a folder. Send Project copies the project into its `/FOLDER` on the card, sub-folders included.

Without the machine, pick **Emulator** and press **Start LINK in the Emulator**. Everything then works the same way with the emulator.

The speed is about 1.3 KB/s, so a 48000-byte picture takes about 40 s. A file can be up to 64 KB and must have an 8.3 name. A received file replaces the target only once it is complete, so an interruption never damages the target.

The MIDI keyboard chosen in Tools > MIDI Input also plays into the running program, as on the machine.

### 9.11. Entity table

A game moves the same few kinds of things, such as enemies, shots and items. Each kind asks for the same code: a pool of sprites, a way to move, hits and an animation. **Tools > New Entity table** (or a `NAME.ENT` file) lists the kinds in a table, one row each. Studio then writes that code for you, on top of the `ent`, `layer` and `phys` blocks of the library (section 9.8).

| Column | What it sets |
|---|---|
| Name | the name of the kind, a lower case letter then letters or digits. The names of its functions start with it (`ghost` gives `ghostSpawn`, `ghostUpdate`...) |
| First sprite, Sprites | the range of sprites it owns, which is also the most that can exist at once. Sprites 5 to 12 are 5 and 8. Two kinds never share a sprite |
| Image, Frames, Every | the image number in the `.SPR`, how many images it cycles through from there, and the frames between two of them |
| Kind | how it moves, see below |
| Speed | pixels a frame |
| Walls | the layers of the `.LAY` that stop it, as a sum: 1 is layer 0, 2 layer 1, 4 layer 2, 8 layer 3 and so on up to 128 for layer 7 |
| Hits | the hits it takes to kill one |
| Box x,y,w,h | the box that hits walls, inside the sprite (width and height up to 32). The box set in the sprite editor is the one `isSprSpr` uses for touches, and this one is for walls |
| Place on layer | puts one on each cell of that layer when the game starts, as many as it has sprites (chests, generators). With none, the program spawns them |
| Face | turns the sprite to the left when it moves to the left |

The Kind column takes one of these:

- **static** stays where it is and animates (items, generators).
- **walker** walks in the direction it was given and turns round at walls.
- **chaser** walks to `entTargetX`, `entTargetY` and slides along walls, like the ghosts of the tutorial.
- **shot** flies straight and is gone at a wall or at the edge of the screen.
- **faller** falls under gravity, walks and turns round at walls. It uses the `phys` block, with one wall box for all its bodies.

Walls are the cells of the layers given in the Walls column. The edge of the screen always stops a walker, a chaser, a shot or a faller.

For a kind called `ghost`, Studio writes these functions:

| Function | What it does |
|---|---|
| `ghostSpawn(x,y,dx,dy)` | a new one in the first free sprite, at the `sprPos` position `x,y`, and for the kinds that move, going in the direction `dx,dy` (each -1, 0 or 1) at its speed. It returns the sprite number, or -1 when all of them are in use |
| `ghostUpdate()` | moves and animates every ghost that exists (`entitiesUpdate()` calls it) |
| `ghostHit(i)` | one hit on ghost `i`. It returns true when it was the last one and the ghost is gone |
| `ghostTouch(s)` | the first ghost that touches sprite `s`, or -1 (a sprite of the hero, an axe) |
| `ghostCount()`, `ghostClear()` | how many exist, and remove them all |
| `ghostPlace()` | one on every cell of its layer (`entitiesPlace()` calls it) |

Studio also writes `entitiesUpdate()`, `entitiesClear()` and `entitiesPlace()`, which do the same for every kind in the table.

To use the table:

1. Fill the table and save it as `GAME.ENT` next to `GAME.SRC`, or in the project.
2. Click **Generate into the program**, or choose Tools > Generate Entities into the Program. Studio adds the blocks the table needs when they are missing, and writes the code between two marker lines, `//@entities begin` and `//@entities end`.
3. At the start of a game, call `layLoad("LEVEL.LAY")`, `entitiesClear()` and `entitiesPlace()`.
4. Once a frame, set `entTargetX` and `entTargetY` if there are chasers, call `entitiesUpdate()`, then `sprUpdt()`.

The code between the markers belongs to Studio. To change it, change the table and generate again, and never edit the code itself. Everything outside the markers is left as it was, one undo takes the whole change back, and generating twice changes nothing.

Here is the table of DUNGEON HUNT:

| Name | First sprite | Sprites | Image | Frames | Every | Kind | Speed | Walls | Hits | Box x,y,w,h | Place on layer | Face |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| axe | 1 | 4 | 2 | 2 | 4 | shot | 7 | 1 | 1 | 23,20,2,2 | none | no |
| ghost | 5 | 8 | 4 | 2 | 8 | chaser | 2 | 1 | 1 | 12,10,24,24 | none | yes |
| generator | 13 | 2 | 6 | 2 | 8 | static | 0 | 0 | 3 | 12,10,24,24 | 2 | no |
| chest | 15 | 8 | 8 | 2 | 16 | static | 0 | 0 | 1 | 12,10,24,24 | 1 | no |
| apple | 23 | 2 | 10 | 1 | 1 | static | 0 | 0 | 1 | 12,10,24,24 | 3 | no |

This is the main loop of a game that uses it, with `sprites`, `pad` and `timer` ticked:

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

The machine counts 1 for each function and each parameter, and refuses a program above 254. The editor says how many the table uses, and refuses a table that would be too much by itself. The table is a Studio file, and the machine never reads it.

## 10. Small Windows

Every editor and panel adapts to a narrower window instead of being cut off. Toolbars wrap onto several lines, the sound editor stacks its areas (voices, operators, keyboard, oscilloscope) to fit the width, and the bottom panels scroll. `Ctrl+Shift+M` (Focus Mode) hides every panel to give more room.

## 11. Known Limitations

The debugger works line by line, one statement at a time. A `for(a;b;c)` does not stop on its three parts separately.

## Appendix A. Keyboard shortcuts

| Action | Key |
|---|---|
| New, open, save, save as, save all | `Ctrl+N`, `Ctrl+O`, `Ctrl+S`, `Ctrl+Shift+S`, `Ctrl+Alt+S` |
| Open an example | `Ctrl+Shift+E` |
| Close the tab, detach the editor | `Ctrl+W`, `Ctrl+Shift+D` |
| Open a project, save the project | `Ctrl+Shift+O`, `Ctrl+Alt+Shift+S` |
| Undo, redo | `Ctrl+Z`, `Ctrl+Y` |
| Cut, copy, paste, select all | `Ctrl+X`, `Ctrl+C`, `Ctrl+V`, `Ctrl+A` |
| Find, replace, next, previous | `Ctrl+F`, `Ctrl+H`, `F3`, `Shift+F3` |
| Find in files, go to line | `Ctrl+Shift+F`, `Ctrl+G` |
| Comment, duplicate line, delete line | `Ctrl+/`, `Ctrl+D`, `Ctrl+Shift+K` |
| Move lines | `Alt+Up`, `Alt+Down` |
| Indent, unindent a selection | `Tab`, `Shift+Tab` |
| Completion | as you type, or `Ctrl+Space` |
| Go to definition, rename, format | `F12` (or `Ctrl+click`), `Ctrl+R`, `Ctrl+Alt+L` |
| Bookmarks: toggle, next, previous | `F2`, `Ctrl+F2`, `Ctrl+Shift+F2` |
| Zoom the editor | `Ctrl+wheel`, `Ctrl+=`, `Ctrl+-` |
| Preferences | `Ctrl+,` |
| Focus mode (hide every panel) | `Ctrl+Shift+M` |
| Run, run without breakpoints | `F5`, `Ctrl+F5` |
| Stop, restart, pause, continue | `Shift+F5`, `Ctrl+Shift+F5`, `F6`, `F8` |
| Step over, into, out | `F10`, `F11`, `Shift+F11` |
| Toggle a breakpoint | `F9` (or click the gutter) |
| Check the program | `Ctrl+Shift+B` |
| Show or hide the screen overlays | `F7` |
| Image converter | `Ctrl+Shift+I` |
| The machine's manual | `F1` |

The game pad of the emulated machine is on the arrows, `Z` (A), `X` (B), `Enter` (Start) and `Tab` (Select), and *Run > Joystick Keys* changes these keys. In the editors, `Ctrl+Z` and `Ctrl+Y` undo and redo, `Ctrl+C`, `Ctrl+X` and `Ctrl+V` copy, cut and paste, and `Ctrl+S` saves. The tracker has its own keys, listed in its tooltips: `Space` plays, the keyboard rows play notes, and `,` and `.` change the pattern.

## Appendix B. File formats

Studio reads and writes the files of the machine in the machine's own format, so a file saved in Studio opens on the console, and a file from the console opens in Studio. The table also lists the files that only Studio uses, and the files of other systems.

| File | Size and layout |
|---|---|
| `.SRC` | Lofi source text, one byte a character (Latin-1). Line endings kept as they were. |
| `.BIN` | compiled bytecode, made by the machine's `compile` command |
| `.PAL`, `.PLA`, `.PLB` | 48 bytes: 16 red, 16 green, 16 blue values, 0 to 7 each. `.PAL` is a tiles or bitmap palette, `.PLA` and `.PLB` the sprite palettes A and B |
| `.SPR` | 256 bytes a sprite: 252 bytes of pixels (24 x 21, 4 bits a pixel, two pixels a byte with the left one in the high nibble, row by row), then 4 bytes for the collision box: x1, y1, x2, y2 in sprite pixels |
| `.TLS` | 128 bytes a tile (16 x 16, 4 bits a pixel as above); up to 256 tiles. Studio also reads a file with a 48-byte palette in front |
| `.LVL`, `.MAP` | the map: width (2 bytes, little endian), height (2 bytes), then one byte a cell, the tile number. A file without the 4-byte header is read as a raw grid (Studio asks for its width) |
| `.LAY` | the layers of a map, same header as `.LVL`, then one byte a cell, **one bit a layer** (bit 0 is layer 0, up to 8 layers) |
| `.BMP` | 48000 bytes: the 400 x 240 picture, 4 bits a pixel |
| `.SCR` | 6400 bytes: 3200 glyphs then 3200 colors (high nibble paper, low nibble ink) of the 80 x 40 text screen, followed by 2 bytes of checksum (Fletcher-16) |
| `.INS` | 54 bytes: one YM2612 instrument |
| `.SYN` | 16 bytes: the digital synth's registers (Studio's own format) |
| `.M8S` | a tracker project: starts with `M8S1`, then the song settings, the patterns (tracks as lists of events, repeated or transposed tracks stored as references) and the instrument bank |
| `.DPC` | raw Micro-8 DPCM: 4-bit codes, two a byte, the high one first, 32 kHz or 16 kHz |
| `.WAV` | PCM audio |
| `.EXT.json`, `.NOTES.json` | Studio's own companions of an `.M8S`: pattern lengths and effects, step notes. The machine ignores them |
| `.LAYERS.json` | Studio's own companion of a Paint picture: its layers (zlib, base64), their names, visibility and palette, and the hash of the picture file they match. The machine ignores it |
| `.events.json`, `.events.csv`, `.vgm` | tracker exports for a port: note events (§9.6), and a VGM 1.50 file of the YM2612 register writes of FM1 to FM6 |
| `.ico`, `.png`, `.gif`, `.tga`, `.pcx`, `.iff`, `.kla`, `.scr` | pictures Paint and the Image tools open and write: Windows icon, PNG, GIF, TGA, PCX, Amiga IFF ILBM, C64 Koala (10003 bytes, 160 x 200), ZX Spectrum screen (6912 bytes, 256 x 192) |
| `.chr`, `.2bpp`, `.4bpp`, `.bin`, `.sms` | console tile files the converter writes and the sprite and tile editors read: NES (2 bits, 16 bytes a tile), Game Boy (2 bits), SNES (4 bits planar, 32 bytes), Mega Drive (4 bits packed), Master System; the palette goes in a `.pal` of the system's own bytes |
| `.M8P` | a Studio project: a small JSON manifest, with an 8.3 name |
| `.ENT` | a Studio entity table (section 9.11): JSON text, one record for each kind of thing. The machine never reads it |

## Appendix C. Troubleshooting

**The program does not run, F5 does nothing.**

The **Problems** panel lists what the compiler of the machine would refuse. Click an entry to go to its line. Studio does not run a program that the real machine would reject.

**The arrows do not move anything.**

Click the Micro-8 screen once. The keyboard goes to the panel that has the focus.

**A sprite is not on the screen.**

Check these points, in this order:

1. The sprites layer is on (`poke(0x2F00,...)` with bit 2 set).
2. `sprUpdt()` was called after `sprPos`.
3. The position is inside the visible area, X 48 to 847 and Y 42 to 521. (0,0) hides a sprite.
4. The image number exists.
5. The palette of the sprite holds the colors you think. Index 0 is transparent.

The **Hardware** panel shows the values of the registers.

**Two sprites "collide" at the start of the game.**

Hidden sprites sit at (0,0), where they overlap each other. Make sure a sprite has been placed and shown (`sprUpdt()`) before you test it, as the tutorial does at the end of `startGame`. `View > Overlays` shows it: *Sprites parked at 0,0* lists them, and *Sprite boxes* turns red what touches.

**The colors are wrong.**

The sprite, tile and bitmap palettes start with the default values of the machine, which are not those of your picture. Load a `.PAL` or `.PLA` (`loadPal`), or set the values with `poke` to `0x1170` (tiles), `0x11A0` (bitmap), `0x11D0` and `0x2FA0` (sprites).

**A number goes negative, or wraps, for no reason.**

Integers are 16 bits, so 200 * 200 is -25536. Keep products under 32767, or scale the values. A shift is cheaper than a division.

**"int to byte needs an explicit (byte) cast".**

Add the cast: `sprPos((byte)(3+i),x,y)`. The compiler of the machine refuses the line without it, and so does Studio.

**Printed text is black.**

`print` writes black on transparent. Set the color bytes (`0x1E80`) after printing, or use the color control glyphs of the machine's `print`.

**A file is not found on the machine.**

Names are 8.3 (`HUNT.SPR`), and the program must be run from the folder that holds the files (`cd HUNT`). `Check Project` reports the names that the file system of the card would refuse.

**The source size turns red in the status bar.**

The size is over the limit of the machine's own text editor, which is 8 KB by default and can be changed in Preferences. A bigger program still compiles and runs. To edit it on the console itself, split it into several files.

**The game is slow in Hardware Speed (X1).**

A frame does too much. Move work out of the loop (precompute tables, test fewer things), and use `byte` and `int` rather than `real`.

**There is no sound.**

`Tools > Sound` must be on. For FM sounds, a program has to call `ymInit()` and `ymVoice()` before `ymNoteOn()`. For songs, `songLoad()` does it.

**The layer colors are hard to see on my map.**

Each layer has a fixed color (yellow, blue, green, red, purple, teal, orange, white). Use *All layers* to see small squares, or use another layer for the same data.

**Where are Studio's settings?**

In the portable version, they are in the `data` folder next to `Micro8Studio.exe`, and the whole folder moves to another PC as it is. In the installed version, they are in `%APPDATA%\BSM\Micro8Studio`, and your card is in the Datas folder (§1).

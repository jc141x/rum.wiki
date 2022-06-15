# Game Library

This page explains how to setup a game library.

A game library is a directory that contains a directory for each installed game. Each game directory should contain one or more executable files to launch the game.

Example game library:

```
/home/<user>/Games/rum
├─+ Antichamber
│   ├─+ game
│   ├── start.sh
│   └── update-runtime.sh
├──+Bioshock
│   ├─+ game
│   └── start.sh
├─+ Death.Stranding
│   └── start.sh -> /home/daan/Games/death-stranding/Death.Stranding/start.sh
├── Factorio -> /home/daan/Games/factorio
├─+ GRIP
│   ├─+ game
│   └── start.sh
├─+ RimWorld
│   ├─+ game
│   ├── gameinfo
│   ├── start.sh
│   └── update-runtime.sh
└──+ subnautica
    ├──+ game
    ├── start.sh
    └── winetricks
```

In this case `~/Games/rum` would be the path to add to library paths in the settings.

Note that both symlinked directories and symlinked files are supported.

if you have a johncena141 game, you can move the `.tar.zst` file to your library and run 

```sh
tar -xvf <file>
```
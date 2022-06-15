# Game Library

This page explains how to setup a game library.

A game library is a directory that contains a directory for each installed game. Each game directory should contain one or more executable files to launch the game.

Example game library:

```
/home/<user>/Games/rum
├─+ GRIP
│   ├─+ files
│   └── start.w.sh
├─+ RimWorld
│   ├─+ files
│   ├── gameinfo
│   ├── start.n.sh
```

In this case `~/Games/rum` would be the path to add to library paths in the settings.

Note that both symlinked directories and symlinked files are supported.

if you have a johncena141 game, you can move the `.tar.zst` file to your library and run 
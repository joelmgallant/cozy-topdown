# Getting started

This guide assumes no programming experience. Plan on about 30 minutes to get set up,
then you can start changing the game.

## 1. Install the tools

1. **GitHub account**: if you don't have one, sign up at <https://github.com>.
2. **Accept the invite**: Joel will add you as a collaborator. Accept it from the email
   or at <https://github.com/joelmgallant/cozy-topdown/invitations>. Until you do, you
   can download the project but can't save changes back to it.
3. **Godot 4.7**: download the *standard* version (not .NET) from
   <https://godotengine.org/download>. It's a single app with no installer. On a Mac, drag
   it into Applications.
4. **GitHub Desktop**: download from <https://desktop.github.com> and sign in with your
   GitHub account. It's the friendly way to share changes, so you never need the command line.

## 2. Get the project

1. In GitHub Desktop: **File → Clone Repository**, pick `joelmgallant/cozy-topdown`,
   and choose where to save it.
2. Open Godot. In the Project Manager click **Import**, browse to the folder you just
   cloned, select `project.godot`, then click **Import & Edit**.
3. The first open takes a minute while Godot imports the art.
4. Press **F5** (or the ▶ button at the top right) to play. Press **F8** or close the
   window to stop.

## 3. The Godot editor in 60 seconds

- **FileSystem** (bottom left): every file in the project. Double-click a scene
  (`.tscn`) to open it.
- **Scene** (top left): the pieces ("nodes") that make up the open scene, as a tree.
  Everything in Godot is built from nodes: a sprite, a sound, a collision shape.
- **Inspector** (right): the settings of whichever node you clicked. Most changes in
  this guide happen here, with no code involved.
- **Viewport** (middle): the level itself. Scroll to zoom and middle-drag to pan.
- **F6** plays only the scene you have open, which is handy for testing one level.

If you only do one thing first, take the free [Godot editor tour](https://docs.godotengine.org/en/stable/getting_started/introduction/first_look_at_the_editor.html).

## 4. Your first five changes

Each of these takes about 5 minutes. Press F5 after each one to see the result.

### Change what an NPC says

1. Open `Scenes/Levels/MainFloor.tscn`.
2. In the Scene tree, expand **NPCs** and click **NPC**.
3. In the Inspector, find **Line 1**. It's a list of things the NPC says, and one is
   picked at random each time you walk up. Edit the text or add more lines.

### Paint the map

1. Open a level and click the **TileMap** node (under **Scene**).
2. The **TileMap** panel opens at the bottom with the tileset.
3. Pick a tile, then click or drag in the level to paint. Right-click erases.
   Walls already have collision, so the player won't walk through them.

### Place more coins

1. In a level, expand **Pickups**, click an existing coin, and press **Ctrl+D**
   (Cmd+D on a Mac) to duplicate it.
2. Drag the copy somewhere new in the viewport.
3. Alternatively, drag `Scenes/Interactables/Coin.tscn` from the FileSystem straight
   into the level.

### Swap the music

1. Put a music file (`.ogg` works best) into `Art/Audio/`.
2. In a level, click **Scene → AudioStreamPlayer**.
3. Drag your file from the FileSystem onto the **Stream** setting in the Inspector.

### Draw a new player sprite

1. The player's frames are separate PNGs in `Scenes/Player/Sprite/` (`Player_Idle1.png`
   and so on), each 32×32 pixels.
2. Open one in a pixel-art editor and draw over it at the **same size**:
   [Aseprite](https://www.aseprite.org) (paid, the favourite), [LibreSprite](https://libresprite.github.io)
   (free), or [Piskel](https://www.piskelapp.com) (free, runs in the browser).
3. Save over the original file. Godot picks up the change when you switch back to it.

## 5. Saving and sharing your work

Godot saves files on your computer, and GitHub Desktop shares them. The loop:

1. **Pull** first: in GitHub Desktop, click **Fetch origin** and then **Pull**, so you
   start from the latest version.
2. Make your changes in Godot and save them (**Ctrl/Cmd+S**).
3. In GitHub Desktop you'll see the changed files. Write a short summary of what you
   did, for example "Repaint basement floor" or "New NPC dialogue", then click **Commit to main**.
4. Click **Push origin**. Now the other person can pull your changes.

### Two habits that save headaches

- **Say who's editing which scene.** Godot scene files don't merge well. If you both
  edit `MainFloor.tscn` on the same day, one person's work gets painful to combine.
  A quick "I'm working on the basement tonight" message avoids it.
- **Pull before you start, push when you stop.** Small, frequent commits are easier
  to untangle than one giant one.

If GitHub Desktop ever says there's a **conflict**, don't panic and don't delete
anything. Stop and ask Joel.

## What next?

The welcome sign in `MainFloor` still lists punch and kick controls from the original
template, and the basement NPC still yells for help. Those are good first things to
change once you decide what the game is about. When you want to understand how things
work under the hood, see [LEARNING.md](LEARNING.md).

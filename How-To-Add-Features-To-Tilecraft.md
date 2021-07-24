If you enjoy playing TileCraft, you may want to remix the project to add something new to the game, whether it's new tiles, a new interface, etc. This page will explain how you can successfully add new, fun features to your TileCraft remix.

# General Help

Whether you're adding tiles or new interface packs, these steps are essential:

1. Make sure you're using the _current_ version of the game. This will usually be the top project in the TileCraft Studio, or you can use GitHub.

2. Make sure what you're adding isn't already a feature. Before you add, say, a new tile, check the "tiles" sprite to see if it's already a thing. We don't want 2 types of Flower Grass or Lava!

# Adding Tiles

1. Create a new costume in the "tiles" sprite. 

2. Design your tile. Your tile must be _15 by 15 pixels_ and MUST be in bitmap! There's really no limits other than that so be creative!

3. There's no need to code anything when adding tiles, as the project will automatically put any costumes into the Palette. 

# Adding a New Interface Style

1. Duplicate the "cartoonTextures" sprite or any of the other button sprites. Make your new button go to it's proper place in the selection menu. Make sure you design the button with the colors you have in mind, and do NOT change the structure of the button.

2. Now, edit all of the compatible buttons in the project by adding a new costume to each, using your new design. The list of sprites you'll need to edit is as follows: _Menu_, _load_, _create world_, _confirm_create_, _sample_, _secret_settings_, _dismisssample_, _save_, _TileCraft Studio_, _touch_mode_, _PauseMenu_, _OpenPalette_, _touch menu_, and _delete mode_.

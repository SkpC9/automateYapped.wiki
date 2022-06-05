# A guide for using Vortex, Mod Engine 2 and Seamless Co-op together

Some instructions copied from [this guide](https://www.nexusmods.com/eldenring/articles/94) by [MintedTea](https://www.nexusmods.com/eldenring/users/6027474) and [TheFairHairedBoy](https://www.nexusmods.com/eldenring/users/5419550)

Seamless Co-op can be used solely for seperate save files. If combined with Vortex, users can easily switch between modded game and base game for online stuff. Vortex is also a powerful tool to manage mod file conflicts

* Make sure that you have a clean install of Elden Ring. As in, absolutely NO MODS installed. Completely re-download the game if you have to. If you aren't willing to make sure of this, I am not responsible for this method not working.

* First install [Vortex](https://www.nexusmods.com/about/vortex/)

* Then open Vortex, follow this picture to configure Vortex to work with Nexus

  ![image info](./guide_for_vortex_imgs/init_configure_vortex.png)

* After that install [Elden Ring Support For Vortex](https://www.nexusmods.com/site/mods/370?tab=files) using the mod manager download option

  ![image info](./guide_for_vortex_imgs/download_extension.png)

* Then in Vortex's Games tab, search Elden Ring and click manage

  ![image info](./guide_for_vortex_imgs/manage_game.png)

* You can set Vortex download and mod path in the Settings tab if needed

* Download Elden Mod Loader from Nexus. You can find it [here](https://www.nexusmods.com/eldenring/mods/117). Elden Mod Loader is used for Seamless Co-op mod.

* In Vortex's Mods tab, click install from file, and choose the downloaded Elden  Mod Loader zip and install.

  ![image info](./guide_for_vortex_imgs/install_modloader.png)

* After installation, it should be automatically enabled. then download ModEngine2 zip from [here](https://github.com/soulsmods/ModEngine2/releases)

* Like Elden Mod Loader, install ModEngine2 using install from file option

* After installation, right click on mod name and select open in file explorer

  ![image info](./guide_for_vortex_imgs/open_mod_in_explorer.png)

* You have to move the contents inside ModEngine-2.0.0-preview3-win64 folder out to make it look like this(Otherwise files will be deployed to a wrong location)

  ![image info](./guide_for_vortex_imgs/modengine2_movecontents.png)

* Then you can delete the ModEngine-2.0.0-preview3-win64 folder since it's now empty

* Download Seamless Co-op mod [here](https://www.nexusmods.com/eldenring/mods/510?tab=files)

* In Vortex, right click on the former installed Elden Mod Loader and open in file manager. Copy files from seamless coop mod zip to make the file tree look like this:(don't forget to enter a password in cooppassword.ini)

        file structure
        │  dinput8.dll
        │  launch_elden_ring_seamlesscoop.exe
        │  mod_loader_config.ini
        │
        ├─mods
        │  │  elden_ring_seamless_coop.dll
        │
        └─SeamlessCoop
                cooppassword.ini

* Then click Deploy Mods in Votrex

* **IMPORTANT**

  Open Game Mods Folder and use launch_elden_ring_seamlesscoop.exe to launch the game. Create a character and load into the game. Then you can close the game. This is for creating the separate save files(the .co2 one). After this the seamlesscoop.exe is not needed.

  ![image info](./guide_for_vortex_imgs/open_game_mods_folder.png)

* In Vortex's Dashboard tab, click add tool, new, and in target navigate to game install folder and select launchmod_eldenring.bat. This is used for launch the modded game later on.

  ![image info](./guide_for_vortex_imgs/set_tool.png)

* You can make this primary so that when you click the play button in the top left corner, the launchmod_eldenring.bat will be launched.

  ![image info](./guide_for_vortex_imgs/set_primary.png)

* Now you can install other mods through Vortex. Keep in mind that you may need to manually change the file structure of the mod to make it be deployed to ModEngine2's mod folder. And don't forget to Deploy Mods before launching the game.

* For mod file conflicts, see this [wiki](https://wiki.nexusmods.com/index.php/Managing_your_Load_Order)

* If you want to play your non-modded save and game, simply click Purge Mods from Vortex, then launch the game through steam. If you want to play your modded save and game, simply click Deploy Mods from Vortex, then launch the game through Vortex.

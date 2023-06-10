# Overview

Doom Loader is a simple Delphi VCL application that allows you to configure multiple Doom engines and launch one of these with various IWADs, PWADs and extra options.

![](https://github.com/DGH2112/Doom-Loader/blob/Development/Images/DoomLoader.png)

# Game Engines

At the top of the application's main window, you can configure multiple DOOM game engines with the **Add**, **Edit** and **Delete** buttons. You can also order these engines using the **Up** and **Down** buttons. The default name for the engines is their EXE name but you can change these by clicking on the name or pressing F2 to edit the name.

# WAD Files

Below the Game Engines is an area where you can specify where all your WAD files are stored (including in a hierarchical folder structure). When configured, IWADs and PWAD will be populated in the lower left and centre panes respectively. The application searches recursively for WAD files so you can organise them how you would like.

The application checks each WAD file to determine whether it is an IWAD or a PWAD and places them in the appropriate pane. There are occasions where an IWAD is actually a PWAD. HEXDD is one instance. The applications settings are stored in an INI in your user roaming folder and you can edit this to add other exceptions if you come across them. Once configured, the IWAD will appear in the PWAD pane.

The application will remember which IWADs have been associated with a PWAD and will automatically select that IWAD when a PWAD is selected. This selection is stored when the game engine is launched.

Finally, if there is a text file associated with a PWAD, this will be displayed in the right-most pane when the PWAD is selected so you can read information about the PWAD (like which maps it replaces).

# Extra Options

Below these panes, there is an edit box for additional game options which you would like to pass to the gaming engine selected.

The extra options are remembered for either each Game Engine, IWAD or PWAD depending upon the configuration in the options dialogue (see below). These options are stored when the game engine is launched.

# Options

The options dialogue provides some flexibility as follows:

![](https://github.com/DGH2112/Doom-Loader/blob/Development/Images/Options.png)

## Options

There are 2 main options that Doom Loader provides as follows:

- Pause the system media player music before launching;
- Restart the system media player music after finishing.

Both of these options send a VK_MEDIA_PAUSEPLAY keyboard message to the system to pause and restart the media player. They are disabled by default. There doesn't seem to be any way to determine if music is playing so if music is stopped it will restart when launching a game.

## Extra Options

This option allows you to configure how the extra options are associated as follows:

- Extra options are associated with Game Engines;
- Extra options are associated with IPWADs;
- Extra options are associated with PWADs.

## VCL Theme

The application has VCL styles enabled and various styles embedded within the application. Here you can select which theme you would like the application to be displayed with (the default style is the current Window's theme, i.e. unthemed).

# About

This dialogue just provides information about the version of Doom Loader and information about its GP3 license.

![](https://github.com/DGH2112/Doom-Loader/blob/Development/Images/About.png)

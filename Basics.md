## Getting Started
Welcome to **AudioTiles**! If you haven't already, check out the [installation](https://github.com/audiotiles/audiotiles/wiki/Installation) page to get the app up and running on your Android device. 


**AudioTiles** is a soundboard-like application for creating highly customizable arrangements of buttons (called **tiles**) that can be mapped to play any on-device sound files (user provided or packaged with the app), allowing powerful control over playback and organization of sounds. Its primary use is in creating ambiance and adding sound effects to tabletop RPG, game nights, or other themed events. Let's take a look at what happens when you first run the app, then discuss how to create & arrange tiles, as well as map them to sound files on your device.

#### First Run
When the app opens for the first time, you will be greeted with a tutorial. You can page through to see the basic features or exit, after which the app will ask you if you'd like to extract an example layout and sound pack. **This is how you can access the free sounds** that come with the app. If you do not choose to do this now, you will have to manually delete your profile.json in the app's persistent data folder to get the prompt to come up again if you want to extract the sound 
pack at a later time.

Then, the app will proceed to an empty layout like the one below. Time to make some tiles!

<img src="https://i.imgur.com/rHtqoDT.png" width="40%">

--- 

### Creating and Arranging Tiles

When creating and arranging tiles, it is often useful to be in **Edit Mode**. Edit Mode can be activated by pushing the Edit Mode toggle in the **Top Menu Bar**. When in Edit Mode, you will see a faint grid to help in planning tile arrangements. Tile sizes will always be in grid units: 

<img style="display:inline-block;"  src="https://i.imgur.com/Mc2wrcA.png" width="40%"><img 
 style="display:inline-block;" src="https://i.imgur.com/dkDrvDZ.png" width="40%">

To add a tile, tap the Add Tile button in the Top Menu Bar:

<img src="https://i.imgur.com/i2cyjZL.png" width="40%">

Newly created tiles will always appear in the upper right corner:

<img src="https://i.imgur.com/W4njBAC.png" width="40%">

To move a tile, simply drag it with your finger **(You must be in Edit Mode)**:

<img  style="display:inline-block;" src="https://i.imgur.com/ju4lZot.png" width="40%"><img style="display:inline-block;" src="https://i.imgur.com/g5qAIYx.png" width="40%">

Repeat these steps to create as many tiles as you can fit on the screen. If you run out of space, you can always create another **Layout** and add more tiles (see the **Layouts** section of this page for more info).
To map a sound and access the powerful customization options for a Tile, you need to open the tile's **Settings** screen. To access the Settings for a tile, tap the tile **while in Edit Mode**:

<img src="https://i.imgur.com/QujF6gX.png" width="40%">

This will bring you to the Settings screen for the tile you tapped. Here are many options for controlling the look & feel (label text & color, background color, tile size, etc) as well as playback behavior of the tile. See **Mapping Sounds** on this page or [Advanced Features](https://github.com/audiotiles/audiotiles/wiki/Advanced) for more detailed descriptions of the features on this screen.

<img src="https://i.imgur.com/n1atOB7.png" width="40%">

---
### Mapping Sounds

To map a sound to be played when a tile is tapped, you need to access the **Settings** screen for that tile. To do this (assuming you have already created a tile):
1. Make sure you are in **Edit Mode** (tap the Edit Mode button in the Top Menu Bar if you aren't)
2. Tap the tile to access its Settings

You should now be at the Settings screen for the tile, which will look something like this:

<img src="https://i.imgur.com/n1atOB7.png" width="40%">

3. To set the sound, tap the **Sound** input field. This will bring you to the **File Chooser** screen to select a sound file to associate with the tile. 

<img  style="display:inline-block;" src="https://i.imgur.com/3sCwChW.png" width="40%"><img style="display:inline-block;" src="https://i.imgur.com/W5IM7Fw.png" width="40%">

4. The File Chooser screen can be used like a regular file browser. You can navigate using the path input (*left image*), and the results list will update as you navigate. To select a sound, tap the desired file in the results list (*right image*). The search input field can help you find a specific sound file within the current folder.
 
<img style="display:inline-block;" src="https://i.imgur.com/IxHlq7f.png" width="40%"><img style="display:inline-block;" src="https://i.imgur.com/qMVPEFF.png" width="40%">

5. Once you have the desired sound file selected and its name appears above the path input field, tap the **Load** button to load the file. **Supported formats include MP3, OGG, AIFF, and WAV**
---
### Sound Packs
Fresh out of sound files? No problem, you can use ours! AudioTiles currently comes with 2 free sound packs you can extract and use in your layouts. To get a sound pack...
1. Go to the *Hamburger Drawer*, select *Sound Packs*. There you should see the following menu:
<img style="display:inline-block;" src="https://i.imgur.com/MaH84oJ.png" width="40%">

2. To download / extract a sound pack, click the download icon on the right. The sound files for the free packs (which come built into the app) will extract to the AudioTiles files directory on the device (should be something like /storage/emulated/0/Android/data/com.bearcrow.audiotiles/files/packs/<sound_pack_name>/sounds). They also each come with a free layout that is extracted to the /files/packs/<sound_pack_name>/layouts/ folder! 
3. The sounds are ready to map normally.
---
### Sound File Location Management

Android frequently changes the way apps can authorize themselves to access files. As of 11/19/2023 apps targeting the current API must request explicit permission from the user to access files by file type to access files outside their special app folder created by android for the app. As a result, where you place your files on your device matters greatly and can prevent AudioTiles from being able to load them. The safest way to ensure your sound files are available to AudioTiles is to place them in the aforementioned special folder. For most devices this will look something like `/storage/emulated/0/Android/data/com.bearcrowstudios.AudioTiles/files/`. This is also where any downloaded sound packs & layouts you save will be placed and is guaranteed to be readable by the app without any extra permissions. As of this writing, the app is designed to ask for permissions to externally stored audio files as well. This has been tested with the downloads folder across several devices & android versions (`/storage/emulated/0/Android/Download`) but if you are having trouble loading sound files and have placed them in a location other than the two listed, first verify you can load sounds from one of these locations and manage your file locations accordingly.  

---
### Layouts

A **Layout** is a save file for an arrangement of tiles. Multiple Layouts can be opened at once, and behave like tabs in a file editor. This enables you to quickly switch back and forth between Layouts to control the playback of one or more tiles from multiple layouts at once. Layouts are stored as .layout files in the app's data folder on your device (underneath files/layouts by default). Layouts are formatted as plain text **json**, ready for direct editing by those who desire (see [Advanced Features](https://github.com/audiotiles/audiotiles/wiki/Advanced) for an example).

---
#### Layout Management

The current tile arrangement can be saved into a Layout by following these steps:
1. Tap the **Hamburger Drawer Menu** button in the **Top Menu Bar**:

<img src="https://i.imgur.com/I9DZeRK.png" width="40%">

2. Select **Save Layout**

<img src="https://i.imgur.com/1dFVpXx.png" width="40%">

3. Use the **File Chooser** to choose a destination for your file (.layout will automatically be appended to the file name if it's not already there). To enter the file name, tap the input field labeled "Layout" (*first input field from the top in the image below*):

<img src="https://i.imgur.com/X6BWqC7.png" width="40%">

4. Tap **Save** at the bottom of the screen.

The corresponding tab in the **Layout Bar** should update to reflect the name of your newly saved layout. 

To Load a previously saved Layout:
1. Tap the **Hamburger Drawer Menu** button in the **Top Menu Bar**:
2. Select **Load Layout**
3. Use the **File Chooser** to choose the source file
4. Tap **Load**

The app will load the layout and update the **Layout Bar** to include a tab for it:

<img src="https://i.imgur.com/Wk7q258.png" width="40%">

To Close the currently focused Layout:

1. Tap the **Hamburger Drawer Menu** button in the **Top Menu Bar**:
2. Select **Close Layout**
3. A confirmation dialog will prompt you to ensure all desired changes have been saved before closing. If you are sure you have the layout saved as you want it, tap **OK** to close the layout.

#### Navigating Layouts

When multiple Layouts are opened, the **Layout Bar** will show multiple tabs, one for each open layout. You can quickly switch between layouts by tapping the tabs in the Layout Bar. You can use, create, arrange, and edit tiles as normal in the the currently displayed layout. The tab corresponding to the currently focused layout will have it's name _underscored_.

<img src="https://i.imgur.com/zGpQB9F.png" width="40%"><img src="https://i.imgur.com/Wk7q258.png" width="40%">
---
### Track View

By default, Layouts are displayed in **Tile View**. This is the view in which you are likely to spend most of your time, playing sounds via tapping on tiles. AudioTiles also provides an additional view of your layout called **Track View**, which exposes some more precise playback controls in a play-list style UI

To toggle between the Track View and Tile View, tap the **View Toggle** in the Top Menu Bar:

<img src="https://i.imgur.com/5SCVZTO.png" width="40%">

This will switch between Tile View and Track View. The Track view (for a layout with many tiles) will look something like this:

<img src="https://i.imgur.com/PozFMAf.png" width="40%">

Each tile will have its own row in the Track view, with quick playback controls allowing you to stop, pause, restart, seek, and adjust volume on the fly. Additionally, up and down arrows in the upper right corner of a row will change the order for the tile in track view (and also it's layer in tile view, in case you have tiles beneath other tiles and want to bring them to the foreground). 

To return to Tile View, simply tap the View Toggle again.

#### Playlist Mode

As of AudioTiles 2.0, you can now switch your layout between normal mode and **Playlist Mode**. Playlist mode will play your sounds one at a time, in the order they appear in the Track View. This is useful if you have a set of ambience files you want to play one after the next. 

To toggle playlist mode on/off, Long press the Layout tab you want to switch, then tap the Playlist Mode option from the menu. When in Playlist Mode, the Layout will appear as below, with playback controls for the currently active track pinned at the top of the list:

<img src="https://i.imgur.com/JF62dA1.png" width="40%">
---

### But Wait, There's More!

AudioTiles offers many features beyond what are described on this page. To read more about what you can do with your tiles, check out the [Advanced Features](https://github.com/audiotiles/audiotiles/wiki/Advanced) page.
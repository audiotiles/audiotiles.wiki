### Advanced Features

If you've made it this far, you're ready to dig in to some of the more detailed features of AudioTiles. Please note that this section of the Wiki will assume a basic familiarity with the app, such as how to navigate between the main menus and screens and use the file chooser screen (if this is starting to scare you, fear not! Just give the [Basics](https://github.com/audiotiles/audiotiles/wiki/Basics) page a look.)

---

### Tile Customization

The large majority of tile customization happens in the **Settings** screen. A screenshot of the full screen is below for reference:

<img src="https://i.imgur.com/yhjeozK.png" width="40%">

#### Look & Feel

On the settings screen, there are several options for controlling the look & feel of tiles. They are listed below in the order they appear on the Settings Screen:
1. **Label Sizing**: This setting governs how the label (the text displayed within a tile) will fill the tile. There are 3 modes to choose from: **Wrap**, **Single Line**, and **Truncate**. If set to _Wrap_, the text inside a tile will be allowed to wrap to subsequent lines if any are needed. If set to _Single Line_, the text will stay on a single line and not be allowed to wrap. If set to _Truncate_, the label text will appear on a single line and be cut off in the case of overflow. For _Wrap_ and _Single Line_ modes, lines will overflow the tile boundary depending on **Label Size** if **Auto Size** is disabled. 

|Wrap | Single Line | Truncate|
|--- | --- | ---|
|<img src="https://i.imgur.com/Ji7gIxf.png" width="90%">|<img src="https://i.imgur.com/nX9qL1A.png" width="90%"> |<img src="https://i.imgur.com/ZDmIy4y.png" width="90%">|

2. **Label Orientation**: This setting determines the direction in which label text is displayed. If set to _Horizontal_, text will be displayed normally from right to left. If set to _Vert UP_, the text will read from bottom to top, and if set to _Vert DOWN_, the text will read from top to bottom.

|Horizontal| Vert UP | Vert DOWN |
|--- | --- | ---|
|<img src="https://i.imgur.com/Ji7gIxf.png" width="90%">|<img src="https://i.imgur.com/9AwrlGG.png" width="90%"> |<img src="https://i.imgur.com/g0CVQeO.png" width="90%">|

3. **Label Size**: Allows the user to set a font size. Ignored if **Auto Size** is enabled.
4. **Auto Size Label Text**: when enabled (enabled by default), this toggle sizes the text to neatly fit inside the tile boundary. If disabled, Allows overflowing / truncation of the text depending on **Label Sizing** (see item 1 in this list). 
5. **Label Color**: Allows the user to set a color for the label text. Tapping the displayed color box will open a color chooser like the one for **Background Color** to pick a color (supports HTML hex notation)

<img src="https://i.imgur.com/a7uckKm.png" width="50%">

6. **Tile Width/Height**: These settings allow the user to set the width and height (in grid units). In the example below, the width has been set to 4, and the height to 2: 

<img src="https://i.imgur.com/wsPNDHl.png" width="50%">

7. **Background Color**: Allows the user to specify a color for the background of a tile. 

<img src="https://i.imgur.com/gX5QtKH.png" width="50%">

#### Playback Options

Also on the settings screen are a number of options to control the playback of a sound for a specific tile. They are detailed below in the order they appear on the settings screen:
1. **Fade In/Out**: Allows the user to specify a Fade in / out duration for the sound to be played, in seconds. This will linearly ramp up the volume from 0 to **Volume** (that is, whatever the user has set the playback volume slider to be) over the course of **Fade In** seconds at the beginning of playback, and from **Volume** to 0 at the end of playback. Note that this behavior is not restricted to only the beginning and ends of the sound file itself, but will also apply if the tile is tapped during playback (for example, if the tile playback behavior is set to pause the sound if already playing, and a Fade Out duration has been set, the audio will fade out and then pause, and similarly from resuming paused playback for Fade In).  
2. **When Tile is Touched**: This specifies the playback behavior for the sound upon tapping the tile. If the sound is not currently playing, touching a tile always initiates playback. For when a sound is being played, 3 options are available:
..* **Stop**: The playback stops and the play position is set to the beginning of the sound clip. Touching the tile again will start playback from the beginning. 
..* **Pause**: The playback stops and the play position is left where it was. Touching the tile again will resume playback from the stopped position.
..* **Restart**: Most useful for sound effects or virtual instruments, the playback stops and immediately begins again at the beginning of the clip. 
3. **Loop** Toggle: When enabled, a tile will loop playback of the audio clip (that is, begin playing from the beginning immediately upon reaching the end of the clip). 
4. **Loop Interval**: As of AudioTiles 2.0 you have the ability to add a randomized intermittent wait period before replays of the sound. This enables the creation of procedurally generated soundscapes where you can layer sound effects for a more unique, natural feel. For example, instead of a long, fixed jungle ambience track that loops, you could create one out of multiple small sound bytes (bird calls, leave rustles, bug chirps, etc) that repeat randomly, creating a new experience each time. The Loop Interval takes 2 values which show as " X +/- Y". Interpret this as " wait X seconds give or take Y seconds between each replay of the sound". For these settings to take effect, the loop checkbox must be checked (the box is on the far right of the loop field). The actual wait between each replay will be sampled from this setting.

#### Sound Type

AudioTiles 2.0 introduces the concept of **Sound Types**, which helps the user optimize tile performance. A tile can be set to one of two Sound Types: **Ambience** or **Effect**. These correspond to the two types of playback engines in Android: one for short clips (such as sound effects) that are fully loaded into memory, and one for longer files that are streamed so they take up less space in memory. Setting tiles to the appropriate Sound Type will help avoid using more memory than necessary, allowing you to have more layouts (and more tiles) loaded at a time. For short sounds such as sound effects, choose the **Effect** type, and for longer sounds like ambiences, choose the **Ambience** type. 

---

### Tile Management

#### Copy, Paste, Delete

Tiles can be copied, pasted, and deleted right from the Tile View. To copy a tile, long press the tile until the **Tile Side Menu** appears. Then tap **Copy Tile**. To paste, long press anywhere in an empty spot of the Tile View workspace until the **Tile View Side Menu** appears. Then, tap **Paste Tile**. There is also an option to delete in the tile side menu. As a result, there is alsy a **Paste Last Deleted Tile** action as a convenience for accidental deletions (you can also delete a tile from the settings screen).

#### Loading All Sounds from a Folder

There are a couple ways to avoid tediously creating tiles for each sound from a set they have already organized into a folder on their device. One is to generate your own json and save it to a layout file, but for the less programatically inclined, AudioTiles has a **Add All Sounds from Folder** option in the **Hamburger Drawer Menu**. This will allow you to select a directory, from which all compatible sound files will automatically be loaded into tiles on the layout. **NOTE**: The tiles will initially be stacked on top of one another, and will need to be moved in the Tile View.
 
### Playing All Sounds in a Layout

Sounds can be organized into layouts in such a way that a layout can comprise a "scene", consisting of ambiences and sound effects on randomized loops. Consequently, activating a full scene can be cumbersome if you were to need to tap each tile individually to start its sound. Conveniently, you can activate all tiles in a layout simply by tapping the layout button in the layout list once the layout has already been opened, allowing the capability to switch from scene to scene quickly by using the Stop All button in the main menu, and then double-tapping the desired layout button.


### Advanced Layout Management

#### Duplicating a Layout

To duplicate a layout, simply navigate using your file browser of choice to the layout file, and copy it to a different name. It may then be opened and edited separately from the original. 

#### Load all Layouts in a folder

To avoid tediously opening many layouts from a set you have created, AudioTiles provides a **Load Layouts from Folder** option in the **Hamburger Drawer Menu**. Simply open the menu (top right button in the Top Menu Bar), tap **Load Layouts from Folder** and use the file chooser to select a directory. All compatible layout files will be opened and appear in your Layout Bar. Particularly useful for GM's quick loading of all the layouts that correspond to one of their many campaigns.

#### Layout Format (JSON)

For the super users out there, layout files are nothing more than json that specify tile positions & configuration. For your convenience, below is a screenshot of an example layout and corresponding json for the .layout file:

<img src="https://i.imgur.com/OAqhI9V.png" width="50%">

JSON Code:
```
{

   "tiles":[

      {
         "x":0,
         "y":0,
         "w":4,
         "h":4,
         "color":"FFC3D7",
         "labelColor":"000000",
         "sound":"[persistent]/starter_pack/bard_song.mp3",
         "label":"Bardic Inspiration",
         "labelWrap":1,
         "labelSize":36,
         "autoLabelSize":true,
         "labelOrientation":0,
         "loop":true,
         "touchBehavior":0,
         "fadeIn":0.0,
         "fadeOut":0.0,
         "volume":0.422066330909729
      },

      {
         "x":6,
         "y":4,
         "w":4,
         "h":4,
         "color":"4A66FF",
         "labelColor":"000000",
         "sound":"[persistent]/starter_pack/storm_CC.mp3",
         "label":"Storm",
         "labelWrap":1,
         "labelSize":36,
         "autoLabelSize":true,
         "labelOrientation":0,
         "loop":false,
         "touchBehavior":0,
         "fadeIn":0.0,
         "fadeOut":0.0,
         "volume":1.0
      },

      {
         "x":-1,
         "y":4,
         "w":4,
         "h":4,
         "color":"FD3B3B",
         "labelColor":"000000",
         "sound":"[persistent]/starter_pack/combat_ambience.mp3",
         "label":"Combat",
         "labelWrap":1,
         "labelSize":36,
         "autoLabelSize":true,
         "labelOrientation":0,
         "loop":false,
         "touchBehavior":0,
         "fadeIn":0.0,
         "fadeOut":0.0,
         "volume":1.0
      },

      {
         "x":9,
         "y":0,
         "w":4,
         "h":4,
         "color":"FFB721",
         "labelColor":"000000",
         "sound":"[persistent]/starter_pack/tavern_CC.mp3",
         "label":"Tavern Ambience",
         "labelWrap":1,
         "labelSize":36,
         "autoLabelSize":true,
         "labelOrientation":0,
         "loop":true,
         "touchBehavior":0,
         "fadeIn":0.0,
         "fadeOut":0.0,
         "volume":1.0
      },

      {
         "x":0,
         "y":9,
         "w":4,
         "h":1,
         "color":"FFF6D0",
         "labelColor":"000000",
         "sound":"[persistent]/starter_pack/punch_CC.mp3",
         "label":"Punch",
         "labelWrap":1,
         "labelSize":36,
         "autoLabelSize":true,
         "labelOrientation":0,
         "loop":false,
         "touchBehavior":0,
         "fadeIn":0.0,
         "fadeOut":0.0,
         "volume":1.0
      },

      {
         "x":6,
         "y":9,
         "w":4,
         "h":1,
         "color":"D1D1D1",
         "labelColor":"000000",
         "sound":"[persistent]/starter_pack/sword_CC.mp3",
         "label":"Sword",
         "labelWrap":1,
         "labelSize":36,
         "autoLabelSize":true,
         "labelOrientation":0,
         "loop":false,
         "touchBehavior":0,
         "fadeIn":0.0,
         "fadeOut":0.0,
         "volume":1.0
      }

   ]

}
```
#### Path Aliasing

If you're one of the folks who likes to edit JSON, but hates having to remember / type long paths, AudioTiles provides a path alias **[persistent]** for the app's data folder on Android. For example, instead of **/path/to/Android/data/com.BearCrow.audiotiles/files/**/sounds/mysound.mp3, simply write [persistent]/sounds/mysound.mp3. Made my life a lot easier, hope it does for some other people out there as well!

---


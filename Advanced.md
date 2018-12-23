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

7.**Background Color**: Allows the user to specify a color for the background of a tile. 

<img src="https://i.imgur.com/gX5QtKH.png" width="50%">

#### Playback Options

---

### Tile Management

#### Copy, Paste, Delete

#### Loading All Sounds from a Folder

---

### Advanced Layout Management

#### Duplicating a Layout

#### Layout Format (JSON)

#### Path Aliasing

---


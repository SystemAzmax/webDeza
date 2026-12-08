# webDeza User Guide

English | [日本語](UserGuide_ja.md)

webDeza is a Windows app for editing images for the web.
Apply filters such as blur and mosaic to a whole image or to a selected area, crop it,
and export it while checking the file size and how the exported image will look.

The app's screens are in English and Japanese (see [Display Language](#display-language)).

- [1. Getting Started](#1-getting-started)
- [2. Screens and Features](#2-screens-and-features)
- [3. Troubleshooting](#3-troubleshooting)
- [4. Uninstalling](#4-uninstalling)
- [Contact](#contact)

## 1. Getting Started

### Requirements

- Windows 10 or Windows 11 (64-bit)
- .NET 10 Desktop Runtime (if it is not installed, Windows tells you where to get it when you start the app. Install the Windows x64 version of ".NET Desktop Runtime" from the [.NET download page](https://dotnet.microsoft.com/download/dotnet/10.0))

### Start the App

webDeza runs without installation.

1. Put the folder that contains `webDeza.exe` anywhere you like.
2. Double-click `webDeza.exe`.

When the app starts, the middle of the window shows "Drag and drop images or folders here, or click Open".

### Edit and Export an Image

1. Open an image in one of these ways.
   - Click **Open** in the middle of the window or on the toolbar, and choose files (you can choose more than one)
   - Drag and drop images or folders from File Explorer onto the window
2. Edit the image.
   - To select an area, drag on the image (when the **Select** tool on the left is selected). If you don't select an area, the whole image is used.
   - Choose a filter in **Filter** in the edit panel on the right, and change its values. The result appears on the image. Click **Apply** to apply it.
   - To crop, select an area and then click **Crop** in **Selection** in the edit panel.
3. Click **Export** on the toolbar (`Ctrl+E`). The export dialog opens.
4. Click **Change…** under **Output folder**, and choose the folder to export to (only the first time).
5. Choose the **Format** and the quality. **File size** shows the size of the file when it is exported.
6. Click **Export**.

webDeza never changes or overwrites the original image files. Exporting creates a new file in the output folder.

## 2. Screens and Features

### Main Window

| Area | Description |
| --- | --- |
| Menu bar | **File**, **Edit**, **Selection**, **Image**, **Filter**, **Batch**, **View**, **Window**, **Help**. Gray items are features that are not available yet |
| Toolbar (top) | Open / Export / Undo / Redo. Point to a button to see its name and shortcut key |
| Tools (left) | **Select** (`M`), **Ellipse Select** (`E`), **Lasso** (`L`), **Magic Wand** (`W`), **Text** (`T`), and **Hand** (`H`) |
| Workspace (middle) | Shows each open image in its own window |
| Edit panel (right) | **Selection** and **Filter** (with **Text** above them when the Text tool is selected). Click a heading to expand or collapse it |
| Status bar (bottom) | On the left, the image size, selection, and messages. On the right, the zoom controls (Fit to Window / 100% / Zoom Out / slider / Zoom In / zoom box) |

### Opening Images

| Item | Description |
| --- | --- |
| How to open | **File** > **Open…** (`Ctrl+O`), **Open** on the toolbar, or drag and drop. Opening a folder opens the images directly in it (not in its subfolders) |
| Formats | JPEG, PNG, BMP, TIFF, GIF, JPEG XR, ICO, WebP, and AVIF. HEIF (.heic) opens only if the Windows extensions are installed (see [Troubleshooting](#some-images-dont-open-this-file-format-is-not-supported-appears)) |
| Number of images | Up to 50 at a time |
| Switching images | Click an image window, press `Ctrl+Tab` / `Ctrl+Shift+Tab`, or use the list in the **Window** menu |
| Arranging | **Window** > **Cascade** or **Tile**. Double-click the title of an image window to maximize or restore it |
| Closing | **File** > **Close** (`Ctrl+W`), **Close All**, or the "×" (Close) button of an image window |
| New image | **File** > **New Image…** (`Ctrl+N`) creates a blank image. In **Template**, choose 1920 × 1080 (Full HD), 1280 × 720 (HD), 1200 × 630 (OGP), 1080 × 1080 (Square), 1080 × 1350 (Portrait 4:5), 1080 × 1920 (Portrait 9:16), 1024 × 768, or 800 × 600, or enter the width and height (1 to 30000 pixels). A size that matches no template is shown as **Custom**. **Swap Width and Height** swaps the two values. In **Background**, choose **White**, **Transparent**, or **Color** (pick a swatch or the palette, or enter `#RRGGBB`). Click **OK** to open the image in a new window named "Untitled 1", "Untitled 2", and so on. Until you save it, its title shows "*", and webDeza asks before closing it. The values from the last **OK** are used the next time. A transparent background is filled with the export background color when you save in a format that cannot keep transparency, such as JPEG |

### View

| Action | Description |
| --- | --- |
| Zoom in and out | Mouse wheel (centered on the pointer), `Ctrl++` / `Ctrl+-`, Zoom In / Zoom Out on the status bar, or the slider on the status bar (move it right to zoom in) |
| Fit and 100% | `Ctrl+0` / `Ctrl+1`, or Fit to Window / 100% on the status bar (**View** > **Fit to Window** / **Actual Size (100%)**). At 100%, one pixel of the image is shown as one pixel on the screen |
| Set the zoom level | Type a zoom level in the box at the right end of the status bar and press `Enter` (for example, `150` or `150%`). **View** > **Zoom Level…** moves you to the box. The maximum is 3200%, and values out of range are brought into range. If the value is not a number, or if you press `Esc`, the zoom level goes back to what it was |
| Move the view | Drag with the **Hand** tool, drag with the middle mouse button, or drag while holding `Space` |

### Selection

The selection is the area that filters apply to and that cropping keeps. Copy and Cut also use it. Besides rectangles, you can select ellipses and any other shape with **Lasso** and **Magic Wand**. The status bar and **X**, **Y**, **Width**, and **Height** in the edit panel show the rectangle around the shape.

| Item | Description |
| --- | --- |
| Create | Drag on the image with the **Select** tool (**Selection** > **Rectangle Select**, `M`) |
| Ellipse | Drag with the **Ellipse Select** tool (**Selection** > **Ellipse Select**, `E`) to select the ellipse that fits in the rectangle you drag. With the ratio set to 1:1, you get a circle |
| Lasso | With the **Lasso** tool (**Selection** > **Lasso**, `L`), drag around the area you want. When you release the mouse button, the end is joined to the start |
| Magic Wand | Click the image with the **Magic Wand** tool (**Selection** > **Magic Wand**, `W`) to select the pixels whose color is close to the one you clicked (for example, to select just a white background). A larger **Tolerance** (0–255; 32 at first) in the edit panel selects colors that are further off. Turn off **Contiguous pixels only** to also select similar colors in other places. Both settings are kept for the next start |
| Add / Subtract | With any of these tools, hold `Shift` while you create a selection to add it to the current one, or hold `Alt` to subtract it |
| Invert | **Selection** > **Invert Selection** (`Ctrl+Shift+I`) selects what is not selected |
| Feather | **Selection** > **Feather…**. Enter a **Radius** (1–250 pixels) to soften the edge of the selection. Filters applied to it blend smoothly into the rest of the image |
| Move and resize | Drag inside the selection to move it, or drag the small squares (handles) on its corners and edges to resize it. Arrow keys move it by 1 pixel, and `Shift`+arrow keys by 10 pixels. Shapes made with Lasso, Magic Wand, Add / Subtract, Invert, or Feather can be moved, but not resized with handles or numbers |
| Enter numbers | Enter **X**, **Y**, **Width**, and **Height** in **Selection** in the edit panel |
| Ratio | In **Ratio**, choose **Free**, **Original**, 1:1, 4:3, 3:2, 16:9, or **Custom** (enter **W:H**). The "⇄" button swaps width and height |
| Select all / Deselect | **Select All** (`Ctrl+A`) / **Deselect** (`Ctrl+D`). You can also click outside the selection to deselect |

### Editing

| Item | Description |
| --- | --- |
| Crop | **Crop** in the edit panel, or **Image** > **Crop to Selection** (`Ctrl+Shift+X`). Makes the image the size of the selection. For a selection that is not a rectangle, the image becomes the size of the rectangle around the shape, and the area outside the shape becomes transparent |
| Rotate and flip | **Image** > **Rotate 90° Right** (`Ctrl+R`), **Rotate 90° Left** (`Ctrl+Shift+R`), **Flip Horizontal**, **Flip Vertical** |
| Rotate by any angle | **Image** > **Rotate…**. Enter **Angle** from -180 to 180 degrees (in steps of 0.1°; positive values rotate clockwise), or drag the slider (-45 to 45°; double-click it to return to 0°). While the dialog is open, the canvas shows a preview: the parts that will be cut off are darkened, and grid lines help you line up a tilted horizon or building (turn them off with **Show grid**). Under **Size**, choose **Expand to fit the whole image** (the corners become transparent), **Keep the original size**, or **Crop to remove empty corners** (the largest area with the original aspect ratio and no transparent corners). **New size** shows the result. Click **OK** to rotate. Transparent corners become the background color when you save in a format without transparency, such as JPEG |
| Image size | **Image** > **Image Size…**. Enter **Width** and **Height** in pixels. When **Keep aspect ratio** is on, entering one sets the other. **New size** shows the result |
| Canvas size | **Image** > **Canvas Size…**. Changes the size of the canvas without scaling the image. Enter **Width** and **Height** in pixels (with **Relative** on, enter how much to add or remove; use a minus sign to shrink). Under **Anchor**, choose which of the 9 positions the image stays at. Added space is filled as set in **Fill**: **Transparent**, or **Color** (choose a color from the swatches or the palette, or enter `#RRGGBB`). Parts outside the new size are cut off, and the dialog tells you so. When an odd number of pixels is added or removed, the extra pixel goes to the right and bottom. Transparent fill becomes the background color when you save in a format without transparency, such as JPEG |
| Filters with values | **Blur**, **Mosaic**, **Brightness/Contrast**, **Gamma/Levels**, **Hue/Saturation**, **Sharpen**, **Reduce Noise**, **Color Blend**, **Raster Effect**, **Bricks**. Choose one in the **Filter** menu or in **Filter** in the edit panel, change the values, and click **Apply**. **Reset** returns the values to their defaults. Double-click a slider to return just that value to its default |
| Filters applied at once | **Sepia**, **Grayscale**, **Invert Colors** (`Ctrl+I`), **Emboss**, **Find Edges**, **Line Art**. Choosing one in the **Filter** menu applies it at once |
| Filter presets | Under **Preset** in **Filter** in the edit panel, save values you use often with a name, and recall them by choosing the name (see [Presets](#presets)) |
| Filter target | The selection if there is one, otherwise the whole image. The edit panel shows "Target: Selection" or "Target: Entire image" |
| Duplicate image | **Edit** > **Duplicate Image** copies the current image into a new window named "original name - Copy". If an image with that name is already open, " (2)", " (3)", and so on are added. You can edit and save the copy separately from the original. The undo history and the selection are not copied. While a filter preview is shown, the image without the preview is copied. Until you save the copy, its title shows "*", and webDeza asks before closing it |
| Copy / Cut | **Edit** > **Copy** (`Ctrl+C`) / **Cut** (`Ctrl+X`) puts the selection (for a selection that is not a rectangle, the area outside the shape is transparent), or the whole image if there is no selection, on the clipboard. Transparency is kept; in apps that can't read transparency (such as Paint), transparent areas become white. Cut makes the area transparent (the image size doesn't change; when you save in a format that can't keep transparency, such as JPEG, the area is filled with the background color) |
| Paste | **Edit** > **Paste** (`Ctrl+V`) places the image on the clipboard as a floating image over the current image (at the top-left of the selection, or in the middle of the visible area if there is no selection). Drag it or press the arrow keys (`Shift`+arrow keys move 10 pixels) to move it. It can go outside the image. Press `Enter` to put it into the image (parts outside the image are cut off); the pasted area becomes the selection. Press `Esc` or `Ctrl+Z` to cancel. Choosing another tool, making another edit, exporting, switching to another image, or closing also puts it into the image. While an image is floating, the edit panel can't be used |
| Paste as new image | **Edit** > **Paste as New Image** (`Ctrl+Shift+V`) opens the image on the clipboard in a new window named "Untitled 1", "Untitled 2", and so on. You can paste images copied in a browser, Paint, or the Snipping Tool, and one image file copied in File Explorer. When no image is open, **Paste** also opens a new image |
| Paste with transparency | **Edit** > **Paste with Transparency…** makes the colors close to a chosen color transparent before pasting (useful for a logo on a white background). **Color to make transparent** starts as the color at the top-left of the image. Choose it with the swatches, the palette, or `#RRGGBB`, or click the preview to pick the color at that point. A larger **Tolerance** (0–255) also makes nearby colors transparent. Check the result in the preview and click **OK**; the image floats like **Paste** |
| Text | With the **Text** tool (**Image** > **Add Text**, `T`), click the image to place text with its top-left corner at that point. The text box in **Text** on the edit panel gets the focus; type the text (`Enter` starts a new line). Changes to **Font**, **Size** (1–1000 pixels), **Color**, **Bold**, **Italic**, **Alignment**, **Line spacing** (50–300%), and **Opacity** show right away. Expand **Decoration** to add an **Outline** (color and width), a **Shadow** (color, opacity, direction, distance, and blur), **Rotation** (−180° to 180°; double-click the slider for 0°), and **Vertical** text (in vertical text, the alignment is **Top**, **Middle**, or **Bottom**). Drag the frame of the placed text, or press the arrow keys outside the text box (`Shift`+arrow keys move 10 pixels), to move it; it can extend beyond the image. Clicking outside the frame draws the current text into the image and places new text. **Commit** or `Ctrl+Enter` draws the text into the image (so do choosing another tool, another edit, exporting, switching to another image, and closing). Text drawn into the image cannot be changed later; to change it, undo and place it again. **Cancel** or `Esc` removes the text without drawing it. The formatting is kept for the next start (the typed text is not) |
| Undo / Redo | `Ctrl+Z` / `Ctrl+Y`, **Edit** > **Undo** / **Redo** (the menu shows the name of the edit, such as "Undo: Crop"), or Undo / Redo on the toolbar. You can undo up to 50 steps for each image |

### Export Dialog

Open it with Export on the toolbar or **File** > **Export…** (`Ctrl+E`). It exports the image that is selected now.

| Item | Description |
| --- | --- |
| **Preset** | Choose settings you saved with a name (format, options, quality or size limit, and background). See [Presets](#presets) |
| **Side by Side** / **Result Only** | Shows **Before** on the left and **After** (how the exported file looks) on the right, or only the result. Zooming and moving the view are linked on both sides. Above **After**, the format, the quality used, and the size are shown |
| **Format** | JPEG, PNG, BMP, TIFF, WebP, or AVIF. The default is JPEG. The options of the format appear below it: **Quality** for JPEG, **Interlace** for PNG, **Compression** (None / LZW / ZIP) for TIFF, **Quality** and **Lossless** for WebP, and **Quality** and **Speed** (Fast / Standard / High compression) for AVIF. BMP has no options |
| **Set quality** / **Set size limit** | For JPEG, WebP, and AVIF, choose whether to set the quality or a maximum file size in KB. With a size limit, webDeza finds and uses the highest quality that fits |
| **Size** | The image is exported at its current size. To change it, use **Image** > **Image Size…** |
| **Background** | The color used to fill transparent areas in formats that can't keep transparency (JPEG and BMP). The default is white |
| **File size** | The size of the file when it is exported, and its ratio to the original file. It matches the size of the exported file exactly |
| **Output folder** | The folder to export to. Choose it with **Change…**, and open it in File Explorer with **Open** |
| **File name** | "original file name_date_time.extension". For an image made with **Duplicate Image** or **New Image…**, or pasted as a new image, the name in its window title (such as "photo - Copy" or "Untitled 1") is used instead of the original file name. If a file with the same name exists, `_2`, `_3`, and so on are added |

- Information such as the date taken and location (metadata) is not written to exported files.
- With **Lossless** on, WebP keeps the image quality exactly (the file gets larger). The quality is not used then, and a size limit doesn't change the file size.
- AVIF takes longer than other formats to calculate the file size and to export. With **Speed** set to **High compression**, the file gets even smaller, but a 12-megapixel photo takes about 30 seconds (a few minutes with a size limit).
- The export settings are used again the next time you open the export dialog.

### Export All

**File** > **Export All…** (`Ctrl+Shift+E`) exports all open images one by one with the same settings.
Click **Export {n} Images** in the export dialog to start, and click **Stop** or press `Esc` to stop.

### Batch Processing

Resize, rotate, flip, or convert the images in the files and folders you choose, all at once, without opening them on the screen.
Choose **Batch** > **Batch Convert Format…**, **Batch Resize…**, or **Batch Rotate…** to open the **Batch Processing** dialog. All three open the same dialog. **Batch Resize…** turns on **Resize**, and **Batch Rotate…** turns on **Rotate and flip**.

| Item | Description |
| --- | --- |
| **Files** | The list of files to process. Add files with **Add Files…** or **Add Folder…**, or drop files and folders from File Explorer. The same file is listed only once, and unsupported files are skipped. **Remove** removes the selected files from the list, and **Remove All** clears the list (the files are not deleted) |
| **Include subfolders** | When this is on, adding a folder also adds the images in its subfolders. Images in subfolders are saved in folders with the same structure in the output folder |
| **Resize** | Choose a method and enter a value. Every method keeps the aspect ratio |
| **Method** | **Fit within width × height** / **Long edge** (the length of the longer side) / **Percentage** / **Width** / **Height**. Values are 1 to 30000 px, and percentages are 1 to 1000% |
| **Do not enlarge** | When this is on, images that would become larger keep their original size (on at first) |
| **Rotate and flip** | One of **No rotation** / **90° right** / **90° left** / **180°**, plus **Flip horizontal** / **Flip vertical**. Images are rotated first, then flipped |
| **Export settings** | Preset, format, options, background, and output folder. These are the same settings as in the export dialog, and changes here are also used in the export dialog |

- When both **Resize** and **Rotate and flip** are off, only the format is changed.
- Click **Process {n} files** to process the files one by one. The progress is shown while processing, and you can click **Stop** or press `Esc` to stop (the file being processed is finished first).
- When processing ends, the dialog closes and shows the number of files that succeeded and failed, and the total size of the saved files. If some files failed, their names and the reasons are also shown.
- The file names are the same as in the export dialog: "original file name_date_time.extension". The original image files are not changed.
- Files inside the output folder are not processed (so that earlier results are not processed again).
- Even if a file is open in webDeza, it is read again from the file, so edits on the screen are not included.
- The method, values, and other choices are used again the next time you open the dialog.
- In the Japanese screens, the menu is shown as **一括処理** > **一括フォーマット変換…**, **一括拡大縮小…**, and **一括回転…**.

### Presets

Save settings you use often with a name, and recall them by choosing the name. There are two kinds: export settings and filter values.

| Item | Description |
| --- | --- |
| Export presets | **Preset** at the top right of the export dialog. Saves the format, options, quality or size limit, and background (not the output folder or the file name) |
| Filter presets | **Preset** in **Filter** in the edit panel. Saves the values of the current filter. The list shows only the presets of the filter that is selected now. Choosing one changes the values and shows the result on the image. Click **Apply** to apply it |
| Save | Click **Save…**, enter a name (1 to 50 characters), and click **OK**. If the name already exists, webDeza asks whether to overwrite it (uppercase and lowercase letters are treated as the same) |
| Recall | Choose a name in the **Preset** list. When you change a value, the list becomes empty |
| Delete | Choose a preset in the list, and click **Delete** |
| Number | Up to 100 export presets and up to 100 filter presets |

Presets are written to the settings file as soon as you save or delete them (even if you close the export dialog with **Cancel**).

### Managing Settings

With **File** > **Settings**, you can reset settings to their defaults, or export them to a file and import it on another PC.

| Item | Description |
| --- | --- |
| **Reset to Defaults…** | Select the settings to reset (**Window position and size**, **Output folder and Open folder**, **Export settings**, **Selection aspect ratio and Magic Wand**, **Export presets**, **Filter presets**, **Batch processing settings**, **New image settings**, **Text settings**) and click **Reset**. Only the selected settings return to the state of the first start. Resetting presets deletes all of them. Resetting the batch processing settings turns off resizing and rotating. Resetting the new image settings sets 1920 × 1080 and a white background. Resetting the text settings sets Yu Gothic, 64 pixels, black, and no decoration |
| **Export Settings…** | Writes the output folder and the Open folder, the export settings, the selection aspect ratio and the Magic Wand settings, both kinds of presets, the batch processing settings, the new image settings, and the text settings to a file (.json). The window position and size, the display language, and the theme are not written |
| **Import Settings…** | Choose an exported file, select the settings to import, and click **Import**. Settings you do not select stay as they are. Presets are added to the current ones, and presets with the same name are overwritten |

The display language and the theme do not change when you reset or import settings.

### Theme

webDeza first shows its screens in dark colors (**Dark**), so that the colors of your images are easy to see.

- To change the theme, choose **View** > **Theme** > **Dark**, **Light**, or **Use Windows Setting**. The theme changes right away.
- **Use Windows Setting** follows the Windows setting (**Personalization** > **Colors** > **Choose your app mode**).
- The gray area where images are placed (the workspace) stays the same gray in any theme. Message boxes are always shown in light colors.
- In the Japanese screens, the menu is shown as **表示** > **テーマ**.

### Display Language

webDeza shows its screens in English or Japanese.

- The first time, webDeza starts in Japanese if the Windows display language is Japanese, and in English otherwise.
- To change the language, choose **View** > **Language** > **English** or **日本語**. The language changes the next time you start webDeza.
- In the Japanese screens, the menu is shown as **表示** > **言語 (Language)**.

### App Information

Open these from the **Help** menu.

| Item | Description |
| --- | --- |
| **About this app** | Shows the app version and other information |
| **License information** | Shows the licenses of the software this app uses |
| **User guide** | Opens this page (the user guide) in your web browser |

## 3. Troubleshooting

### The App Doesn't Start (It Says .NET Is Required)

The .NET 10 Desktop Runtime is not installed.
Install the Windows x64 version of ".NET Desktop Runtime" from the [.NET download page](https://dotnet.microsoft.com/download/dotnet/10.0), and start the app again.

### Some Images Don't Open ("This file format is not supported." Appears)

To open HEIF (such as .heic and .heif photos from an iPhone), you need "HEIF Image Extensions" from the Microsoft Store (and "HEVC Video Extensions" for photos compressed with HEVC).
The message is followed by the name of the extension you need. WebP and AVIF open without any extensions.

After installing the extension, restart webDeza.

### Exporting Shows "The output folder is not set."

The output folder has not been chosen yet.
Click **OK** to open a window for choosing a folder, and choose the folder to export to.
To change it later, click **Change…** under **Output folder** in the export dialog. The same applies to the **Batch Processing** dialog.

### Batch Processing Shows "There are no files to process."

All the files to process are inside the output folder. Batch processing does not process files in the output folder, so that earlier results are not processed again.
Click **Change…** under **Output folder** in the **Batch Processing** dialog, and choose a folder that does not contain the files to process.

### I Can't Find the Exported File

It is in the **Output folder** of the export dialog. Click **Open** to open the folder in File Explorer.
The file name is "original file name_date_time.extension" (for an image made with **Duplicate Image** or **New Image…**, or pasted as a new image, "name in the window title_date_time.extension").

### `Ctrl+Z` Doesn't Undo My Edit

When the cursor is in a number box, `Ctrl+Z` undoes the text in the box.
Click the image and then press `Ctrl+Z`, or click Undo on the toolbar.

### `Ctrl+V` Doesn't Paste an Image

When the cursor is in a box such as a number box, `Ctrl+C`, `Ctrl+X`, and `Ctrl+V` copy and paste the text in the box. Click the image first and then press the keys, or use the **Edit** menu.
When there is no image on the clipboard, **Paste** and the other paste items in the **Edit** menu can't be chosen.
If "Could not use the clipboard." appears, another app is using the clipboard. Wait a moment and try again.

### The File Is Larger Than the Size Limit

If the file doesn't fit even at the lowest quality, webDeza exports it at the lowest quality and shows "The file exceeds the limit … even at the lowest quality …".
Make the image smaller (**Image** > **Image Size…**) or crop it before exporting.

### "Could not read the settings file, so webDeza started with the default settings." Appears

The settings file was damaged. Set the output folder, the display language, and other settings again.

### "Could not import the settings." Appears

The file you chose with **File** > **Settings** > **Import Settings…** was not written by **Export Settings…** in webDeza, or it is damaged. Your settings have not changed.
Choose an exported file again. The settings file `settings.json` itself can't be imported.

### I Want to Return the Settings to Their Defaults

Choose **File** > **Settings** > **Reset to Defaults…**, and select the settings to reset (see [Managing Settings](#managing-settings)).

### The Screens Are in a Language I Can't Read

Choose **View** > **Language** (in Japanese, **表示** > **言語 (Language)**) > **English** or **日本語**, and start webDeza again.

### I Want to See the Details of an Error

Errors are written to the log file `%APPDATA%\webDeza\logs\app.log`.
Type `%APPDATA%\webDeza\logs` in the address bar of File Explorer to open the folder.
When you report a problem, please include the contents of this file.

## 4. Uninstalling

webDeza is not installed, so delete the following.

- The folder that contains `webDeza.exe`
- The settings and log folder `%APPDATA%\webDeza` (type it in the address bar of File Explorer to open it)

Images you exported stay in the output folder. Files you exported settings to stay where you saved them. webDeza doesn't save information anywhere else.

## Contact

To report a bug or make a request, please use [GitHub Issues](https://github.com/SystemAzmax/webDeza/issues).

# webDeza User Guide

English | [日本語](UserGuide_ja.md)

webDeza is a Windows app for editing images for the web.
Apply filters such as blur and mosaic to a whole image or to a selected area, crop it,
and save it while checking the file size and how the saved image will look.

The app's screens are in Japanese only. This guide shows the Japanese text on the screen as it is, with an English translation in parentheses.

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

When the app starts, the middle of the window shows "ここに画像やフォルダをドラッグ＆ドロップ、または［開く］" (Drag and drop images or folders here, or select Open).

### Edit and Save an Image

1. Open an image in one of these ways.
   - Select "開く" (Open) in the middle of the window or on the toolbar, and choose files (you can choose more than one)
   - Drag and drop images or folders from File Explorer onto the window
2. Edit the image.
   - To select an area, drag on the image (when the "選択" (Select) tool on the left is selected). If you don't select an area, the whole image is used.
   - Choose a filter in "フィルター" (Filter) in the edit panel on the right, and change its values. The result appears on the image. Select "適用" (Apply) to apply it.
   - To crop, select an area and then select "切り抜き" (Crop) in "選択範囲" (Selection) in the edit panel.
3. Select "保存" (Save) on the toolbar (`Ctrl+E`). The save dialog opens.
4. Select "変更…" (Change) next to "出力先" (Output folder), and choose the folder to save to (only the first time).
5. Choose "形式" (Format) and the quality. "保存サイズ" (Saved size) shows the size of the file when it is saved.
6. Select "保存" (Save).

webDeza never changes or overwrites the original image files. Saving creates a new file in the output folder.

## 2. Screens and Features

### Main Window

| Area | Description |
| --- | --- |
| Menu bar | "ファイル" (File), "編集" (Edit), "選択範囲" (Selection), "画像" (Image), "フィルター" (Filter), "一括処理" (Batch), "表示" (View), "ウィンドウ" (Window), "ヘルプ" (Help). Gray items are features that are not available yet |
| Toolbar (top) | Open / Save / Undo / Redo / Fit / 100% / Zoom out / Zoom in. Point to a button to see its name and shortcut key |
| Tools (left) | "選択" (Select, `M`) and "手のひら" (Hand, `H`) |
| Workspace (middle) | Shows each open image in its own window |
| Edit panel (right) | "選択範囲" (Selection) and "フィルター" (Filter). Select a heading to expand or collapse it |
| Status bar (bottom) | Image size, selection, zoom level, and messages |

### Opening Images

| Item | Description |
| --- | --- |
| How to open | "ファイル" (File) > "開く…" (Open, `Ctrl+O`), "開く" (Open) on the toolbar, or drag and drop. Opening a folder opens the images directly in it (not in its subfolders) |
| Formats | JPEG, PNG, BMP, TIFF, GIF, JPEG XR, and ICO. WebP, HEIF (.heic), and AVIF open only if the Windows extensions are installed (see [Troubleshooting](#some-images-dont-open-対応していないファイル形式です-appears)) |
| Number of images | Up to 50 at a time |
| Switching images | Click an image window, press `Ctrl+Tab` / `Ctrl+Shift+Tab`, or use the list in "ウィンドウ" (Window) |
| Arranging | "ウィンドウ" (Window) > "重ねて表示" (Cascade) or "並べて表示" (Tile). Double-click the title of an image window to maximize or restore it |
| Closing | "ファイル" (File) > "閉じる" (Close, `Ctrl+W`), "すべて閉じる" (Close all), or the "×" of an image window |

### View

| Action | Description |
| --- | --- |
| Zoom in and out | Mouse wheel (centered on the pointer), `Ctrl++` / `Ctrl+-`, or Zoom in / Zoom out on the toolbar |
| Fit and 100% | `Ctrl+0` / `Ctrl+1`, or Fit / 100% on the toolbar. At 100%, one pixel of the image is shown as one pixel on the screen |
| Move the view | Drag with the "手のひら" (Hand) tool, drag with the middle mouse button, or drag while holding `Space` |

### Selection

The selection is the area that filters apply to and that cropping keeps. It is always a rectangle.

| Item | Description |
| --- | --- |
| Create | Drag on the image with the "選択" (Select) tool |
| Move and resize | Drag inside the selection to move it, or drag the small squares (handles) on its corners and edges to resize it. Arrow keys move it by 1 pixel, and `Shift`+arrow keys by 10 pixels |
| Enter numbers | Enter X, Y, "幅" (Width), and "高さ" (Height) in "選択範囲" (Selection) in the edit panel |
| Aspect ratio | In "比率" (Aspect ratio), choose "自由" (Free), "元画像と同じ" (Same as image), 1:1, 4:3, 3:2, 16:9, or "カスタム" (Custom). "⇄" swaps width and height |
| Select all / Deselect | "すべて選択" (Select all, `Ctrl+A`) / "解除" (Deselect, `Ctrl+D`). You can also click outside the selection to deselect |

### Editing

| Item | Description |
| --- | --- |
| Crop | "切り抜き" (Crop) in the edit panel, or "画像" (Image) > "選択範囲で切り抜き" (Crop to selection, `Ctrl+Shift+X`). Makes the image the size of the selection |
| Rotate and flip | "画像" (Image) > "右に 90° 回転" (Rotate right 90°, `Ctrl+R`), "左に 90° 回転" (Rotate left 90°, `Ctrl+Shift+R`), "左右反転" (Flip horizontal), "上下反転" (Flip vertical) |
| Image size | "画像" (Image) > "画像サイズ…" (Image size). Enter "幅" (Width) and "高さ" (Height) in pixels. When "縦横比を保つ" (Keep aspect ratio) is on, entering one sets the other |
| Filters with values | "ぼかし" (Blur), "モザイク" (Mosaic), "明度・コントラスト調整" (Brightness and contrast), "ガンマ・レベル補正" (Gamma and levels), "色相・彩度調整" (Hue and saturation), "シャープ" (Sharpen), "ノイズ除去" (Noise reduction), "カラー合成" (Color blend), "ラスタ効果" (Raster effect), "レンガ模様" (Brick pattern). Choose one in "フィルター" (Filter) on the menu or in the edit panel, change the values, and select "適用" (Apply). "リセット" (Reset) returns the values to their defaults. Double-click a slider to return just that value to its default |
| Filters applied at once | "セピア調" (Sepia), "グレイスケール" (Grayscale), "ネガポジ反転" (Invert, `Ctrl+I`), "エンボス" (Emboss), "エッジ抽出" (Edge detection), "CG原画調変換" (Line art). Choosing one in "フィルター" (Filter) on the menu applies it at once |
| Filter target | The selection if there is one, otherwise the whole image. The edit panel shows "対象: 選択範囲" (Target: Selection) or "対象: 画像全体" (Target: Whole image) |
| Undo / Redo | `Ctrl+Z` / `Ctrl+Y`, or Undo / Redo on the toolbar. You can undo up to 50 steps for each image |

### Save Dialog

Open it with Save on the toolbar or "ファイル" (File) > "保存…" (Save, `Ctrl+E`). It saves the image that is selected now.

| Item | Description |
| --- | --- |
| "並べて比較" (Side by side) / "結果のみ" (Result only) | Shows "圧縮前" (Before compression) on the left and "圧縮後" (After compression, how the saved file looks) on the right, or only the result. Zooming and moving the view are linked on both sides |
| "形式" (Format) | JPEG, PNG, BMP, or TIFF. The default is JPEG |
| "品質を指定" (Set quality) / "上限を指定" (Set size limit) | For JPEG, choose whether to set the quality or a maximum file size in KB. With a size limit, webDeza finds and uses the highest quality that fits |
| "背景色" (Background color) | The color used to fill transparent areas in formats that can't keep transparency (JPEG and BMP). The default is white |
| "保存サイズ" (Saved size) | The size of the file when it is saved. It matches the size of the saved file exactly |
| "出力先" (Output folder) | The folder to save to. Choose it with "変更…" (Change), and open it in File Explorer with "開く" (Open) |
| "ファイル名" (File name) | "original file name_date_time.extension". If a file with the same name exists, `_2`, `_3`, and so on are added |

- Information such as the date taken and location (metadata) is not written to saved files.
- The save settings are used again the next time you open the save dialog.

### Save All

"ファイル" (File) > "すべて保存…" (Save all, `Ctrl+Shift+E`) saves all open images one by one with the same settings.
Select "{n} 件を保存" (Save n images) in the save dialog to start, and select "中止" (Stop) or press `Esc` to stop.

### App Information

Open these from the "ヘルプ" (Help) menu.

| Item | Description |
| --- | --- |
| "このアプリについて" (About this app) | Shows the app version and other information |
| "ライセンス情報" (License information) | Shows the licenses of the software this app uses |
| "使い方" (User guide) | Opens this page (the user guide) in your web browser |

## 3. Troubleshooting

### The App Doesn't Start (It Says .NET Is Required)

The .NET 10 Desktop Runtime is not installed.
Install the Windows x64 version of ".NET Desktop Runtime" from the [.NET download page](https://dotnet.microsoft.com/download/dotnet/10.0), and start the app again.

### Some Images Don't Open ("対応していないファイル形式です。" Appears)

"対応していないファイル形式です。" means "This file format is not supported."
To open WebP, HEIF (such as .heic photos from an iPhone), and AVIF, you need extensions from the Microsoft Store.
The message is followed by the name of the extension you need.

| Format | Extension you need (Microsoft Store) |
| --- | --- |
| WebP | WebP Image Extensions |
| HEIF (.heic, .heif) | HEIF Image Extensions (and HEVC Video Extensions for photos compressed with HEVC) |
| AVIF | AV1 Video Extension |

After installing the extension, restart webDeza.

### Saving Shows "出力先フォルダが未設定です。"

The message means "The output folder is not set. Choose a folder."
Select "OK" to open a window for choosing a folder, and choose the folder to save to.
To change it later, select "変更…" (Change) next to "出力先" (Output folder) in the save dialog.

### I Can't Find the Saved File

It is in the "出力先" (Output folder) folder of the save dialog. Select "開く" (Open) to open the folder in File Explorer.
The file name is "original file name_date_time.extension".

### `Ctrl+Z` Doesn't Undo My Edit

When the cursor is in a number box, `Ctrl+Z` undoes the text in the box.
Click the image and then press `Ctrl+Z`, or select Undo on the toolbar.

### The File Is Larger Than the Size Limit

If the file doesn't fit even at the lowest quality, webDeza saves it at the lowest quality and tells you so.
Make the image smaller ("画像" (Image) > "画像サイズ…" (Image size)) or crop it before saving.

### "設定ファイルを読み込めなかったため、既定値で起動しました。" Appears

The message means "The settings file could not be read, so the app started with the default settings."
The settings file was damaged. Set the output folder and other settings again.

### I Want to See the Details of an Error

Errors are written to the log file `%APPDATA%\webDeza\logs\app.log`.
Type `%APPDATA%\webDeza\logs` in the address bar of File Explorer to open the folder.
When you report a problem, please include the contents of this file.

## 4. Uninstalling

webDeza is not installed, so delete the following.

- The folder that contains `webDeza.exe`
- The settings and log folder `%APPDATA%\webDeza` (type it in the address bar of File Explorer to open it)

Images you saved stay in the output folder. webDeza doesn't save information anywhere else.

## Contact

To report a bug or make a request, please use [GitHub Issues](https://github.com/SystemAzmax/webDeza/issues).

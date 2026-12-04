# webDeza（ウェブデザ）

[English](README.md) | 日本語

<img src="docs/images/AppIcon.png" alt="webDeza のアイコン" width="128">

Web に載せる画像を編集する Windows 用のアプリ、webDeza の使い方ガイドとお問い合わせの窓口です。
アプリのソースコードは、このリポジトリにはありません。

## 主な機能

- 画像を開く: 「開く」、ドラッグ＆ドロップ（ファイル・フォルダー）。JPEG・PNG・BMP・TIFF・GIF・JPEG XR・ICO・WebP・HEIF・AVIF（WebP・HEIF・AVIF は、Windows に拡張機能が入っている場合）
- 複数の画像を、画像ごとのウィンドウで並べる（同時に 50 枚まで）
- 画像の全体か、四角形で選んだ範囲に、ぼかし・モザイク・明度・コントラスト調整などのフィルターをかける
- 切り抜き・回転・反転・画像サイズの変更。元に戻す / やり直し
- 保存したときのファイルサイズと、圧縮後の見た目を確かめながら、JPEG・PNG・BMP・TIFF で保存する。JPEG はファイルサイズの上限を指定できる
- 開いているすべての画像を、同じ設定でまとめて保存する

元の画像ファイルは、読み込むだけで変更・上書きしません。外部とも通信しません。

## 動作環境

- Windows 10 / 11（64 ビット）
- .NET 10 デスクトップ ランタイム

## 使い方

画面の説明や困ったときの対処は、[使い方ガイド](docs/UserGuide_ja.md) にまとめています。

## お問い合わせ

不具合の報告や要望は、[Issues](https://github.com/SystemAzmax/webDeza/issues) でお受けします。

# Forestman Digits

FORESTMAN LABのGarminウォッチフェイスから生まれた、時刻表示用の数字フォント。

![黒地に赤で表示した数字0〜9とコロン](preview.png)

- 収録文字は `0123456789:`
- 各文字の画像は73 × 162 px。コロンを含む全11文字の送り幅は81 px
- Connect IQ用のビットマップフォント。文字色はMonkey Cから指定できます

## Connect IQへの組み込み

このリポジトリの `resources/fonts/forestman-digits/` を、プロジェクトのリソースフォルダ内に同じ構成でコピーしてください。`.fnt`、`.png`、`fonts.xml` の3ファイルで1セットです。

Viewの初期化時や `onLayout()` で読み込み、`onUpdate(dc)` で描画します。

```monkeyc
using Toybox.Graphics;
using Toybox.WatchUi;

// onLayout()
_font = WatchUi.loadResource(Rez.Fonts.ForestmanDigits) as Graphics.FontResource;

// onUpdate(dc)
dc.setColor(0xFF0000, Graphics.COLOR_TRANSPARENT);
dc.drawText(dc.getWidth() / 2, (dc.getHeight() - 162) / 2,
    _font, "12:34", Graphics.TEXT_JUSTIFY_CENTER);
```

`_font` はViewのメンバー変数として宣言してください。Connect IQ SDK 9.3.0で、Forerunner 965向けのビルドを確認済みです。

[Garmin Connect IQのフォントリソース仕様](https://developer.garmin.com/connect-iq/articles/core-topics/Resources.html#fonts)

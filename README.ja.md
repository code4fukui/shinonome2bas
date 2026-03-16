# shinonome2bas
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

このプロジェクトは、Shinonome フォントを読み込んで使用するための JavaScript クラスと、その使用例を示す HTML ページを提供します。

## デモ
[サンプルHTMLページ](https://code4fukui.github.io/shinonome2bas/)では、Shinonome フォントをプレビューし、IchigoJam システムのBAS コードを生成できます。

## 機能
- リモートURLからShinonomeフォントをロードします
- `ShinonomeFont`クラスを提供し、フォントの文字ビットマップにアクセスできます
- フォントの使用方法を示すサンプルのHTMLページが含まれています

## 要件
- Fetch APIをサポートする現代的なウェブブラウザ

## 使用方法
自分のプロジェクトで篠ノ目フォントを使用するには、以下の手順に従ってください:

1. `ShinonomeFont.js`ファイルから`ShinonomeFont`クラスをインポートします。
2. `create()`メソッドを呼び出して、特定のサイズとフォントファミリーのフォントを読み込みます。
3. `getBitPattern()`メソッドを使用して、文字のビットマップパターンを取得します。

以下に例を示します:

```javascript
import { ShinonomeFont } from "./ShinonomeFont.js";

const font = await ShinonomeFont.create(16, "kanjic");
const bitPattern = font.getBitPattern("福");
```

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。

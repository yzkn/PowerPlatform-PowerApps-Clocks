# PowerPlatform-PowerApps-Clocks

Power Apps で実装した時計アプリです。アナログ、デジタル、7 セグメントの 3 種類で現在の日時を表示します。

[PowerPlatform-PowerApps-AppFramework](https://github.com/YA-androidapp/PowerPlatform-PowerApps-AppFramework) からアナログ時計を切り出し、デジタル時計を追加したものです。

| アナログ | デジタル | 7 セグメント |
| :--- | :--- | :--- |
| ![アナログ時計](Images/App04.jpg) | ![デジタル時計](Images/App05.jpg) | ![7 セグメント表示](Images/App06.jpg) |

## 導入

1. [Solutions/AnalogClock_1_1_0_0.zip](Solutions/AnalogClock_1_1_0_0.zip) を Power Apps の [ソリューション] でインポートします。
2. アプリ `Clock` を開きます。

データソースとコネクタは使いません。

## 使い方

| 操作 | 結果 |
| :--- | :--- |
| [Analog] または [Digital] を選択する | アナログ時計とデジタル時計を切り替える |
| 右上のアイコンを選択する | 7 セグメント表示に切り替える。もう一度選択すると、元の画面に戻る |
| [一時停止] を選択する | 表示している時刻で止まる。[再開] を選択すると、現在の時刻から動く |

時計の大きさは、画面の幅と高さに合わせて変わります。

## 色と大きさを変更する場合

`App` の `Formulas` にある次の値を変更します。

| 名前 | 内容 |
| :--- | :--- |
| `nfTheme` | ヘッダー、タブ、針、デジタル時計の文字の色 |
| `nfSegBack` | 7 セグメント表示の背景の色 |
| `nfHeaderHeight` | ヘッダーの高さ |
| `nfSegWidth` | 7 セグメント表示の横幅 |

## 仕組み

- 時刻は、`MainScreen` のタイマー `ClockTimer` が変数 `CurrentTime` に保存します。画面を切り替えても、このタイマーが動き続けます。
- 更新の間隔は、アナログ時計が 50 ミリ秒、デジタル時計と 7 セグメント表示が 100 ミリ秒です。
- 7 セグメント表示は、10 列 2 行のギャラリー `GalSegments` に、1 文字ずつ画像を表示します。

## ファイル

| パス | 内容 |
| :--- | :--- |
| `Solutions/AnalogClock_1_1_0_0.zip` | ソリューション |
| `Solutions/src` | ソリューションを展開したソース |
| `Solutions/AnalogClock_1_0_0_0.zip` | 以前のバージョン |
| `CanvasApp/Clock_1_0_0_0.zip` | 以前のバージョンのアプリ単体のパッケージ |
| `Images/App04.jpg` から `Images/App06.jpg` | 1.1.0.0 の画面 |
| `Images/App01.png` から `Images/App03.png` | 1.0.0.0 の画面 |
| `Images/digits` | 7 セグメント表示の画像 |

---

Copyright (c) 2022 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.

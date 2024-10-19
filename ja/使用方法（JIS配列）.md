## UniSlav Manager

UniSlav Manager では UniSlav の起動・終了の切り替えや個人用の設定を行なうことができます。

<img src="../images/UniSlav_Manager.png" alt="UniSlav Manager の画面" width="70%" />

### ショートカットキーの設定

後述する[4つのキーボード](#unislav)の起動方法を変更することができます。初期設定では上の画像の通り

- 現代語キーボード：`Ctrl + 1`
- 教会スラヴ語キーボード：`Ctrl + 2`

となっています。変更する場合は、ボックスを選択して実際に使用する物理キーを押してください。認められるキーの組み合わせは以下の通りです。

- `Ctrl + (任意のキー)`, `Ctrl + Shift + (任意のキー)`
- `Alt + (任意のキー)`, `Shift + Αlt + (任意のキー)`
- `Ctrl + Alt + (任意のキー)`, `Ctrl + Shift + Αlt + (任意のキー)`

### 修飾キーの設定

キーボードにあるキーの数だけではスラヴ語で使用される文字を網羅することができないため、UniSlav
では補助として修飾キーを用いています（初期設定は無変換キー）。

|例|Slavic Cyrillic|Slavic Latin|Early Cyrillic|Glagolitc|
|:--|--|--|--|--|
|`(Shift +) T`|Ее|Tt|Ее|Ⰵⰵ|
|`[修飾キー] + (Shift +) T`|Ёё|Ťť|Ѧѧ|Ⱔⱔ|

修飾キーは `無変換`, `変換`, `Alt`, `AltGr`, `メニューキー` のなかから選ぶことができます。

### PC起動時に自動実行する

ボックスにチェックを入れると、次回以降PC起動時に UniSlav が自動的に起動されます。逐一 UniSlav Manager を開かなくても、上で設定したショートカットキーですぐに UniSlav の各キーボードを起動できるようになります。

### 起動/終了の切り替え

<img src="../images/UniSlav_switch.webp" alt="UniSlav の起動/終了ボタン" width="70%" />

## UniSlav

> [!NOTE]
> 以下のキー配列はJIS配列に基づいています。  
> 赤色は各キー右下の文字を入力するための修飾キー（デフォルトでは無変換キー）、青色はUS配列に存在しないキーを意味しています。
<!--blue: #517aff, red: #ff5d5d-->

### Slavic Cyrillic

- **起動方法**：Ctrl + 1（初期設定）  
- **言語**：ロシア語、ウクライナ語、ルシン語、ベラルーシ語、ブルガリア語、マケドニア語、セルビア語など

![Slavic Cyrillic keyboard layout](../images/cyrl.png)

### Slavic Latin

- **起動方法**：Ctrl + 1（Slavic Cyrillic 起動後に再度押す）
- **言語**：ポーランド語、チェコ語、スロヴァキア語、クロアチア語、スロヴェニア語、スラヴ祖語など

![Slavic Latin keyboard layout](../images/latn.png)

<table>
    <caption>その他のダイアクリティカル・マーク付き文字</caption>
    <tr>
        <th rowspan="2">デッドキー</th>
        <th colspan="6">基底文字</th>
        <th rowspan="2">合成済み文字がない場合</th>
    </tr>
    <tr>
        <td>A&nbsp;a</td>
        <td>E&nbsp;e</td>
        <td>I&nbsp;I</td>
        <td>O&nbsp;o</td>
        <td>U&nbsp;u</td>
        <td><i>misc.</i></td>
    </tr>
    <tr>
        <td>Ctrl + 0</td>
        <td>Ȃ ȃ</td>
        <td>Ȇ ȇ</td>
        <td>Ȋ ȋ</td>
        <td>Ȏ ȏ</td>
        <td>Ȗ ȗ</td>
        <td>Ȓ ȓ</td>
        <td>倒置ブレーヴェ (U+0311)</td>
    </tr>
    <tr>
        <td>Ctrl + -</td>
        <td>Ā ā</td>
        <td>Ē ē</td>
        <td>Ī ī</td>
        <td>Ō ō</td>
        <td>Ū ū</td>
        <td></td>
        <td>マクロン (U+0304)</td>
    </tr>
    <tr>
        <td>Ctrl + Shift + -</td>
        <td>Ă ă</td>
        <td>Ĕ ĕ</td>
        <td>Ĭ ĭ</td>
        <td>Ŏ ŏ</td>
        <td>Ŭ ŭ</td>
        <td></td>
        <td>ブレーヴェ (U+0306)</td>
    </tr>
    <tr>
        <td>Ctrl + ^</td>
        <td>Â â</td>
        <td>Ê ê</td>
        <td>Î î</td>
        <td>Ô ô</td>
        <td>Û û</td>
        <td>Ĉ&nbsp;ĉ, Ĝ&nbsp;ĝ, Ĥ&nbsp;ĥ, Ĵ&nbsp;ĵ, Ŝ&nbsp;ŝ</td>
        <td>サーカムフレックス (U+0302)</td>
    </tr>
    <tr>
        <td>Ctrl&nbsp;+&nbsp;Shift&nbsp;+&nbsp;^</td>
        <td>Ã ã</td>
        <td>Ẽ ẽ</td>
        <td>Ĩ ĩ</td>
        <td>Õ õ</td>
        <td>Ũ ũ</td>
        <td></td>
        <td>チルダ (U+0303)</td>
    </tr>
    <tr>
        <td>Ctrl + @</td>
        <td>À à</td>
        <td>È è</td>
        <td>Ì ì</td>
        <td>Ò ò</td>
        <td>Ù ù</td>
        <td></td>
        <td>グレイヴ・アクセント (U+0300)</td>
    </tr>
    <tr>
        <td>Ctrl + [</td>
        <td>Ȁ ȁ</td>
        <td>Ȅ ȅ</td>
        <td>Ȉ ȉ</td>
        <td>Ȍ ȍ</td>
        <td>Ȕ ȕ</td>
        <td>Ȑ ȑ</td>
        <td>ダブル・グレイヴ (U+030F)</td>
    </tr>
    <tr>
        <td>Ctrl + ]</td>
        <td>Æ æ</td>
        <td>Ə ə</td>
        <td>Į į</td>
        <td>Œ œ</td>
        <td>Ų ų</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Ctrl + :</td>
        <td>Ä ä</td>
        <td>Ë ë</td>
        <td>Ï ï</td>
        <td>Ö ö</td>
        <td>Ü ü</td>
        <td></td>
        <td>トレマ (U+0308)</td>
    </tr>
    <tr>
        <td>Ctrl + .</td>
        <td>Ạ ạ</td>
        <td>Ẹ ẹ</td>
        <td>Ị ị</td>
        <td>Ọ ọ</td>
        <td>Ụ ụ</td>
        <td>Ṛ ṛ</td>
        <td>下付きドット (U+0323)</td>
    </tr>
</table>

### Early Cyrillic

- **起動方法**：Ctrl + 2（初期設定）
- **言語**：教会スラヴ語

![Early Cyrillic keyboard layout](../images/cyrs.png)

### Glagolitic

- **起動方法**：Ctrl + 2（Early Cyrillic 起動後に再度押す）
- **言語**：教会スラヴ語

![Glagolitic keyboard layout](../images/glag.png)

配列は Early Cyrillic のキリル文字を対応するグラゴル文字に置き換えたものになっています。

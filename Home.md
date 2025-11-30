# AVIF

仕様 [https://aomediacodec.github.io/av1-avif/](https://aomediacodec.github.io/av1-avif/)

## ISOBMFF

### 概要

メディアのコンテナ。BOXという形式のデータの連なり。BOXの中にBOXを格納してツリーになっている場合もある。

### BOXの形式

|フィールド|データ長|内容|
|--|--|--|
|size|4byte|BOXのデータ長|
|type|4byte|BOXのタイプ。4文字のASCIIコード|
|payload|size - 8byte|中身のデータ|

### 処理の流れ

```mermaid
flowchart TD

Start@{shape: sm-circ, label: "Start"}
End@{shape: framed-circle, label: "End"}
IsEOF{末尾まで読んだ？}
Size[4byteを32bit整数値として読む。読んだ値をデータ長 _size_ とする]
Type[4byteを4文字のASCII文字として読む。読んだ値をBOXのタイプ _type_ とする]
IsLongSize{_size_ == 1 ?}
LongSize[8byteを64bit整数値として読む。読んだ値をデータ長 _size_ とする]
Payload["_size_ - 8 byte(または _size_ - 16 byte)のデータを読む。内容は _type_ の仕様による"]

Start --> IsEOF
IsEOF -- はい --> End
IsEOF -- いいえ --> Size --> Type --> IsLongSize
IsLongSize -- はい --> LongSize --> Payload
IsLongSize -- いいえ --> Payload
Payload --> IsEOF
```

## AV1 Imageのフォーマット

最小のBOX構造は以下の通りで、サンプル画像を試しに確認したところこの通りだったので、おおむねこの構造だと思って良さそう。 (Ref. 9.1.1)

Specificationの項目はこのタイプのBOXの仕様が定義されている規格になっている。おおむねISOBMFFの仕様を読めばよくて、いわゆるAVIFの仕様というのは`av1C`と`mdat`のペイロードの部分を定義しているということになる。

|Top-Level|Level 1|Level 2|Level 3|Specification|
|--|--|--|--|--|
|ftyp| | | |[ISOBMFF](https://www.iso.org/standard/83102.html)|
|meta| | | |[ISOBMFF](https://www.iso.org/standard/83102.html)|
| |hdlr| | |[ISOBMFF](https://www.iso.org/standard/83102.html)|
| |pitm| | |[ISOBMFF](https://www.iso.org/standard/83102.html)|
| |iloc| | |[ISOBMFF](https://www.iso.org/standard/83102.html)|
| |iinf| | |[ISOBMFF](https://www.iso.org/standard/83102.html)|
| | |infe| |[ISOBMFF](https://www.iso.org/standard/83102.html)|
| |iprp| | |[ISOBMFF](https://www.iso.org/standard/83102.html)|
| | |ipco| |[ISOBMFF](https://www.iso.org/standard/83102.html)|
| | | |av1C|AVIF|
| | | |ipse|[HEIF](https://www.iso.org/standard/89044.html)|
| | | |pixi|[HEIF](https://www.iso.org/standard/89044.html)|
| | |ipma| |[ISOBMFF](https://www.iso.org/standard/83102.html)|
|mdat| | | |[ISOBMFF](https://www.iso.org/standard/83102.html)|
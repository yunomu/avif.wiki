#ISOBMFF


## 概要

メディアのコンテナ。BOXという形式のデータの連なり。BOXの中にBOXを格納してツリーになっている場合もある。

## BOXの形式

|フィールド|データ長|内容|
|--|--|--|
|size|4byte|BOXのデータ長|
|type|4byte|BOXのタイプ。4文字のASCIIコード|
|long size|8byte|(optional)BOXのデータ長。size==1の時にだけ存在する|
|payload|size - 8byte|中身のデータ|

## 処理の流れ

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

## インタフェース設計案

```go
func ParseBox(r io.ByteReader, f func(r io.ByteReader, typ string, hsize, size uint64) error)
```

* _r_: 入力ストリーム
* _f_: ペイロード領域のパーサ関数
  * _r_: 入力ストリーム
  * _typ_: BOXのタイプ
  * _hsize_: BOXのヘッダサイズ。BOXのサイズが4バイトで収まる場合は8、8バイトの場合は16。
  * _size_: BOXのペイロードのサイズ。BOXのサイズから _hsize_ を引いたもの。
# AVIF

## ISOBMFF

### 概要

メディアのコンテナ。BOXという形式のデータの連なり。BOXの中にBOXを格納してツリーになっている場合もある。

### BOXの形式

|フィールド|データ長|内容|
|--|--|--|
|length|4byte|BOXのデータ長|
|type|4byte|BOXのタイプ。4文字のASCIIコード|
|payload|length - 8byte|中身のデータ|

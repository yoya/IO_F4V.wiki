[[Home]] > [[利用方|Usage]]

# 利用方

`IO_F4V` は `IO_ISOBMFF` をそのまま継承したクラスなので、メソッドとプロパティは [IO_ISOBMFF の Wiki](https://github.com/yoya/IO_ISOBMFF/wiki) の [機能](https://github.com/yoya/IO_ISOBMFF/wiki/API) と [設計](https://github.com/yoya/IO_ISOBMFF/wiki/Design) にあるものがすべてです。ここでは F4V でよく使う読み方を挙げます。
下の例はどれも `tests/data/basic.f4v` (テストで使う合成データ。映像と音声のトラックが 1 つずつ、メディアのデータは中身の無いダミー) で動かした結果です。

## box の木を表示する

`-t` で type だけを木の形で出します。

```
% php sample/f4vdump.php -f tests/data/basic.f4v -t
type:ftyp
type:free
type:mdat
type:moov
    type:mvhd version:0 flags:0
    type:trak
        type:tkhd version:0 flags:3
        type:edts
        type:mdia
            type:mdhd
            type:hdlr version:0 flags:0
            type:minf
    type:trak
(略)
    type:udta
```

`-t` を付けなければ各 box の値も出し (mvhd の `timeScale`, `duration` など)、`-h` で 16 進ダンプを加えます。`-r` は仕様と合わない値 (予約ビットの値など) を、標準エラーへの警告ではなくエラーにし、`-f -` で標準入力から読みます。

## 長さとトラックを調べる

`getBoxesByTypes()` は、木の中から指定した type の box をすべて (ファイルの中の順に) 集めます。トラックごとの値は、`trak` の `boxList` (子の box の配列) をたどって引きます。

```php
require_once 'IO/F4V.php';

$f4v = new IO_F4V();
$f4v->parse(file_get_contents('input.f4v'));

$ftyp = $f4v->getBoxesByTypes(array('ftyp'));
echo "major brand: ", $ftyp[0]['major'], "\n";

$mvhd = $f4v->getBoxesByTypes(array('mvhd'));
printf("duration: %.3f sec\n", $mvhd[0]['duration'] / $mvhd[0]['timeScale']);

foreach ($f4v->getBoxesByTypes(array('trak')) as $trak) {
    $tkhd = null;
    $handler = '';
    foreach ($trak['boxList'] as $box) {
        if ($box['type'] === 'tkhd') {
            $tkhd = $box;
        } else if ($box['type'] === 'mdia') {
            foreach ($box['boxList'] as $child) {
                if ($child['type'] === 'hdlr') {
                    $handler = $child['componentSubType'];   // vide, soun など
                }
            }
        }
    }
    printf("track %d: %s %dx%d\n", $tkhd['trackId'], $handler,
           $tkhd['width'] / 65536, $tkhd['height'] / 65536);   // 16.16 固定小数点
}
```

```
major brand: f4v 
duration: 2.649 sec
track 1: vide 320x240
track 2: soun 0x0
```

ftyp の `major` は 4 バイトそのままなので、`"f4v "` のように末尾に空白が付きます。

## moov と mdat の順番

F4V はファイルの先頭から順に再生できるよう、moov を mdat より前に置く (fast start) ことがあります。box の並びは `boxTree` (一番上の box の配列) で分かります。

```php
foreach ($f4v->boxTree as $box) {
    echo $box['type'], " offset:", $box['_offset'], " length:", $box['_length'], "\n";
}
```

```
ftyp offset:0 length:28
free offset:28 length:8
mdat offset:36 length:24
moov offset:60 length:634
```

`build()` は stco (チャンクの位置) を書き直さないので、moov と mdat の順番を入れ替えたり、mdat より前の box の大きさを変えたりすると、再生できないファイルになります。並べ替えには ffmpeg の `-movflags faststart` などを使ってください。理由は [[F4V 形式|Format]] の「よくある落とし穴・互換性」の図にあります。

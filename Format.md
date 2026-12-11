[[Home]] > [[F4V 形式|Format]]

# F4V 形式

F4V (Flash Video の MP4 系の形式) のファイルがどう並んでいるかを、段階を追って説明します。
F4V は ISOBMFF の上に作られた形式で、box の作りと moov の木のあらましは [ISOBMFF 形式](https://github.com/yoya/IO_ISOBMFF/wiki/Format) にあります。
このページは、F4V の決まりと、動画のファイルで要になるサンプルテーブル (フレームの位置の表) を扱います。
IO_F4V の使い方は [README](https://github.com/yoya/IO_F4V) と [IO_ISOBMFF の Wiki](https://github.com/yoya/IO_ISOBMFF/wiki) にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | F4V や MP4 を見たことがある人 | F4V とは何か、FLV との違い、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | ブランド、ビッグエンディアン、実際のバイト列、ダンプ |
| 3. 詳細 | パーサを書く・直す人 | mvhd、hdlr、サンプルテーブル (stsd, stts, stsc, stsz, stco)、F4V 独自の box |
| 4. 実務 | 実際のファイルを扱う人 | フレームの探し方、HTTP ストリーミング、box の順番の落とし穴、安全、道具 |

例に使う `sample.f4v` は、ffmpeg で 32x32・10 fps・1 秒の H.264 の映像と、22050 Hz の AAC の音声を `-f f4v` でまとめた 7748 バイトのファイルです。

```
% ffmpeg -f lavfi -i testsrc=size=32x32:rate=10 -f lavfi -i sine=frequency=440:sample_rate=22050 \
    -t 1 -pix_fmt yuv420p -c:v libx264 -c:a aac -b:a 32k -f f4v sample.f4v
```

# レベル 1: 入門

## F4V とは

F4V は、Adobe が Flash Player 向けに決めた動画のファイル形式です。Flash Player 9 Update 3 (9,0,115,0) から再生できるようになりました。
中身は ISO/IEC 14496-12 (ISOBMFF) にそのまま従っていて、MP4 とほとんど同じです。仕様書は「Adobe Flash Video File Format Specification」として公開されています (Version 10.1 は 2010 年 8 月)。

Flash の動画の形式には、F4V と FLV の 2 つがあります。

| 形式 | 中身 | 主な符号化方式 |
|---|---|---|
| F4V | ISOBMFF (box の木) | H.264 の映像、AAC と MP3 の音声 |
| FLV | Flash 独自のタグの列 | Sorensen Spark、On2 VP6 の映像など |

F4V の仕様が ISOBMFF に足したものは、主に次の 3 つです。

- 使ってよい符号化方式と box の範囲 (知らない box は無視する)
- メタデータの box (XMP の uuid、ilst、作者や題名のタグ)
- HTTP ストリーミングのための box (afra、abst など)

## 全体の形

![sample.f4v の全体の形](https://raw.githubusercontent.com/wiki/yoya/IO_F4V/images/f4v-overview.svg)

- **ftyp**: ブランド `f4v `。
- **mdat**: 映像と音声のデータ。フレーム (サンプル) が、いくつかずつのまとまり (チャンク) にされて、映像と音声が交互に並びます。
- **moov**: 目録。track (映像と音声で 1 つずつ) ごとに、サンプルの時刻・大きさ・位置の表を持ちます。

# レベル 2: 基礎

## ブランドとビッグエンディアン

ftyp の major_brand は `f4v ` (`66 34 76 20`、末尾は空白) です。2 バイト以上の数は、上の桁のバイトが先に来ます (ビッグエンディアン)。
同じ Adobe の SWF はリトルエンディアンなので、混同しないようにします。

## 実際のバイト列

`sample.f4v` の先頭はこうなっています。

```
00000000: 0000 0020 6674 7970 6634 7620 0000 0200  ... ftypf4v ....
00000010: 6634 7620 6973 6f6d 6973 6f32 6176 6331  f4v isomiso2avc1
00000020: 0000 0008 6672 6565 0000 17b3 6d64 6174  ....free....mdat
00000030: 0000 02ae 0605 ffff aadc 45e9 bde6 d948  ..........E....H
```

- 0 バイト目から 32 バイトの ftyp。ブランド `f4v `、minor_version 0x200 (512)、互換ブランド `f4v ` `isom` `iso2` `avc1`。
- 32 バイト目から 8 バイトの free (中身のない空き)。
- 40 バイト目から 0x17b3 (6067) バイトの mdat。48 バイト目から映像の最初のフレームで、`00 00 02 ae` (686) は H.264 の NAL ユニットの長さ、`06` は NAL の種類 6 (SEI) です。
- moov は mdat の後ろ、6107 バイト目からです。

H.264 の NAL ユニットも、HEIF の HEVC と同じく、開始コードではなく長さを前に付けて入れます ([HEIF 形式](https://github.com/yoya/IO_HEIF/wiki/Format) の「HEVC のデータは長さ付きで入れる」)。

## IO_F4V で見る

`sample/f4vdump.php` は、box の木を出します。

```
% php sample/f4vdump.php -f sample.f4v -t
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
        type:tkhd version:0 flags:3
        type:edts
        type:mdia
            type:mdhd
            type:hdlr version:0 flags:0
            type:minf
    type:udta
```

IO_ISOBMFF は minf より下を読まないので、サンプルテーブル (stbl) はここに出ません。`-t` を付けないと、mvhd や tkhd、hdlr の値も出します。

```
% php sample/f4vdump.php -f sample.f4v
|
type:ftyp(offset:0 len:32):File Type and compatibility
  major:f4v  minor:512  alt:f4v , isom, iso2, avc1
(略)
|-  type:mvhd(offset:6115 len:108):
      version:0 flags:0
      creationTime:0
      modificationTime:0
      timeScale:22050
      duration:26460
(略)
|-|-|-      type:hdlr(offset:6411 len:45):Handler reference
              version:0 flags:0
              componentType:    
              componentSubType:vide
(略)
              componentName:VideoHandler 
```

mvhd の timeScale 22050、duration 26460 で、全体の長さは 26460 / 22050 = 1.2 秒です (音声の track が映像より少し長い)。

# レベル 3: 詳細

位置は box の先頭から数えたバイト位置です。仕様書の欄の名前を書き、IO_ISOBMFF が読むものはそのキーも書きます。

## mvhd (Movie Header)

| 位置 (version 0) | 大きさ | 内容 | IO_ISOBMFF のキー |
|---|---|---|---|
| 8 | 1, 3 | Version (0 か 1)、Flags | `version`, `flags` |
| 12 | 4 (version 1 は 8) | CreationTime: 1904 年 1 月 1 日 0 時 (UTC) からの秒数 | `creationTime` |
| 16 | 4 (8) | ModificationTime | `modificationTime` |
| 20 | 4 | TimeScale: 1 秒の刻みの数 | `timeScale` |
| 24 | 4 (8) | Duration: 全体の長さ (TimeScale 単位) | `duration` |
| 28 | 4 | Rate: 再生速度 (16.16 の固定小数。0x00010000 で 1.0) | `preferredRate` |
| 32 | 2 | Volume: 音量 (8.8 の固定小数。0x0100 で 1.0) | `preferredVolume` |
| 34 | 2 + 8 | Reserved | `reserved1`, `reserved2` |
| 44 | 4×9 | Matrix: 変換行列 | `matrix` |
| 80 | 4×6 | Reserved (QuickTime の previewTime など) | `previewTime` 〜 `currentTime` |
| 104 | 4 | NextTrackID: 次に使える track の ID | `nextTrackID` |

tkhd (Track Header) は、track の ID、長さ、音量、表示の幅と高さ (16.16 の固定小数) を持ちます。`sample.f4v` の映像の tkhd の `width` は 2097152 (0x00200000) で、32.0 です。

## mdhd と hdlr (track の種類)

mdhd は track ごとの TimeScale と Duration を持ちます (形は mvhd の先頭と同じで、その後に 3 文字の言語の符号)。
`sample.f4v` の映像は TimeScale 10240、音声は 22050 です。IO_ISOBMFF は mdhd を読みません。

hdlr は track の種類です。

| 位置 | 大きさ | 内容 | IO_ISOBMFF のキー |
|---|---|---|---|
| 12 | 4 | Predefined (0) | `componentType` |
| 16 | 4 | HandlerType: `vide` (映像)、`soun` (音声)、`data`、`hint` | `componentSubType` |
| 20 | 4×3 | Reserved | `componentManufacturer`, `componentFlags`, `componentFlagsMask` |
| 32 | n | Name: NUL で終わる UTF-8 の名前 | `componentName` |

```
0000190b: 0000 002d 6864 6c72 0000 0000 0000 0000  ...-hdlr........
0000191b: 7669 6465 0000 0000 0000 0000 0000 0000  vide............
0000192b: 5669 6465 6f48 616e 646c 6572 00         VideoHandler.
```

## サンプルテーブル

minf の下の stbl に、サンプル (映像の 1 フレーム、音声の 1 まとまり) の表が入っています。どれも FullBox です。

| box | 内容 | 必須 |
|---|---|---|
| `stsd` | サンプルの形式 (符号化方式と、復号の設定) | Y |
| `stts` | サンプルの長さ (復号の時刻) | Y |
| `ctts` | 表示の時刻と復号の時刻の差 (B フレームのあるとき) | N |
| `stss` | キーフレームのサンプルの番号 (無ければ全部がキーフレーム) | N |
| `stsc` | チャンクごとのサンプルの数 | Y |
| `stsz` | サンプルごとの大きさ | N |
| `stco` / `co64` | チャンクの位置 (ファイルの先頭から。co64 は 8 バイト) | Y (どちらか) |

### stts (Decoding Time to Sample)

| 大きさ | 内容 |
|---|---|
| 4 | Count: 下の組の数 |
| 4 + 4 | SampleCount (続くサンプルの数)、SampleDelta (1 サンプルの長さ、mdhd の TimeScale 単位) の組を Count 個 |

```
00001a2a: 0000 0018 7374 7473 0000 0000 0000 0001  ....stts........
00001a3a: 0000 000a 0000 0400                      ........
```

映像は 10 サンプルが 1024 ずつ (10240 で割って 0.1 秒) です。

### stsc (Sample to Chunk)

| 大きさ | 内容 |
|---|---|
| 4 | Count |
| 4 + 4 + 4 | FirstChunk (この組が始まるチャンクの番号、1 から)、SamplesPerChunk、SampleDescIndex の組を Count 個 |

```
00001a6e: 0000 0028 7374 7363 0000 0000 0000 0002  ...(stsc........
00001a7e: 0000 0001 0000 0002 0000 0001 0000 0002  ................
00001a8e: 0000 0001 0000 0001                      ........
```

「チャンク 1 から 2 サンプルずつ」「チャンク 2 から 1 サンプルずつ」です。組は次の組の FirstChunk の手前まで続くので、チャンク 1 に 2 サンプル、チャンク 2〜9 に 1 サンプルずつ、全部で 10 サンプルです。

### stsz (Sample Size)

| 大きさ | 内容 |
|---|---|
| 4 | ConstantSize: 全サンプルが同じ大きさならその値、違うなら 0 |
| 4 | SizeCount: サンプルの数 |
| 4×SizeCount | SizeTable (ConstantSize が 0 のときだけ) |

映像のサンプルの大きさは、1156、47、60、57、56、62、48、49、45、40 です。最初のキーフレームだけが大きくなっています。

### stco / co64 (Chunk Offset)

| 大きさ | 内容 |
|---|---|
| 4 | OffsetCount |
| 4×OffsetCount (stco) / 8×OffsetCount (co64) | Offsets: 各チャンクの、ファイルの先頭からの位置 |

```
00001ad2: 0000 0034 7374 636f 0000 0000 0000 0009  ...4stco........
00001ae2: 0000 0030 0000 05fd 0000 08a6 0000 0a54  ...0...........T
00001af2: 0000 0c09 0000 0dc7 0000 0f6a 0000 1101  ...........j....
00001b02: 0000 133f                                ...?
```

映像のチャンクは 9 つで、最初は 0x30 = 48 (mdat の中身の先頭) です。

### stsd (Sample Description)

| 大きさ | 内容 |
|---|---|
| 4 | Count |
| | サンプルの形式の box を Count 個。type が符号化方式を表す |

| 種類 | type | 中の設定の box |
|---|---|---|
| H.264 | `avc1` (`H264` `h264` も) | `avcC` (SPS と PPS) |
| AAC | `mp4a` | `esds` |
| MP3 | `.mp3` | |
| VP6 | `VP6F` `VP6A` `VP60` `VP61` `VP62` | |
| 静止画 | `gif ` `png ` `jpeg` | |
| データ | `text` `tx3g` `amf0` `amf3` | |

映像の形式の box (VisualSampleEntry) は、6 バイトの Reserved と 2 バイトの DataReferenceIndex の後に、幅と高さなどを持ちます。`sample.f4v` の `avc1` の幅と高さは `00 20` `00 20` (32x32) です。

![サンプルテーブルからフレームの位置を求める](https://raw.githubusercontent.com/wiki/yoya/IO_F4V/images/f4v-sample-tables.svg)

## F4V 独自の box

仕様書で Adobe が決めた box です。IO_ISOBMFF はどれも中身を読まず、書き出すときは元のバイト列を写します。

| box | 場所 | 内容 |
|---|---|---|
| `uuid` | 最上位、moov の直後 | XMP のメタデータ。UUID は `BE 7A CF CB 97 A9 42 E8 9C 71 99 94 91 E3 AF AC`。64 MB まで |
| `auth` `titl` `dscp` `cprt` | moov の中 | 作者、題名、説明、著作権のタグ (言語の符号と文字列) |
| `meta` / `ilst` | 最上位、moov、trak | メタデータのタグの列 (ilst の TAGRECORD) |
| `pdin` | ftyp の直後 | 漸次ダウンロードの目安 (転送速度と、再生を始めるまでの時間の組) |
| `afra` | 最上位 | HTTP ストリーミングのフラグメントのランダムアクセスの表 |
| `abst` (`asrt`, `afrt`) | 最上位 | HTTP ストリーミングの起動情報 (セグメントとフラグメントの表) |
| `rtmp` (`amhp`, `amto`) | stsd の中 | Adobe Mux Hint のサンプルの形式 |
| `encv` `enca` `encr` と `adkm` など | stsd の中 | 暗号化した track (Adobe の DRM) |

# レベル 4: 実務

## フレームの位置の求め方 (仕様どおりの読み方)

ある track の n 番目のサンプルの位置は、次のように求めます (上の図)。

1. stsc で、n 番目のサンプルが何番目のチャンクの何番目かを求めます。
2. stco (か co64) で、そのチャンクの位置を得ます。
3. stsz で、チャンクの中でそれより前のサンプルの大きさを足します。
4. stts (と ctts) で時刻を、stss でキーフレームかどうかを得ます。

`sample.f4v` の映像の 2 番目のサンプルは、チャンク 1 の 2 つ目なので、48 + 1156 = 1204 バイト目から 47 バイトです。その後ろの 1251 バイト目からが、音声の最初のチャンク (音声の stco の最初の値) です。

IO_F4V (IO_ISOBMFF) はサンプルテーブルを解釈しないので、この計算はできません。

## 版や拡張の違い

- **version 1**: mvhd、tkhd、mdhd は version 1 で時刻と長さが 64 ビットになります。4 GiB を超えるファイルでは stco の代わりに co64 を使います。
- **HTTP ストリーミング (Flash Player 10.1 から)**: 動画を「セグメント」と、その中の「フラグメント」に分けて HTTP で配ります (F4F)。
  フラグメントは afra、abst、moof (Movie Fragment)、mdat の順の box で、ftyp や moov を持ちません。全体の目次は F4M というマニフェストファイルです。
- **暗号化**: Adobe の DRM で track を暗号化すると、stsd の形式が `encv` などになり、元の形式は `frma` に入ります。

## よくある落とし穴・互換性

- **moov と mdat の順番**: 仕様は ftyp、moov、mdat の順を勧めています (moov が先にあると、ダウンロードしながら再生を始められる)。ffmpeg は既定では mdat を先に書くので、`sample.f4v` も moov が後ろです。
  `ffmpeg -i sample.f4v -c copy -movflags +faststart -f f4v fast.f4v` で moov を前に移すと、ffmpeg は stco の値をすべて書き直します (映像の最初のチャンクは 48 から 1665 になる)。
- **stco の書き直し**: IO_F4V の `build()` は stco を書き直しません。box の順番を変えたり、mdat より前の box の大きさを変えたりすると、フレームの位置がずれて再生できなくなります。

  ![box を並べ替えたときの stco のずれ](https://raw.githubusercontent.com/wiki/yoya/IO_F4V/images/f4v-faststart.svg)

  `sample.f4v` の `boxTree` を ftyp、moov、free、mdat の順にして `build()` したファイルは、ffmpeg で `Invalid NAL unit size` などのエラーになります。何も変えずに `build()` すれば、元と同じバイト列になります。
- **`ERROR mdat no _mdatId`**: F4V を `build()` すると、IO_ISOBMFF が標準エラーにこう出します。iloc (画像の item の表) が無いためで、出力には影響しません。
- **ブランドの空白**: `f4v ` は 4 文字目が空白です。文字列で比べるときに落とさないようにします。
- **udta の中の meta**: ffmpeg は udta の中に iTunes 形式の meta (hdlr が `mdir`、ilst) を書きます。Flash Player は udta の中身を無視します。

## 安全 (攻撃に使われる点)

- **表の大きさ**: stsz の SizeCount や stco の OffsetCount などは、box の大きさを超える値を入れられます。数を信じてメモリを取らず、box の残りのバイト数と比べます。
- **位置**: stco の値は、mdat の外やファイルの外を指すことがあります。サンプルを読む前に範囲を確かめます。
- **表どうしの食い違い**: stts、stsc、stsz のサンプルの数が合わないことがあります。どれかの表の終わりで止めるようにします。
- 共通の注意は [ISOBMFF 形式](https://github.com/yoya/IO_ISOBMFF/wiki/Format) の「安全」にあります。

## 道具

| 道具 | 使い方 |
|---|---|
| `php sample/f4vdump.php -f file.f4v -t` | IO_F4V で box の木を出す (`-h` で 16 進ダンプ付き、`-f -` で標準入力) |
| `ffprobe file.f4v` | track の符号化方式、大きさ、長さ |
| `ffprobe -v trace file.f4v` | ffmpeg が読んだ box を、stbl の中まで出す |
| `ffmpeg -i in.mp4 -c copy -f f4v out.f4v` | MP4 を F4V にする (ブランドが `f4v ` になる) |
| `ffmpeg -i in.f4v -c copy -movflags +faststart -f f4v out.f4v` | moov を前に移す (stco も直す) |
| `xxd file.f4v` | バイト列をそのまま見る |

## IO_F4V でどこまで読めるか

IO_F4V は IO_ISOBMFF をそのまま継承したクラスです。box の木はすべて読めますが、中身を解釈するのは ftyp、moov・trak・mdia、mvhd・tkhd・hdlr などだけです。
mdhd、edts、minf (その下のサンプルテーブル)、udta と、F4V 独自の box は解釈しません。書き出すときは元のバイト列を写し、stco は書き直しません。
細かい制限は [README の「既知の制限」](https://github.com/yoya/IO_F4V#既知の制限) と、[IO_ISOBMFF の既知の制限](https://github.com/yoya/IO_ISOBMFF/wiki/Design#既知の制限) にあります。

## mdat の size が 0 と 1 で変わるヘッダ長

`moov_first.f4v` の末尾にある `mdat` は size=0。メディアデータは 8 バイトの基本ヘッダの直後から EOF まで続く。いっぽう `large_mdat.f4v` は size=1 の直後に通常どおり type があり、続く 8 バイトが largesize。通常の mdat ならヘッダは合計 16 バイトになる。largesize はその 16 バイトも含む。

size=0 の mdat の後ろへ単純に box を追記すると、そのバイト列まで mdat に取り込まれる。末尾を伸ばせばよいか、先に既存 box の size を確定する必要があるかは、この 4 バイトで決まる。

[テストデータ生成コード](https://github.com/yoya/IO_F4V/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_F4V/blob/master/tests/run.php)

## 仕様

- [Adobe Flash Video File Format Specification Version 10.1](https://veovera.org/docs/legacy/video-file-format-v10-1-spec.pdf) (F4V と FLV の仕様の写し)
- ISO/IEC 14496-12 ISO base media file format (F4V の仕様は 2008 年版を参照、有償)
- ISO/IEC 14496-15 (avcC などの、H.264 を ISOBMFF に入れる決まり、有償)

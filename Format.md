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
| 3. 詳細 | パーサを書く・直す人 | mvhd、hdlr、サンプルテーブル (stsd, stts, stsc, stsz, stco)、F4V 独自の box、box の全一覧、サンプルエントリ、ilst のタグ、HTTP ストリーミング、DRM、特別な値 |
| 4. 実務 | 実際のファイルを扱う人 | フレームの探し方、HTTP ストリーミング、box の順番の落とし穴、安全、仕様書の誤り、ffmpeg の出力、道具、うんちく |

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

- `ftyp`: ブランド `f4v `。
- `mdat`: 映像と音声のデータ。フレーム (サンプル) が、いくつかずつのまとまり (チャンク) にされて、映像と音声が交互に並びます。
- `moov`: 目録。track (映像と音声で 1 つずつ) ごとに、サンプルの時刻・大きさ・位置の表を持ちます。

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

## F4V の box の全一覧

仕様書の表 1 (F4V の box の木) と表 2 (stsd の中の木) に載っている box と、3 章のメタデータの box です。仕様書で Adobe が決めたものは「Adobe」の列に印を付けています。「必須」は仕様書の Required の欄で、親の box があるときに要るかどうかです。
「IO_F4V」の列は IO_ISOBMFF の扱いで、「生のまま」は中身を読まずに元のバイト列を写すことです。親が生のままなら、その中の box は木に出ません。

![F4V の box の木](https://raw.githubusercontent.com/wiki/yoya/IO_F4V/images/f4v-box-tree.svg)

| box | 置き場所 | 必須 | Adobe | 中身 | IO_F4V |
|---|---|---|---|---|---|
| `ftyp` | 最上位 | Y | | ブランド。moov と mdat より前、できれば先頭 | 解釈 |
| `pdin` | 最上位 | N | | 転送速度 (バイト/秒) と再生を始めるまでの待ち時間 (ミリ秒) の組の列 | 生のまま |
| `afra` | 最上位 | HTTP ストリーミングで Y | ○ | fragment の中のランダムアクセスの位置の表 | 生のまま |
| `abst` | 最上位 | HTTP ストリーミングで Y | ○ | 起動情報。サーバ、品質、セグメントとフラグメントの表 | 生のまま |
| `asrt` | abst | Y | ○ | セグメントの表 (ランレングス) | 生のまま |
| `afrt` | abst | Y | ○ | フラグメントの表 (ランレングス) | 生のまま |
| `moov` | 最上位 | Y | | ムービーのコンテナ。1 つ | コンテナ |
| `mvhd` | moov | Y | | timescale、長さ、行列、次の track の ID | 解釈 |
| `trak` | moov | Y | | track のコンテナ。1 つ以上 | コンテナ |
| `tkhd` | trak | Y | | track の ID、長さ、音量、行列、幅と高さ | 解釈 |
| `edts` | trak | N | | 編集リストのコンテナ。無ければ時間軸はそのまま対応 | 生のまま |
| `elst` | edts | N | | 編集リスト (長さ、メディアの時刻、速さ) | 生のまま |
| `mdia` | trak | Y | | メディアのコンテナ | コンテナ |
| `mdhd` | mdia | Y | | track の timescale、長さ、言語 | 生のまま |
| `hdlr` | mdia | Y | | track の種類 (`vide` `soun` `data` `hint`) | 解釈 |
| `minf` | mdia | Y | | メディア情報のコンテナ | 生のまま |
| `vmhd` | minf | 映像で Y | | 合成の方法と色。flags は 1 | 生のまま |
| `smhd` | minf | 音声で Y | | 左右のバランス (8.8 の固定小数) | 生のまま |
| `hmhd` | minf | ヒントで Y | | PDU の最大と平均の大きさ、ビットレート | 生のまま |
| `nmhd` | minf | ほかの track で Y | | 中身は version と flags だけ | 生のまま |
| `dinf` | minf | Y | | データの在りかのコンテナ | 生のまま |
| `dref` | dinf | Y | | データの参照の表。F4V では `url ` だけ | 生のまま |
| `url ` | dref | Y | | flags が 1 なら同じファイル (文字列は無し) | 生のまま |
| `stbl` | minf | Y | | サンプルテーブルのコンテナ | 生のまま |
| `stsd` | stbl | Y | | サンプルエントリの列 (下の表 2) | 生のまま |
| `stts` | stbl | Y | | 復号の時刻 | 生のまま |
| `ctts` | stbl | N | | 表示の時刻のずれ | 生のまま |
| `stsc` | stbl | Y | | サンプルとチャンクの対応 | 生のまま |
| `stsz` | stbl | N | | サンプルの大きさ | 生のまま |
| `stco` / `co64` | stbl | どちらか Y | | チャンクの位置 (32 / 64 ビット) | 生のまま |
| `stss` | stbl | N | | キーフレームの番号 | 生のまま |
| `sdtp` | stbl、traf | N | | サンプルの依存関係 (1 サンプル 1 バイト) | 生のまま |
| `mvex` | moov | N | | fragment があるときの既定値のコンテナ | 生のまま |
| `mehd` | mvex | N | | fragment を含めた全体の長さ | 生のまま |
| `trex` | mvex | Y | | track ごとの fragment の既定値 | 生のまま |
| `auth` `titl` `dscp` `cprt` | moov | N | ○ | 作者、題名、説明、著作権 (言語と文字列) | 生のまま |
| `udta` | moov、trak | N | | ユーザーデータ。Flash Player は中身を無視する | 生のまま |
| `uuid` | 最上位 | N | ○ | XMP のメタデータ。moov の直後に置く | 生のまま |
| `moof` | 最上位 | HTTP ストリーミングで Y | | ムービーフラグメント | 生のまま |
| `mfhd` | moof | Y | | 1 から始まる通し番号 | 生のまま |
| `traf` | moof | N | | track フラグメント | 生のまま |
| `tfhd` | traf | Y | | track の ID と既定値 | 生のまま |
| `trun` | traf | N | | サンプルの列 | 生のまま |
| `mdat` | 最上位 | HTTP ストリーミング以外で Y | | メディアデータ | 生のまま |
| `meta` | 最上位、moov、trak | N | | メタデータのコンテナ (version と flags は 0) | コンテナ |
| `ilst` | meta | N | | タグの列 (下の「ilst のタグ」) | 生のまま |
| `free` / `skip` | どこでも | N | | 空き | 生のまま |
| `mfra` | 最上位 | N | | ランダムアクセスの表。ファイルの最後に置く | 生のまま |
| `tfra` | mfra | N | | track ごとのランダムアクセスの位置 | 生のまま |
| `mfro` | mfra | Y | | mfra の長さ。mfra の最後に置く | 生のまま |

stsd の中 (仕様書の表 2) は次のとおりです。

| box | 置き場所 | 必須 | Adobe | 中身 |
|---|---|---|---|---|
| 符号化方式ごとのサンプルエントリ | stsd | 暗号化しないなら Y | | 下の「サンプルエントリの type」 |
| `rtmp` | stsd | HTTP ストリーミングで Y | ○ | Adobe Mux Hint のサンプルエントリ |
| `amhp` | rtmp | Y | ○ | ヒントのモードの表 |
| `amto` | rtmp | N | ○ | 最初のヒントのサンプルの時刻 |
| `encv` `enca` `encr` | stsd | 暗号化で Y | | 暗号化した映像、音声、データのサンプルエントリ。元のエントリの後ろに sinf を足したもの |
| `sinf` | encv など | Y | | 保護方式の情報のコンテナ |
| `frma` | sinf | Y | | 元のサンプルエントリの type |
| `schm` | sinf | Y | | 方式。`adkm`、version 1 |
| `schi` | sinf | Y | | 方式の情報のコンテナ |
| `adkm` | schi | Y | ○ | Adobe の DRM の鍵管理 |
| `ahdr` | adkm | Y | ○ | 暗号の形式の版 (1: FMRMS 1.x、2: Flash Access 2.0) |
| `aprm` | ahdr | Y | ○ | 標準の暗号のパラメータ |
| `aeib` | aprm | Y | ○ | 暗号の方式 (`AES-CBC`) と鍵の長さ (16 バイト) |
| `akey` | aprm | Y | ○ | 鍵を取りに行く情報 |
| `aps` | akey | N | ○ | FMRMS 1.x のパラメータ (仕様書は中身を書いていない) |
| `flxs` | akey | N | ○ | Flash Access 2.0 のパラメータ (Base64 の文字列) |
| `asig` | ahdr | N | ○ | Adobe の署名 (仕様書は中身を書いていない) |
| `adaf` | adkm | Y | ○ | サンプルの前に付けるヘッダの形式 (選択的な暗号、IV の長さ 16) |

IO_ISOBMFF は minf より下を読まないので、表 2 の box はどれも木に出ません。

### テキストのサンプルの中の box

`text` や `tx3g` のサンプル (mdat の中) に入れる box です。中身は ActionScript の `onTextData` に渡されます。

| box | 中身 |
|---|---|
| `styl` | 文字の範囲ごとのフォント、大きさ、色 (RGBA) |
| `hlit` | 強調する文字の範囲 |
| `hclr` | 強調の色 (RGB、各 16 ビット) |
| `krok` | カラオケ。開始時刻と、終了時刻と文字の範囲の組の列 |
| `dlay` | スクロールの遅れ |
| `drpo` | 影のずれ (x、y) |
| `drpt` | 影の不透明度 (16 ビット) |
| `href` | 文字の範囲に付けるリンクの URL と ALT の文字列 |
| `tbox` | 文字の枠 (上、左、下、右) |
| `blnk` | 点滅させる文字の範囲 |
| `twrp` | 折り返すかどうか |

## サンプルエントリの type と符号化方式

| 種類 | type | 16 進 | 補足 |
|---|---|---|---|
| MP3 | `.mp3` | 0x2E6D7033 | 先頭の `.` で 4 文字にする |
| AAC | `mp4a` | 0x6D703461 | 中に `esds`。オブジェクトタイプ 1 (Main)、2 (LC)、5 (HE、SBR) |
| GIF | `gif ` | 0x67696620 | 静止画。末尾は空白 |
| PNG | `png ` | 0x706E6720 | 静止画。末尾は空白 |
| JPEG | `jpeg` | 0x6A706567 | 静止画 |
| H.264 | `avc1` `H264` `h264` | 0x61766331 0x48323634 0x68323634 | 中に `avcC`。ヘッダの後の 1 バイト目がプロファイル、3 バイト目がレベル |
| VP6 | `VP6F` `VP6A` `VP60` `VP61` `VP62` | 0x56503646 〜 0x56503632 | |
| テキスト | `text` `tx3g` | 0x74657874 0x74783367 | ActionScript に渡す |
| AMF | `amf0` `amf3` | 0x616D6630 0x616D6633 | キューポイント (下の「AMF のデータ track」) |
| ヒント | `hint` `rtmp` | | `rtmp` は HTTP ストリーミング |

Flash Player が受け付ける H.264 のプロファイル (avcC のプロファイルの値) は、0 (プロファイルを書いていない古いファイル)、66 (Baseline)、77 (Extended)、88 (Main)、100 (High)、110 (High 10)、122 (High 4:2:2)、144 (High 4:4:4) です。仕様書は 88 を Main、77 を Extended としていますが、H.264 の profile_idc では 77 が Main、88 が Extended です (下の「仕様書の誤り」)。

VisualSampleEntry の決まった値は、解像度 0x00480000 (72 dpi)、frame_count 1、depth 0x0018、最後の pre_defined が −1 です。AudioSampleEntry は、チャンネル数 2、サンプルの大きさ 16 が既定で、サンプリング周波数は 16.16 の固定小数です。

## ilst のタグ

仕様書の ilst は、4 バイトの TagCount の後に TAGRECORD が並びます。TAGRECORD は「長さ、タグの名前 (4 バイト)、データの長さ、`data`、DataType、予約 (0)、データ」です。ファイル全体で、ilst と auth などのタグを合わせて 256 個までです。

| DataType | 中身 |
|---|---|
| 0 | 独自のデータ。タグが `trkn` か `disk` なら UI32 1 つ |
| 1 | 文字列 |
| 13、14 | バイナリ |
| 21 | 汎用のデータ |

auth、titl、dscp、cprt は FullBox (version 0) で、1 ビットの pad、5 ビット × 3 の言語 (mdhd と同じ)、文字列 (65535 バイトまで) です。

## AMF のデータ track (キューポイント)

AMF0 か AMF3 のサンプルを持つデータ track は、hdlr が `data`、メディアヘッダが `nmhd`、サンプルエントリが `amf0` か `amf3` です。stts の時刻に AMF を復号し、ctts の時刻に ActionScript に渡します。データ track は 1 つだけです。
サンプルの最初の値が、呼び出すメソッドの名前です。次の名前は Flash Player が使うので、ActionScript には渡りません。

`attachAudio` `attachVideo` `call` `close` `getBufferInfo` `onStatus` `pause` `play` `play2` `publish` `receiveAudio` `receiveVideo` `seek` `send` `setBufferTime`

## HTTP ストリーミングの box

Flash Player 10.1 からの HTTP ストリーミングでは、マニフェスト (F4M) と、fragment を持つ F4V (F4F) を使います。

![HTTP ストリーミングのセグメントとフラグメント](https://raw.githubusercontent.com/wiki/yoya/IO_F4V/images/f4v-http-streaming.svg)

abst (FullBox) の主な欄です。

| 欄 | 大きさ | 中身 |
|---|---|---|
| BootstrapinfoVersion | 4 | 起動情報の版 |
| Profile | 2 ビット | 0: Named Access、1: Range Access |
| Live | 1 ビット | 1 ならライブ |
| Update | 1 ビット | 0 なら全体、1 なら前の版への差分 |
| Reserved | 4 ビット | 0 |
| TimeScale | 4 | ふつう 1000 (ミリ秒) |
| CurrentMediaTime | 8 | 最新のフラグメントの時刻。ライブでなければ 0 でもよい |
| SmpteTimeCodeOffset | 8 | SMPTE のタイムコードとのずれ (ミリ秒)。使わなければ 0 |
| MovieIdentifier | NUL 終わり | URL を作るのに使う名前 |
| ServerEntryCount と表 | 1 + n | サーバの URL (望ましい順) |
| QualityEntryCount と表 | 1 + n | 品質の名前 (高い順) |
| DrmData、MetaData | NUL 終わり | DRM の情報、メタデータ |
| SegmentRunTableCount と asrt | 1 + n | 1 以上 |
| FragmentRunTableCount と afrt | 1 + n | 1 以上 |

`tests/data/moov_first.f4v` には、abst の MetaData までの部分が入っています (asrt と afrt は無い)。

```
00000199: 0000 002a 6162 7374 0000 0000 0000 0001  ...*abst........
000001a9: 0000 0003 e800 0000 0000 0000 0000 0000  ................
000001b9: 0000 0000 0000 0000 0000                 ..........
```

version 0、flags 0、BootstrapinfoVersion 1、Profile・Live・Update が 0、TimeScale 0x3e8 (1000)、CurrentMediaTime と SmpteTimeCodeOffset が 0、その後に空の MovieIdentifier、ServerEntryCount 0、QualityEntryCount 0、空の DrmData と MetaData の 5 バイトです。

asrt と afrt は「最初の番号と、同じ値が続く数」のランレングスの表で、次の項目の最初の番号の手前までが同じ値です。afrt の FragmentDuration が 0 の項目だけは、続く 1 バイトの DiscontinuityIndicator が意味を持ちます。

| DiscontinuityIndicator | 意味 |
|---|---|
| 0 | プレゼンテーションの終わり |
| 1 | フラグメントの番号が飛ぶ |
| 2 | 時刻が飛ぶ |
| 3 | 番号と時刻の両方が飛ぶ |
| 4〜255 | 予約 |

afra は、flags の後の 1 バイトの LongIDs (セグメントとフラグメントの番号が 32 ビット)、LongOffsets (位置が 64 ビット)、GlobalEntries (ほかのフラグメントの項目がある) の 3 ビットで、後ろの表の欄の幅が変わります。

フラグメントの URL は `http://<ServerBaseUrl>/<MovieIdentifier><QualitySegmentUrlModifier>Seg<セグメントの番号>-Frag<フラグメントの番号>` です。番号に 0 を前に付けません。仕様書の例は `http://adobe.com/MyMovie/highSeg1-Frag210` です。

### Adobe Mux Hint track

`rtmp` のサンプルエントリを持つヒントの track は、FLV のタグと同じ形のパケットを持ちます。

| モード | 値 | 中身 |
|---|---|---|
| immediate | 0 | ヒントのサンプルの中にメディアのデータを入れる (データが重複しうる) |
| immediate noDuplication | 1 | 0 と同じだが、元の track の stco をヒントのサンプルの中のデータに向け、重複させない。チャンクは 1 サンプルずつになる |
| sample | 2 | ヒントのサンプルは、元の track のサンプル番号とずれと長さを指す |

FLV 互換のモードでは、ヒントのサンプルを並べた mdat が、FLV のファイルの一部とバイト単位で同じになります。パケットのヘッダの TagType は 8 (音声) と 9 (映像) で、18 (スクリプト) は使いません。

## DRM

暗号化した track は、サンプルエントリの type を `encv` (映像)、`enca` (音声)、`encr` (データ) に変え、元の type を `frma` に移します。各サンプルの前には、Access Unit Header が付きます。

| 欄 | 大きさ | 中身 |
|---|---|---|
| EncryptedAU | 1 ビット | 1 ならこのサンプルは暗号化されている |
| Reserved | 7 ビット | 0 |
| IV | 16 バイト | EncryptedAU が 1 のときだけ。AES-CBC の IV |

暗号化したサンプルは RFC 2630 のパディングで 16 バイトの倍数にします。足すバイトの値は足したバイト数で、もともと 16 の倍数でも 16 バイト (値は 16) を足します。

![F4V の暗号化した track の box](https://raw.githubusercontent.com/wiki/yoya/IO_F4V/images/f4v-drm.svg)

## 特別な値

| 場所 | 値 | 意味 |
|---|---|---|
| ftyp の major_brand | `f4v ` (0x66347620) | 4 文字目は空白 |
| ftyp の minor_version | | 参考の値。適合の判定に使わない |
| BOXHEADER の TotalSize | 0 / 1 | ファイルの終わりまで / 64 ビットの ExtendedSize が続く |
| mvhd、tkhd の Matrix | {0x00010000, 0, 0, 0, 0x00010000, 0, 0, 0, 0x40000000} | F4V では必ずこの値 |
| mvhd の NextTrackID | 0 は不可 | 全ビット 1 は「未定」 |
| tkhd の Flags | ビット 0 / 1 / 2 | track が有効 / プレゼンテーションに使う / プレビューに使う |
| tkhd の Layer、AlternateGroup | 0 | F4V では 0 |
| tkhd の Volume | 0x0100 / 0 | 音声の track / それ以外 |
| elst の MediaTime | −1 | 空の編集 (隙間)。最後の編集にはしない |
| elst の MediaRateInteger | 0 | dwell (止めて見せる)。既定は 1 |
| mdhd の Language | 1 ビットの pad と 5 ビット × 3 | 各 5 ビットに 0x60 を足すと ASCII |
| vmhd の Flags | 1 | 決まった値 |
| url の Flags | 1 | メディアデータは同じファイル |
| stsz の ConstantSize | 0 以外 | 全サンプルがこの大きさで、表は無い |
| stss | 無し | 全サンプルがキーフレーム |
| sdtp と SAMPLEFLAGS の 2 ビットの欄 | 0 / 1 / 2 / 3 | 不明 / はい / いいえ / 予約 |
| SAMPLEFLAGS の SampleIsDifferenceSample | 0 / 1 | キーフレーム / それ以外 |
| SAMPLEFLAGS の SampleDegradationPriority | 1 | 仕様書は「予約。1 にする」 |
| tfhd の Flags | 0x000001 / 0x000002 / 0x000008 / 0x000010 / 0x000020 / 0x010000 | BaseDataOffset / SampleDescriptionIndex / 既定の長さ / 既定の大きさ / 既定のフラグがある / duration-is-empty |
| trun の Flags | 0x000001 / 0x000004 / 0x000100 / 0x000200 / 0x000400 / 0x000800 | DataOffset / FirstSampleFlags / 長さ / 大きさ / フラグ / 表示時刻のずれがある。0x000004 と 0x000400 は同時に使わない |
| tfra の NumberEntry | 0 | 全サンプルがランダムアクセスできる |
| mfhd の SequenceNumber | 1 から | fragment ごとに 1 ずつ増える |
| uuid (XMP) の UUID | `BE 7A CF CB 97 A9 42 E8 9C 71 99 94 91 E3 AF AC` | moov の直後に置き、64 MB まで |
| schm の SchemeType | `adkm` | Adobe の DRM |

`tests/data/basic.f4v` の映像の track の elst と mdhd です。

```
00000114: 0000 0024 6564 7473 0000 001c 656c 7374  ...$edts....elst
00000124: 0000 0000 0000 0001 0000 f858 0000 0000  ...........X....
00000134: 0001 0000 0000 0075 6d64 6961 0000 0020  .......umdia... 
00000144: 6d64 6864 0000 0000 0000 0000 0000 0000  mdhd............
00000154: 0000 5dc0 0000 f858 55c4 0000            ..]....XU...
```

elst は EntryCount 1 で、SegmentDuration 0xf858 (63576)、MediaTime 0、MediaRateInteger 1、MediaRateFraction 0 です。mdhd は TimeScale 0x5dc0 (24000)、Duration 63576、Language `55 c4` (pad 0 と 21、14、4 で `und`) です。

SAMPLEFLAGS の 32 ビットの配置は、[ISOBMFF 形式](https://github.com/yoya/IO_ISOBMFF/wiki/Format) の「特別な値と決まり」の図にあります。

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

- version 1: mvhd、tkhd、mdhd は version 1 で時刻と長さが 64 ビットになります。チャンクの位置が 32 ビットに収まらない (4 GiB を超える) ときは、stco の代わりに co64 を使います。
- HTTP ストリーミング (Flash Player 10.1 から): 動画を「セグメント」と、その中の「フラグメント」に分けて HTTP で配ります (F4F)。
  フラグメントは afra、abst、moof (Movie Fragment)、mdat の順の box で、ftyp や moov を持ちません。全体の目次は F4M というマニフェストファイルです。
- 暗号化: Adobe の DRM で track を暗号化すると、stsd の形式が `encv` などになり、元の形式は `frma` に入ります。

## よくある落とし穴・互換性

- moov と mdat の順番: 仕様は ftyp、moov、mdat の順を勧めています (moov が先にあると、ダウンロードしながら再生を始められる)。ffmpeg は既定では mdat を先に書くので、`sample.f4v` も moov が後ろです。
  `ffmpeg -i sample.f4v -c copy -movflags +faststart -f f4v fast.f4v` で moov を前に移すと、ffmpeg は stco の値をすべて書き直します (映像の最初のチャンクは 48 から 1665 になる)。
- stco の書き直し: IO_F4V の `build()` は stco を書き直しません。box の順番を変えたり、mdat より前の box の大きさを変えたりすると、フレームの位置がずれて再生できなくなります。

  ![box を並べ替えたときの stco のずれ](https://raw.githubusercontent.com/wiki/yoya/IO_F4V/images/f4v-faststart.svg)

  `sample.f4v` の `boxTree` を ftyp、moov、free、mdat の順にして `build()` したファイルは、ffmpeg で `Invalid NAL unit size` などのエラーになります。何も変えずに `build()` すれば、元と同じバイト列になります。
- `ERROR mdat no _mdatId`: F4V を `build()` すると、IO_ISOBMFF が標準エラーにこう出します。iloc (画像の item の表) が無いためで、出力には影響しません。
- ブランドの空白: `f4v ` は 4 文字目が空白です。文字列で比べるときに落とさないようにします。
- udta の中の meta: ffmpeg は udta の中に iTunes 形式の meta (hdlr が `mdir`、ilst) を書きます。Flash Player は udta の中身を無視します。

## 安全 (攻撃に使われる点)

- 表の大きさ: stsz の SizeCount や stco の OffsetCount などは、box の大きさを超える値を入れられます。数を信じてメモリを取らず、box の残りのバイト数と比べます。
- 位置: stco の値は、mdat の外やファイルの外を指すことがあります。サンプルを読む前に範囲を確かめます。
- 表どうしの食い違い: stts、stsc、stsz のサンプルの数が合わないことがあります。どれかの表の終わりで止めるようにします。
- 共通の注意は [ISOBMFF 形式](https://github.com/yoya/IO_ISOBMFF/wiki/Format) の「安全」にあります。

## 仕様書 (Version 10.1) の誤り

仕様書を ISO/IEC 14496-12 や ITU-T H.264、他の節と突き合わせると、次の食い違いがあります。

| 場所 | 仕様書の記述 | 正しいと考えられるもの |
|---|---|---|
| 1.8.2 の H.264 のプロファイル | 77 = extended、88 = main | H.264 の profile_idc では 77 が Main、88 が Extended (ffmpeg の `AV_PROFILE_H264_MAIN` は 77) |
| 2.9.1 mehd | BoxType = 'mehd' (0x6D766578) | 0x6D766578 は `mvex`。`mehd` は 0x6D656864 |
| 冒頭の「New Boxes」の一覧 | `edit`、`hmdh` | 表 1 では `edts`、`hmhd` |
| 2.8.8.8.7 adaf | Container: Key Info box ('adkm') | 表 2 では adkm の子。Key Info は `akey` の名前 |
| 2.5.2.1 elst | 「mdhd? box」 | 疑問符が残ったまま |
| 3.3 ilst | TagCount (UI32) の後に TAGRECORD | ffmpeg の書く ilst (iTunes 形式) に TagCount は無く、すぐ最初のタグの box が始まる |
| Annex C.2 のセグメントの box の並び | ftyp、[afra]、[abst]、moov、rtmp、[mdat] | rtmp は表 1、表 2 では stsd の中のサンプルエントリで、最上位の box ではない |
| 冒頭のライセンスの文 | Creative Commons Attribution Non-Commercial 3.0 | 続く URL は `by-nc-sa/3.0` で、名前と食い違う |

ilst の TAGRECORD は、iTunes 形式のタグの box (長さ、名前、中に `data` の box) と同じ並びです。ffmpeg は `data` の後に DataType 1 (文字列) と予約の 0 を書きます。

## ffmpeg の F4V の出力

`ffmpeg -f f4v` (libavformat/movenc.c) は、MP4 と同じ書き手で、次のところだけが変わります。

- ftyp の major_brand は `f4v `、minor_version は 0x200 (512)。主なブランドを互換ブランドの最初にもう一度書き、その後に `isom` `iso2` と、H.264 があれば `avc1` を書く。レベル 2 の `sample.f4v` の ftyp はこの形です。
- mdat の直前に、8 バイトの `free` を書く。mdat が大きくなったときに 64 ビットの size のヘッダに使う空きで、`sample.f4v` の 32 バイト目の free がこれです。
- 入れられる符号化方式は、`.mp3` (MP3)、`mp4a` (AAC)、`avc1` (H.264)、`VP6A`、`VP6F` だけ。
- MIME タイプは `application/f4v`。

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

`moov_first.f4v` の最後の `mdat` は size が 0 です。中身は 8 バイトのヘッダの直後から、ファイルの終わりまで続きます。
`large_mdat.f4v` の `mdat` は size が 1 で、type の後ろの 8 バイトが largesize です。ヘッダは 16 バイトになり、largesize はこの 16 バイトも含めた長さです。

size が 0 の mdat の後ろに box を書き足すと、その box も mdat の中身として読まれます。書き足す前に、size を実際の長さに入れ直します。

[テストデータ生成コード](https://github.com/yoya/IO_F4V/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_F4V/blob/master/tests/run.php)

## うんちく

- F4V と FLV: 仕様書の冒頭は、Flash の 2 つの入れ物を「H.264 と AAC のための F4V」と「Sorensen Spark や On2 VP6 などのための FLV」と分けています。F4V のサンプルエントリには VP6 の `VP6F` なども載っていますが、FLV のタグ (Annex E) は別の形式です。
- 1 つの文書に 2 つの形式: 仕様書は F4V と FLV の両方を 1 冊にまとめています。FLV は SWF とは逆にビッグエンディアンで、F4V も ISOBMFF なのでビッグエンディアンです。
- `.mp3`: MP3 のサンプルエントリは、3 文字の `mp3` の前に `.` (0x2E) を付けて 4 文字にしています。映像の `gif ` と `png ` は、後ろに空白 (0x20) を付けて 4 文字にしています。
- Flash Player の版: F4V を再生できるのは Flash Player 9 Update 3 (9,0,115,0) からで、キューポイント、暗号化、ヒント、HTTP ストリーミングと 40 余りの box は 10,1,53,64 で加わりました。
- ヒントの track と FLV: HTTP ストリーミングのヒントの track は、FLV のタグと同じ形のパケットを持ちます。FLV 互換のモードでは、パケットの後ろの Trailer に FLV の PreviousTagSize を入れ、mdat を FLV の一部と同じバイト列にできます。
- 登録されていないブランド: `f4v ` は MP4RA のブランドの登録簿 (2026 年 11 月 20 日の版) にありません。

## 仕様

- [Adobe Flash Video File Format Specification Version 10.1](https://veovera.org/docs/legacy/video-file-format-v10-1-spec.pdf) (F4V と FLV の仕様の写し)
- ISO/IEC 14496-12 ISO base media file format (F4V の仕様は 2008 年版を参照、有償)
- ISO/IEC 14496-15 (avcC などの、H.264 を ISOBMFF に入れる決まり、有償)
- 上の Adobe の仕様書のうち、表 1 と表 2 (box の木)、1.8 (符号化方式)、2.8.8 (暗号化の box)、2.11 (HTTP ストリーミングの box)、3 章 (メタデータ)、Annex C (HTTP ストリーミング)、Annex D (暗号化したサンプル) を使っています
- [FFmpeg libavformat/movenc.c](https://github.com/FFmpeg/FFmpeg/blob/master/libavformat/movenc.c) (`-f f4v` の ftyp、free、符号化方式の表)
- [FFmpeg libavcodec/defs.h](https://github.com/FFmpeg/FFmpeg/blob/master/libavcodec/defs.h) (H.264 のプロファイルの番号)
- [MP4RA の登録簿](https://mp4ra.org/) ([データ](https://github.com/mp4ra/mp4ra.github.io/tree/main/CSV)、2026 年 11 月 20 日の版)
- [RFC 2630](https://www.rfc-editor.org/rfc/rfc2630) 6.3 (暗号化したサンプルの詰め方)

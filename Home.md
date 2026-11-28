# 紹介

IO_F4V は、F4V (Flash Video のうち、ISOBMFF/MP4 形式のもの) の box 構造を扱う PHP ライブラリです。
`IO_F4V` は [IO_ISOBMFF](https://github.com/yoya/IO_ISOBMFF) の `IO_ISOBMFF` をそのまま継承したクラスで、box の解釈・書き出し・ダンプは IO_ISOBMFF が行います ([IO_ISOBMFF の Wiki](https://github.com/yoya/IO_ISOBMFF/wiki))。
このパッケージには、F4V 向けのサンプルツール `sample/f4vdump.php` が入っています。

ライセンスは MIT です。

# 概要

## インストール

yoya/io_f4v は Packagist に登録されていないので、Composer ではリポジトリを指定してから入れます。

```
% composer config repositories.io_f4v vcs https://github.com/yoya/IO_F4V
% composer require yoya/io_f4v
```

PHP 5.4 以降と、IO_Bit (`^4.0`)、IO_ISOBMFF (`^4.0`) が必要です。IO_ISOBMFF を通して [IO_ICC](https://github.com/yoya/IO_ICC) も使います。
composer を使わないときは、それぞれを clone して include_path に並べます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_ICC.git
% git clone https://github.com/yoya/IO_ISOBMFF.git
% git clone https://github.com/yoya/IO_F4V.git
% php -d include_path=.:IO_Bit:IO_ICC:IO_ISOBMFF:IO_F4V IO_F4V/sample/f4vdump.php -f input.f4v -t
```

## できること

すべて IO_ISOBMFF の機能です。

- box の木のダンプ (`f4vdump.php`。`-t` で type だけ、`-h` で 16 進ダンプ付き、`-r` で食い違いをエラーに、`-f -` で標準入力)
- PHP から `parse()`, `build()`, `getBoxesByTypes()` などを使う (`new IO_ISOBMFF()` を `new IO_F4V()` に替えれば同じ)

中身を解釈するのは ftyp、moov・trak・mdia、mvhd・tkhd・hdlr などです。サンプルテーブル (stbl) や F4V 独自の box は読まず、build では元のバイト列のまま書きます。
build は stco (チャンクの位置) を書き直さないので、mdat より前の box の大きさや box の順番を変えると、再生できなくなります。
ほかの制限は [README の「既知の制限」](https://github.com/yoya/IO_F4V#既知の制限) にあります。

# ページ一覧

| ページ | 内容 |
|---|---|
| [利用方](https://github.com/yoya/IO_F4V/wiki/Usage) | box の木の表示、長さとトラックの調べ方、moov と mdat の順番の確かめ方 |
| [F4V 形式](https://github.com/yoya/IO_F4V/wiki/Format) | F4V の構造の解説 (入門から実務まで、図付き) |

メソッドの一覧や設計は [IO_ISOBMFF の Wiki](https://github.com/yoya/IO_ISOBMFF/wiki) にあります (IO_F4V が足したメソッドは無い)。

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_ISOBMFF](https://github.com/yoya/IO_ISOBMFF/wiki) | IO_F4V は IO_ISOBMFF を継承する (依存)。メソッドの説明はこちら |
| [IO_FLV](https://github.com/yoya/IO_FLV/wiki) | 同じ Flash Video の、FLV 形式のほう |

ほかの動画の形式: [IO_HEVC](https://github.com/yoya/IO_HEVC/wiki), [IO_AV1](https://github.com/yoya/IO_AV1/wiki), [IO_VP6](https://github.com/yoya/IO_VP6/wiki), [IO_Matroska](https://github.com/yoya/IO_Matroska/wiki)。IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php -d include_path=.:../IO_Bit:../IO_ICC:../IO_ISOBMFF tests/run.php
```

IO_ISOBMFF・IO_Bit・IO_ICC は vendor/ (composer install) か include_path から読みます。
失敗すると終了コード 1 を返します。

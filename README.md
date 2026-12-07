
[torabo-tsuki LP](https://github.com/sekigon-gonnoc/torabo-tsuki-lp)用のZMKファームウェア（nemu-link / Dynamic Settings 対応）

## 書き込み

左トラボ + 右ハイレゾダイヤル構成の例:

* `torabo_tsuki_lp_left_central_nemu_link` … トラックボール側（left / BLE central）
* `torabo_tsuki_lp_right_peripheral_nemu_link` … ハイレゾダイヤル側（right / peripheral）
* `torabo_tsuki_lp_nemu_link_dongle_left_trackball` … nemu-link ドングル

`_central` がついている UF2 をトラックボール側へ、`_peripheral` を反対側へ書き込んでください。

## 鍵登録

1. Chrome / Edge で [nemu-link Studio](https://nemu-link-studio.pages.dev/) を開く
2. `nemu-link管理` で鍵と address を生成・backup
3. 左右キーボードとドングルを USB 接続し、3台を選んで鍵を書き込む

詳細は [nemu-link](https://github.com/sekigon-gonnoc/nemu-link) を参照してください。

## 編集

* キーマップは keymap-editor および ZMK Studio / nemu-link Studio で編集できます
* CPI やマクロ等の Dynamic Settings は nemu-link Studio から変更できます
* ハードウェア、入力経路、Dynamic Settings の snippet 構成は [snippets/README.md](snippets/README.md) を参照してください

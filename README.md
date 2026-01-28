[English](README.en.md)

# M5StickS3 ESP-IDF サンプル

M5StickS3向けのESP-IDF 5.4.2 + M5Unifiedサンプルプロジェクトです。

## 機能

- M5Unifiedを使用したLCD表示
- "Hello World!"をディスプレイに表示

## 必要環境

- ESP-IDF v5.4.2
- M5StickS3

## ビルド方法

```bash
# ESP-IDF環境を有効化
source ~/esp-idf/5.4.2/export.sh

# ターゲットを設定（初回のみ）
idf.py set-target esp32s3

# ビルド
idf.py build

# フラッシュ＆モニター
idf.py -p /dev/ttyACM0 flash monitor
```

## 依存ライブラリ

- [M5Unified](https://github.com/m5stack/M5Unified) v0.2.13
- [M5GFX](https://github.com/m5stack/M5GFX) v0.2.19

## ライセンス

このプロジェクトは [CC0 1.0 Universal](LICENSE) でライセンスされています。

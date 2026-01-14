# Tintiro2 - チンチロ

> ⚠️ **α版（アルファ版）** - このプラグインは現在開発中です。バグが存在する可能性があります。

日本の伝統的なサイコロ賭博ゲーム「チンチロ」のプラグインです。

---

## ⚠️ 前提プラグイン（必須）

**[EmeraldBank](https://github.com/henntekosennsi1-rgb/EmeraldBank)** が必要です！

Tintiro2はEmeraldBankの残高システムを使用してエメラルドを賭けます。
EmeraldBankがないと動作しません。

### インストール手順

1. [EmeraldBank](https://github.com/henntekosennsi1-rgb/EmeraldBank/releases) をダウンロード
2. [Tintiro2](https://github.com/henntekosennsi1-rgb/Tintiro2/releases) をダウンロード
3. 両方の.jarファイルを `plugins` フォルダに配置
4. サーバーを再起動

### EmeraldBankとは？

エメラルドを預け入れ・引き出しできる銀行プラグインです。

- プレイヤーは `/emerald deposit` でエメラルドを預ける
- Tintiro2はこの残高を使ってベット
- 勝ち負けは自動で残高に反映
- `/emerald withdraw` でいつでも引き出し可能

---

## ⚠️ α版について

- 機能が不完全な場合があります
- バグが存在する可能性があります
- 問題を発見した場合は [Discord](https://discord.gg/zYY55dzhjd) でご報告ください

## ダウンロード

[Releases](https://github.com/henntekosennsi1-rgb/Tintiro2/releases)

## 概要

3つのサイコロを振って役を作り、エメラルドを賭けて遊ぶゲームです。親と子に分かれて対戦します。

## 役一覧

| 役 | 説明 | 配当 |
|----|------|------|
| ピンゾロ (111) | 1のゾロ目 | 5倍 |
| ゾロ目 (222-666) | その他のゾロ目 | 3倍 |
| シゴロ (456) | 4-5-6の並び | 2倍 |
| 出目 | ペア＋数字 | 1倍（数字が得点） |
| ヒフミ (123) | 1-2-3の並び | -2倍（負け） |
| ションベン | 役なし | 自動負け |

## ゲームの流れ

1. プレイヤーが `/tintiro join` でロビーに参加
2. `/tintiro bet <金額>` でベット額を設定
3. 親が `/tintiro start` でゲーム開始
4. 順番に `/tintiro open` でサイコロを振る
5. 全員が振り終わったら自動で清算

## コマンド

| コマンド | 説明 |
|---------|------|
| `/tintiro join` | ロビー参加 |
| `/tintiro leave` | ロビー退出 |
| `/tintiro bet <額>` | ベット額設定 |
| `/tintiro start` | ゲーム開始（親になる） |
| `/tintiro open` | サイコロGUIを開く |
| `/tintiro setup spawn` | 退出スポーン設定 |
| `/tintiro setup lobby` | ロビー位置設定 |

エイリアス: `/ti`

## 設定
```yaml
# ションベン（役なし）確率（%）
shonben-probability-percent: 5
```

## 動作環境

- **[EmeraldBank](https://github.com/henntekosennsi1-rgb/EmeraldBank)（必須）**
- Spigot/Paper 1.21.x
- Java 17以上

## コミュニティ

**Discord:** https://discord.gg/zYY55dzhjd

## ライセンス

All Rights Reserved

# TK-001

ブラウザで動作するドラムマシン。単一 HTML ファイル、Web Audio API で音を合成（サンプル不要）、ビューポートに合わせて自動スケール。

## 基本の使い方

1. 画面内を一度クリック（Web Audio 有効化）
2. `Auto Play` で自動再生 / キーボードで手動演奏
3. パターンシーケンサーをクリックしてビートを組む

## コントロール

| 名称 | 説明 |
|---|---|
| Auto Play | 現在のパターンを自動再生 |
| Kick Preset | キックのプリセット（4/8 Beat, Rock, Dance, Funk, Shuffle, Double, Manual） |
| BPM | 40–240 |
| Swing | 0–75%（偶数ステップを遅らせる） |
| Metro | メトロノーム |
| Human | 音量・タイミングに微小なゆらぎ |

## パターンシーケンサー

16 ステップ × 16 音色のグリッド。セルをクリックして編集。

| 操作 | 動作 |
|---|---|
| Click | ON/OFF |
| Shift + Click | アクセント（強打） |
| Option + Click | フラム（前拍装飾） |
| `● Rec` | キーボード演奏を最寄ステップにクオンタイズ記録 |
| `Clear` | 現在のパターンをリセット |

## バンク（10 個保存可能）

現在編集中のパターンをバンク 1–0 に保存/呼び出し。localStorage に永続化。

| 操作 | ショートカット |
|---|---|
| バンク切替 | `Option + 1–0` |
| 現在のパターンを保存 | `Ctrl + S` / `Shift + Option + 1–0` |
| `↧ Export` | 現在のバンクを JSON ダウンロード |
| `↥ Import` | JSON を現在のバンクに読み込み |

エクスポート JSON にはパターン + BPM + Swing が含まれる。

## キーマップ

| キー | 音色 |
|---|---|
| `C V B N M` / `Space` | Kick |
| `D F G H` | Snare |
| `A S` | Closed HiHat |
| `Z X` | Open HiHat |
| `R T` | Tom |
| `I J K` | Floor Tom |
| `O P L` | Ride |
| `Q W` | Crash |
| `E` | Splash |
| `Y` | Conga |
| `U` | Cowbell |
| `1–0` | 装飾パーカッション（Clap / Rim / Shaker / Clave / Conga / Splash / Zap / Cowbell / Crash / Ride） |

演奏中に `Shift` 押下でアクセント、`Option` 押下でフラム。

## ショートカット

| キー | 動作 |
|---|---|
| `Ctrl + A` | Auto Play 切替 |
| `Ctrl + R` | Rec 切替 |
| `Ctrl + T` | Metro 切替 |
| `Ctrl + H` | Human 切替 |
| `Ctrl + S` | 現在のバンクに保存 |
| `Del` / `Backspace` | Clear |
| `Option + 1–0` | バンクをロード |
| `Shift + Option + 1–0` | バンクに保存 |

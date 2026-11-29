# mt5-1SecondChart

MetaTrader 5 用の 1 秒足ラインチャートのインジケーターです。
1 秒ごとに Ask と Bid を取得し、サブウィンドウに直近の値動きを線で表示します。チャート上には現在のローカル時刻も表示します。

A MetaTrader 5 indicator that samples Ask and Bid every second and plots them as lines in a separate window.

## 表示

| 線 | 色 |
|---|---|
| Ask | 金色（Goldenrod） |
| Bid | 灰色（Gray） |

- ティックがなくても 1 秒ごとに 1 点進むので、値動きの「止まっている時間」も見えます。
- 履歴は保存されないため、設定した時点から描画が始まります。

## パラメータ

| 名前 | 既定値 | 説明 |
|---|---|---|
| `Shift` | 300 | 表示する秒数（300 = 直近 5 分） |

## 導入方法

1. MT5 の「ファイル」→「データフォルダを開く」を選び、`MQL5/Indicators/` に `1SecondChart.mq5` を置きます。
2. MetaEditor で開いてコンパイルします（またはMT5を再起動）。
3. ナビゲーターの「指標」から、チャートにドラッグして設定します。

1 秒ごとの値を CSV に保存したい場合は [mt5-HistorySeconds](https://github.com/t5kit/mt5-HistorySeconds) を使ってください。

## ライセンス

[MIT](LICENSE)

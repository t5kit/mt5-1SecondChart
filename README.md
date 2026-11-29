# mt5-1SecondChart

A MetaTrader 5 one-second line chart indicator.
It samples Ask and Bid every second and plots recent movement as lines in a separate window. The current local time is shown on the chart.

## Display

| Line | Color |
|---|---|
| Ask | Gold (Goldenrod) |
| Bid | Gray |

- It advances one point per second even when there are no ticks, so periods with no price movement are visible.
- History is not stored, so drawing starts when the indicator is attached.

## Parameters

| Name | Default | Description |
|---|---|---|
| `Shift` | 300 | Number of seconds to display (300 = last 5 minutes) |

## Installation

1. In MT5, choose **File → Open Data Folder** and copy `1SecondChart.mq5` into `MQL5/Indicators/`.
2. Open it in MetaEditor and compile (or restart MT5).
3. Drag it onto a chart from **Navigator → Indicators**.

To save per-second prices to CSV, use [mt5-HistorySeconds](https://github.com/t5kit/mt5-HistorySeconds).

## License

[MIT](LICENSE)

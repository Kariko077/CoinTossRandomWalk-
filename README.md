# Coin toss random walk

A one-page simulator. One or more fair or biased coins are tossed together. Each head adds 1 and each tail subtracts 1. The chart shows the running total against the number of tosses.

Open `index.html` in a browser. Nothing to install.

## Controls

| Control | What it does |
| --- | --- |
| Tosses | How many tosses to run, from 1 to 20000. |
| Coins | How many coins are tossed together, from 1 to 12. Each coin is its own line. |
| Tosses/s | How many tosses happen each second, from 1 to 100000. |
| Head % | Chance of heads, from 0 to 100. Tails get the rest. |
| Per candle | How many tosses are grouped into one candlestick, from 1 to 20000. |
| Toss | Start a new walk with the current settings. |
| Skip | Finish the current walk immediately. |
| Candles / Line | Switch between a line chart and a candlestick chart. |

The speed, head chance, and candle size can be changed without starting over. A new toss count or coin count applies the next time you press **Toss**.

## Chart

The horizontal axis is the number of tosses, starting at 0. The vertical axis is the cumulative value, also starting at 0.

In the line chart, each coin has its own color. The legend shows that coin’s position. **Sum** is those positions added together. With one coin, that total is labeled **Position**.

In the candlestick chart, tosses are grouped by **Per candle**. A hollow green candle closed higher than it opened. A filled red candle closed lower. The thin line is the high and low of that group. With more than one coin, the candles show the sum of the coins.

# Zuckerberg 每生一个孩子，Meta 股价就涨？我查了数据

数据截至 2026-12-18。不构成投资建议。

三次生育后的一年，Meta 股价都涨了：+14%、+2%、+129%。听起来像规律，其实不是。

| 孩子 | 出生月份 | 当月月末 | 一年后 | 涨幅 |
|---|---|---|---|---|
| Max | 2015-11 | $104.24 | $118.42 | +14% |
| August | 2017-08 | $171.97 | $175.73 | +2% |
| Aurelia | 2023-03 | $211.94 | $485.58 | +129% |
| 随便挑一个月 | 163 个起点 | | | 中位数 +30% |

## 随便挑一个月会怎样？

我把 2012 年上市以来的每个月都当作起点算了一遍，共 163 个。随便挑一个月买，一年后上涨的有 130 个，占 80%，涨幅中位数是 +30%。

也就是说，三次里有两次还不如随便挑一个月。只有 Aurelia 那次明显更好，因为当时股价刚从 2022 年的暴跌中反弹。

## 我试着找一个「必赚窗口」

如果改成「生完只拿 2 个月」，结果好看得多：三次分别 +8%、+5%、+25%，全部高于随便挑两个月的中位数 +4%。

| 持有 | Max | August | Aurelia | 随便挑的中位数 |
|---|---|---|---|---|
| 1 个月 | +0% | -1% | +13% | +2% |
| 2 个月 | +8% | +5% | +25% | +4% |
| 3 个月 | +3% | +3% | +35% | +5% |
| 6 个月 | +14% | +4% | +42% | +14% |
| 12 个月 | +14% | +2% | +129% | +30% |
| 24 个月 | +70% | +8% | +172% | +68% |

但这是我把 1 到 42 个月的持有期都试了一遍才挑出来的。42 种里，三次都涨的有 32 种；三次都跑赢中位数的，只有 2 个月这一种。试得够多，总能碰到一个好看的。

还有一点：就算毫无规律，每次本来就有约八成机会涨，三次全涨的机会也有约 51%（0.8 × 0.8 × 0.8）。所以「三次都涨」本身说明不了什么。

## 为什么会这样

Meta 过去十几年大部分时间都在涨，所以几乎拿什么事件去对，都能对出「之后涨了」。三个样本也太少，不能拿来预测第四胎之后的股价。

## 分析师怎么看接下来一年

第三方汇总的 63 位分析师，一年目标价平均为 $841，最低 $685，最高 $1,050；12 月 18 日收盘价是 $712.46。下表是我能查到的部分机构，日期有新有旧，都来自二手报道，没有看到研报原文。

| 机构 | 分析师 | 评级 | 目标价 | 日期 |
|---|---|---|---|---|
| Evercore ISI | Mark Mahaney | 买入 | $870 | 2026-12-16 |
| Rosenblatt | — | 买入 | $900 | 2026-12-16 |
| Wells Fargo | Ken Gawrelski | 增持 | $900 | 2026-12-14 |
| JPMorgan | Doug Anmuth | 增持 | $775 | 2026-12-11 |
| Jefferies | Brent Thill | 买入 | $875 | 2026-12-10 |
| Citi | Ronald Josey | 买入 | $905 | 2026-12-09 |
| Stifel | — | 买入 | $765 | 2026-12-07 |
| Barclays | Ross Sandler | 买入 | $880 | 2026-12-03 |
| Bernstein | Mark Shmulik | 买入 | $850 | 2026-11-06 |
| Goldman Sachs | Eric Sheridan | 买入 | $860 | 2026-10-15 |
| Bank of America | Justin Post | 买入 | $810 | 2026-08-31 |

Meta 已宣布每股 A/B 类股派发 1 股 C 类股，A 股股价预计会像「1 拆 2」一样大致减半，发放日期未定。到时不能直接拿新股价和这里的数字比较。

## 数据与方法

月末收盘价，美元，未计股息。涨幅从出生当月月末算到 12 个月后的月末。各个起点的一年期互相重叠，所以八成这个比例只描述历史，不代表未来的概率。

- [prices.csv](https://iewgnimeel.github.io/zuckerberg-kids-meta-stock/prices.csv)
- [data.json](https://iewgnimeel.github.io/zuckerberg-kids-meta-stock/data.json)

- [股价：Yahoo Finance META 历史数据](https://finance.yahoo.com/quote/META/history)
- [Meta 2026 年第三季度财报（SEC）](https://www.sec.gov/Archives/edgar/data/0001326801/000162828026066700/meta-09302026xexhibit991.htm)
- [三个女儿的出生时间（Yahoo）](https://ca.news.yahoo.com/mark-zuckerberg-priscilla-chans-children-212036625.html)
- [宣布第四胎（KTVU）](https://www.ktvu.com/news/mark-zuckerberg-priscilla-chan-expecting-fourth-child)
- [分析师汇总（StockAnalysis）](https://stockanalysis.com/stocks/meta/forecast/)
- [各机构评级（TipRanks）](https://www.tipranks.com/stocks/meta/forecast)
- [Wells Fargo 目标价](https://wisevoter.com/world/us/2026/12/14/wells-fargo-cuts-meta-price-target)
- [JPMorgan 目标价](https://price-target.com/2026/12/11/180689/)
- [Rosenblatt 目标价](https://www.gurufocus.com/news/9259345/meta-reiterated-buy-by-rosenblatt-price-target-held-at-900)
- [Goldman Sachs 目标价](https://themarketperiodical.com/2026/10/15/goldman-sachs-lift-meta-stock/)

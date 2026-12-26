# A real chat, word for word

Two messages from one chat, with the skills installed, on Sunday, December 27, 2026. The simulation draws new
random numbers every run, so its numbers are close to the ones in `simulate-UHS.txt`, not the same.

## You: What should I watch today?

The U.S. market is closed until **Monday, December 28**, so this list is for that day. Prices are from Thursday's close, December 24.

On Thursday the S&P 500 rose 0.7% and the Nasdaq 100 rose 0.5%. The VIX, which shows how nervous the market is, was 14.8. Under 20 is calm.

I went through 510 charts. 80 had something going on. These three came out on top:

| Stock | Last price | Level to watch | Wrong below | Room to |
|---|---|---|---|---|
| **UHS** (Universal Health Services) | $198.05 | **$201.30** | $199.07 | $205.76 |
| **DPZ** (Domino's) | $378.61 | **$379.45** | $375.92 | $386.52 |
| **ANET** (Arista Networks) | $234.54 | **$236.23** | $231.92 | $244.85 |

Nothing happens until the price gets through the level to watch. "Wrong below" only counts after that, so it's fine that UHS is still under both. These levels are for Monday only, out by the close.

All three closed above their highest price of the last month, on a quiet day when they were busier than most stocks.

- **UHS:** I couldn't find a reason for Thursday's 1.3% rise. In the background, Congress [passed a health package](https://stockanalysis.com/news/congress-passes-health-package-price-transparency/) on December 20 with price-disclosure rules that cover hospital companies like UHS. UHS is also [selling a South Carolina hospital](https://www.wrdw.com/2026/11/24/uhs-confirms-deal-sell-aiken-regional-medical-centers-piedmont/) for about $500 million.
- **DPZ:** It's up 30% in three months. I couldn't find any news behind Thursday's 1.7% rise.
- **ANET:** It [jumped about 19%](https://247wallst.com/investing/2026/12/21/arista-networks-stock-just-had-its-best-week-since-2023-time-to-take-profits/) in the week ending December 18, during a rally in AI stocks and after a big bank added it to its focus list. The company itself announced nothing. It's the jumpiest of the three, normally moving 4.6% a day.

**Earnings:** none of them looks set to report before Tuesday. The dates I found are finance sites' estimates, not company announcements: ANET around [February 11](https://stockanalysis.com/stocks/anet/), DPZ around [February 22](https://unusualwhales.com/stock/DPZ/earnings) and UHS around [February 24](https://unusualwhales.com/stock/UHS/earnings).

The page with the charts, plus 12 more that came close: `morning-scan-2026-12-28.html`

Want me to run one of these 10,000 times to see how often it wins and what it loses when it doesn't?

This is research, not financial advice.

## You: Run this trade 10,000 times

I ran the first one from this morning's list, **UHS**: get in at $201.30, stop at $199.07, target $205.76, out by the end of the day. You didn't give an amount, so I used $1,000.

**It won 3,991 times out of 10,000.**

- **When it lost** (6,009 times), it lost $10.87 on average. The worst 1 in 100 lost $12.13 or more, and the single worst lost $14.37.
- **When it won,** it made $16.58 on average. Wins and losses together come to **9 cents a trade**.
- **100 in a row:** the middle result is $7. Nine times in 10 it lands between losing $227 and making $246. Expect about 7 losses in a row somewhere in there.
- **The stop got skipped 169 times.** The price jumped straight past it, and the trade lost more than planned.

**Put simply, it's about break-even.** It has to win 39.6% of the time to cover its losses, and it won 39.9%. You'd be wrong about 6 times in 10, and the bigger wins only just make up for it.

Some things to know:

- The trade only starts if UHS gets through $201.30. It closed Thursday at $198.05, so on Monday it may never start.
- The test gives every trade a full day to play out. If UHS crosses the level in the afternoon, there's less time to reach the target.
- I took the recent trend out on purpose, so a good run doesn't flatter the result. If the last 60 days carried on exactly the same, it would win 45.3% of the time, but nobody knows that it will.
- It can't see news coming.

The page, with a chart of the runs: `simulate-UHS.html`

Want me to run it again with a wider stop, on the same random draws, so you can compare the two fairly?

This is research, not financial advice.

# The Day Trader skill

**Turn Claude into the research desk Wall Street pays thousands of dollars for.** It's completely free,
and it's not just one skill. It's 11 of them, and every single one does a different job:

- **The morning scan.** Ask what to watch today and it goes through hundreds of charts, then comes back
  with the three that actually matter.
- **What politicians are buying.** Every stock members of Congress just reported buying, straight from
  the official House filings, with who, how much and when.
- **One trade, 10,000 times.** Before you risk a dollar, it plays your trade out 10,000 different ways
  and shows you how many times you'd have won and exactly how much you'd have lost.
- **And eight more:** read a chart, find out why a stock moved, check earnings, test a setup on years of
  real prices, size a trade, argue against it, practice with pretend money, and find the habit that
  costs you the most.

Free and MIT. No signup, no API key, nothing to pay for.

**It only does research and practice. It never places a trade, it never connects to your brokerage, and
it isn't financial advice.** Most people who day trade lose money. This is here so you can see the odds
before you risk anything.

## Install in 30 seconds

1. Open the **Claude desktop app** and choose **Code**. Under the message box, keep **Local** picked
   and choose a folder.
2. Paste this in and press Enter:

```
https://github.com/maverickmaltin/day-trader-skill
Install this skill, then confirm /morning-scan works.
```

Just the link and "install this skill" works too. Then start a new Code chat and ask
`What should I watch today?`

You need a paid Claude plan (Pro or higher), because the Code tab isn't on the Free plan. It has to
be **Code**: pasting the link into a normal chat doesn't install anything.

### What "install this skill" does

It puts the 11 skill folders in `~/.claude/skills/`, where Claude Code finds your skills in every
session. On a Mac, Linux, or Windows with Git Bash, that's one command, and it doesn't need Git:

```bash
mkdir -p ~/.claude/skills && cd ~/.claude/skills && curl -fsSL https://github.com/maverickmaltin/day-trader-skill/archive/refs/heads/main.tar.gz | tar -xz && cp -R day-trader-skill-main/skills/* . && rm -rf day-trader-skill-main && python3 morning-scan/trader.py check
```

It downloads this repo, copies the 11 skill folders across, deletes the download, and checks that all 11
are there and that the free price and filing data can be reached. A line that starts `READY` means it
worked.

Claude, if you're installing this for someone: first check whether `~/.claude/skills/` already has a
folder with one of the 11 names below that isn't from this pack, and ask before replacing it. Then run
that command, and tell them to type `/morning-scan` in a new Code chat, or `/reload-skills` in this one.

After that:

- **New skills show up in a new Code chat.** If typing `/morning` shows nothing, start one, or type
  `/reload-skills`.
- **Python 3 runs the tool.** Check with `python3 --version`. On a Mac, if it's missing, a box from
  Apple offers to install it for free. Click Install, wait, and try again.
- **To update**, run the same command again. Your pretend trades and your journal, saved in
  `~/.claude/day-trader/`, are left alone.
- **To remove it all**, say "remove the day trader skills", or run
  `rm -rf ~/.claude/skills/{morning-scan,politician-trades,simulate-trade,read-chart,why-moving,earnings-check,backtest,position-size,bear-case,paper-trade,trade-journal} ~/.claude/day-trader`.

## The 11 skills

| Command | What it does | Just say |
| --- | --- | --- |
| `/morning-scan` | Goes through 500+ charts (the S&P 500 and the Nasdaq 100) and comes back with three: what's happening, the level to watch, the price that proves it wrong, and the news. | "What should I watch today?" |
| `/politician-trades` | Every stock members of Congress just reported buying or selling, with who, the amount, both dates, the price since, and a link to each filing. | "What are politicians buying?" |
| `/simulate-trade` | Plays one trade out 10,000 times on the stock's own real price moves: how often it wins, what it loses, the worst cases, and what 100 in a row feels like. | "Run this trade 10,000 times" |
| `/read-chart` | Explains one chart like you're sitting next to it: the direction, the prices it keeps turning at, and what would change the picture. | "Read the NVDA chart" |
| `/why-moving` | Works out whether it's the company, the sector or the whole market, then finds the actual news, with links. | "Why is Tesla down today?" |
| `/earnings-check` | Finds the exact date, and shows how the stock really moved on its last eight reports against a normal day. | "When does Apple report?" |
| `/backtest` | Tests a setup on up to nine years of real prices, and tells you if it's luck, or if doing nothing would have beaten it. | "Do breakouts work on AMD?" |
| `/position-size` | How many shares, what you lose if the stop works, what you lose if it doesn't, and what ten losses in a row would do. | "How many shares?" |
| `/bear-case` | Argues against your trade with real sources, before you make it. | "Talk me out of it" |
| `/paper-trade` | Pretend money, real prices. It closes your trades at your stop or target, and scores you against just holding the S&P 500. | "Pretend I bought 10 shares of KO" |
| `/trade-journal` | Goes through your own past trades and finds the one habit that costs you the most. | "What's my worst habit?" |

See them work first: [three real runs](samples/).

## Your first 15 minutes

1. **Install it** (above). One minute.
2. **Ask what to watch.** In a new Code chat, type `What should I watch today?` It takes about half a
   minute to go through the charts.
3. **Test one.** Stay in the same chat and say `Run this trade 10,000 times`. Look at how much it loses
   when it loses, not only how often it wins.
4. **Look at what politicians reported.** `Show me every stock politicians just reported buying.`
5. **Practice.** `Paper trade the first one.` Come back in a week and ask how it's going.

## The fine print

**It's not financial advice.** It shows you what the numbers say. It doesn't know your situation, it
never tells you what to buy, and it never promises a profit.

**It can't trade.** There's no code in here that places an order, and nothing that connects to a
brokerage.

**Where the numbers come from.** Prices and headlines come from Yahoo Finance's public pages, which need
no account. They can be delayed, and once in a while they're wrong, so check the price with your broker
before you do anything. Politicians' trades come from the
[Clerk of the U.S. House](https://disclosures-clerk.house.gov/FinancialDisclosure).

**Older House reports take one extra step.** The House saved every report filed online up to September 22, 2026
so tools can't copy from it. You can still open and read them, so Claude does that and adds the trades to your list. It
happens when you ask about a person or go back a few months, and each report only takes once.

**The Senate takes one extra step.** The Senate's site doesn't let tools in. If Claude is connected to
your Chrome, you accept the site's agreement yourself, and Claude reads the reports from there. The House
comes in by itself.

**Politicians report late.** They have up to 45 days, and they report a range, not an exact amount. So
you're seeing what they just **reported**, not what they're buying this second. The law doesn't allow
these filings to be used for commercial purposes, other than by the news media.

**What the 10,000 runs are.** It cuts up the stock's own recent price moves, shuffles the pieces and plays
your trade on each version, with the recent trend taken out and a small cost added. If the stop and the
target were both touched in the same few minutes, it counts the loss. It can't see news, earnings, or a
crash worse than anything in those prices.

**The scan isn't a prediction.** It puts charts in order by volume, trend and how close they are to a
level. Run `/backtest` on the setups and it'll tell you honestly how they've done.

**Your things stay yours.** The tool runs on your own computer. Your pretend trades and journal are saved
in `~/.claude/day-trader/`. Anything you put in the chat goes to Claude, like any message.

**Not made by them.** This isn't affiliated with Yahoo, Congress, or any brokerage or company.

## For power users

- **As a plugin**, inside Claude Code:
  `/plugin marketplace add maverickmaltin/day-trader-skill`, then
  `/plugin install day-trader@day-trader-skill`. Plugin commands get a prefix: `/day-trader:morning-scan`.
- **For one project only:** copy the `skills/` folders into that project's `.claude/skills/`.
- **Your data somewhere else:** set `DAY_TRADER_HOME` to a folder.

The tool runs on plain Python 3.9 or newer with nothing else installed (on Windows, type `python`
instead of `python3`).

```bash
python3 skills/morning-scan/trader.py scan --out .                    # 500+ charts in, three out
python3 skills/morning-scan/trader.py scan --list NVDA,AMD,TSLA --swing   # your own list, for a few days
python3 skills/morning-scan/trader.py politicians --days 30 --out .   # every reported buy, with a page
python3 skills/morning-scan/trader.py politicians --ticker NVDA --days 180
python3 skills/morning-scan/trader.py simulate NVDA --entry 141 --stop 137.50 --target 148 --out .
python3 skills/morning-scan/trader.py chart NVDA --out .
python3 skills/morning-scan/trader.py news NVDA
python3 skills/morning-scan/trader.py earnings NVDA --dates 2026-08-26:after,2026-05-27:after
python3 skills/morning-scan/trader.py backtest AAPL,MSFT,KO --setup all --years 8
python3 skills/morning-scan/trader.py size --account 5000 --risk 1 --entry 141 --stop 137.50
python3 skills/morning-scan/trader.py paper open NVDA --shares 5 --stop 137 --target 152
python3 skills/morning-scan/trader.py journal import trades.csv
python3 skills/morning-scan/trader.py check
```

## License

MIT. Use it, change it, share it.

[![](https://i.imgur.com/E8Kj69Y.png)](https://tanmayvarshney-code.github.io/Strategy-Backesting/)

Backtesting.py
==============
[![Build Status](https://img.shields.io/github/actions/workflow/status/tanmayvarshney-code/Strategy-Backesting/ci.yml?branch=main&style=for-the-badge)](https://github.com/tanmayvarshney-code/Strategy-Backesting/actions)
[![Code Coverage](https://img.shields.io/codecov/c/gh/tanmayvarshney-code/Strategy-Backesting.svg?style=for-the-badge&label=Covr)](https://codecov.io/gh/tanmayvarshney-code/Strategy-Backesting)
[![Source lines of code](https://img.shields.io/endpoint?url=https%3A%2F%2Fghloc.vercel.app%2Fapi%2Ftanmayvarshney-code%2FStrategy-Backesting%2Fbadge?filter=.py%26format=human&style=for-the-badge&label=SLOC&color=skyblue)](https://ghloc.vercel.app/tanmayvarshney-code/Strategy-Backesting)
[![Backtesting on PyPI](https://img.shields.io/pypi/v/backtesting.svg?color=blue&style=for-the-badge)](https://pypi.org/project/backtesting)
[![PyPI downloads](https://img.shields.io/pypi/dd/backtesting.svg?style=for-the-badge&label=D/L&color=skyblue)](https://pypistats.org/packages/backtesting)
[![Total downloads](https://img.shields.io/pepy/dt/backtesting?style=for-the-badge&label=%E2%88%91&color=skyblue)](https://pypistats.org/packages/backtesting)
[![Stars](https://img.shields.io/github/stars/tanmayvarshney-code/Strategy-Backesting?color=silver&style=for-the-badge&label=%e2%ad%90)](https://github.com/tanmayvarshney-code/Strategy-Backesting)
[![GitHub Sponsors](https://img.shields.io/github/sponsors/tanmayvarshney-code?color=pink&style=for-the-badge&label=%E2%99%A5)](https://github.com/sponsors/tanmayvarshney-code)

Backtest trading strategies with Python.

This fork is maintained by [Tanmay Varshney](https://github.com/tanmayvarshney-code).

[**Project website**](https://tanmayvarshney-code.github.io/Strategy-Backesting/) + [Documentation] &nbsp;&nbsp;|&nbsp; [YouTube]

[Documentation]: https://tanmayvarshney-code.github.io/Strategy-Backesting/doc/backtesting/
[YouTube]: https://www.youtube.com/results?q=%22backtesting.py%22

Installation
------------

    $ pip install backtesting

Or if you prefer the bleeding edge:

    $ pip install git+https://github.com/tanmayvarshney-code/Strategy-Backesting


Usage
-----
```python
from backtesting import Backtest, Strategy
from backtesting.lib import crossover

from backtesting.test import SMA, GOOG


class SmaCross(Strategy):
    def init(self):
        price = self.data.Close
        self.ma1 = self.I(SMA, price, 10)
        self.ma2 = self.I(SMA, price, 20)

    def next(self):
        if crossover(self.ma1, self.ma2):
            self.buy()
        elif crossover(self.ma2, self.ma1):
            self.sell()


bt = Backtest(GOOG, SmaCross, commission=.002,
              exclusive_orders=True)
stats = bt.run()
bt.plot()
```

Results in:

```text
Start                     2004-08-19 00:00:00
End                       2013-03-01 00:00:00
Duration                   3116 days 00:00:00
Exposure Time [%]                       94.27
Equity Final [$]                     68935.12
Equity Peak [$]                      68991.22
Return [%]                             589.35
Buy & Hold Return [%]                  703.46
Return (Ann.) [%]                       25.42
Volatility (Ann.) [%]                   38.43
CAGR [%]                                16.80
Sharpe Ratio                             0.66
Sortino Ratio                            1.30
Calmar Ratio                             0.77
Alpha [%]                              450.62
Beta                                     0.02
Max. Drawdown [%]                      -33.08
Avg. Drawdown [%]                       -5.58
Max. Drawdown Duration      688 days 00:00:00
Avg. Drawdown Duration       41 days 00:00:00
# Trades                                   93
Win Rate [%]                            53.76
Best Trade [%]                          57.12
Worst Trade [%]                        -16.63
Avg. Trade [%]                           1.96
Max. Trade Duration         121 days 00:00:00
Avg. Trade Duration          32 days 00:00:00
Profit Factor                            2.13
Expectancy [%]                           6.91
SQN                                      1.78
Kelly Criterion                        0.6134
_strategy              SmaCross(n1=10, n2=20)
_equity_curve                          Equ...
_trades                       Size  EntryB...
dtype: object
```
[![plot of trading simulation](https://i.imgur.com/xRFNHfg.png)](https://tanmayvarshney-code.github.io/Strategy-Backesting/#example)

Find more usage examples in the [documentation].


Features
--------
* Simple, [well-documented API](https://tanmayvarshney-code.github.io/Strategy-Backesting/doc/backtesting/backtesting.html)
* Blazing fast execution
* Built-in [optimizer](https://tanmayvarshney-code.github.io/Strategy-Backesting/doc/examples/Quick%20Start%20User%20Guide.html#Optimization)
  based on [SAMBO](https://sambo-optimization.github.io)
* [Library of composable base strategies](https://tanmayvarshney-code.github.io/Strategy-Backesting/doc/examples/Strategies%20Library.html)
  and related utilities
* Indicator-library-agnostic (BYO)
* Supports _any_ financial instrument with OHLC(V) candlestick data
* [Detailed trade results](https://tanmayvarshney-code.github.io/Strategy-Backesting/doc/examples/Quick%20Start%20User%20Guide.html#Trade-data)
  provided as simple Series/DataFrame objects
* [Interactive visualizations](https://tanmayvarshney-code.github.io/Strategy-Backesting/#example)

![xkcd.com/1570](https://imgs.xkcd.com/comics/engineer_syllogism.png)


Bugs
----
Before reporting bugs or posting to the
[discussion board](https://github.com/tanmayvarshney-code/Strategy-Backesting/discussions),
please read [contributing guidelines](CONTRIBUTING.md), particularly the section
about crafting useful bug reports and ```` ``` ````-fencing your code.
The maintainers thank you!


Alternatives
------------
See [alternatives.md] for a list of alternative Python
backtesting frameworks and related packages.

[alternatives.md]: https://github.com/tanmayvarshney-code/Strategy-Backesting/blob/main/doc/alternatives.md

Market Regime Detection with Hidden Markov Models
A quantitative finance project that teaches a statistical model to recognise
what "mood" the stock market is in — and adjusts exposure accordingly.

Every trader knows the market feels different at different times. Sometimes
everything goes up steadily and buying dips feels obvious. Sometimes the
market is choppy and directionless. Sometimes it's in freefall and nothing
works. These aren't just vibes — they're statistically distinct environments
with measurably different return distributions, volatility levels, and
momentum characteristics.
This project uses a Hidden Markov Model (HMM) to detect those
environments automatically from price data alone, then uses that signal to
decide how much of the S&P 500 to hold on any given day.

The model identified three regimes:
Bull - Positive returns, low volatility, trend is up - 100% long
Sideways - Choppy, mean-reverting, unclear direction - 50% long
Bear - Negative returns, high volatility, selling pressure - 0% (cash)

How the model actually works ?
In this we assume that the market at any time has more than one hidden states, we use
metrics like returns, volatility, momentum as signals to understand the underlying state.

The model is trained on 14 years of SPY data (2005–2019) and then tested
on data it has never seen (2019–2025), covering COVID, the 2022 rate shock,
and the subsequent bull run.

![Regime Bands](01_regime_bands.png)

The coloured bands show which regime the model detected on each day.
Green = Bull, yellow = Sideways, red = Bear.


![Equity Curve](02_equity_curve.png)
The blue line is the regime-switching strategy. The red line is simply
holding SPY the whole time (buy and hold). The bottom panel shows drawdowns
— how far each strategy fell from its previous peak at any point.
The most important thing to see: during 2008–2009, the market (red)
fell roughly 55% from peak to trough. The strategy (blue) barely moved.
Because the model detected a Bear regime, it stepped to the side and held
cash while the market was cut in half.
The trade-off is visible in the recovery years (2012–2019): the red line
climbs faster than blue because the strategy is only 50% invested on
Sideways days, giving up some of the upside. By 2019, the market had
returned more in total — but it took a stomach-churning ride to get there.
Out-of-sample (dashed lines, right of the dotted boundary):
the strategy continues to hold up well through COVID and the 2022 drawdown,
with the blue line staying consistently above the red during the volatile
periods and recovering faster after them.

![Transition Matrix](03_transition_matrix.png)

This shows how likely the model thinks each regime is to persist from one day to the next
High diagonal values tell you the model found genuine regimes, not random noise. If the values were closer to 0.5, the model would be switching randomly and the signal would be meaningless.

![Regime Persistence](04_regime_persistence.png)

Across the full 20 year history,
The rarity of Bear days is actually why the strategy's annual return (7.96%)
is lower than buy-and-hold (10.60%) — it's spending the majority of its time
at 50% exposure during Sideways periods, which are the market's default mode
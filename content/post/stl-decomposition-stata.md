---
title: "STL decomposition using Stata"
date: 2026-11-25T20:40:40+01:00
draft: true
tags: ["statistics", "stata"]
categories: ["2026"]
---

I was working with Mathematica on some time series with billions of observations
which I stored in a single Parquet file so that I don’t have to wade through all
the individual CSV files one by one. MMA shocked on `DateListPlot`ìng a single
variable comprised of about 2 billions values.[^1] So I switched to Stata to
perform my macro-analysis.

I was basically aiming at separating the general trend from the day-night
cycles, which is what [STL decomposition][1] is for to my understanding.
Unfortunately, there's no STL decomposition available in Stata, and the only
recommendation I found with my Googling fu was to rely on the Python
integration, which is available since Stata 16. Please forgive me, but I’ve only
ever used Stata up to version 15, and I don't really want to use Python for that
very specific purpose even if I'm now on Stata 19.

I came up with a result that looks more or less like something and is, at the
very least, open to interpretation using a gross approximation: no LOESS, no
adaptive linear interpolation, nothing fancy and just moving averages all along.
In a nutshell, let's assume `value` is the variable that stores my measurements
while `time` is the `tsset`ed date variable, with a `delta(60000)`. Here is the
code:

```stata
tssmooth ma trend = value, window(720 1 720)
gen detrended = value - trend
gen minuteday = hh(time)*60 + mm(time)
gen day_idx = floor(dofc(time))
sort minuteday day_idx
by minuteday: gen diurnal = (detrended[_n-3] + detrended[_n-2] + detrended[_n-1] + detrended + detrended[_n+1] + detrended[_n+2] + detrended[_n+3]) / 7
tsset time, delta(60000)
gen remainder = value - trend - diurnal
```

Surely there's a more elegant way to do this. While it's easy to compute the
trend as a 24-hour moving average, I choose to use a 7-day centered moving
average of the detrended values for each specific minute of the day to capture
the diurnal cycle. This means I average the exact same time of day across a
rolling 7-day window with the hope of taking into account a slowly evolving
daily seasonal pattern. Not sure whether this is the right thing to do in my
case, but the result looks okay at first sight. Contrary to STL, moving average
is more sensitive to extremal values or sharp variations.

{{< figure src="/img/2026-11-29-20-28-50.png" >}}

After that, I came across a possible alternative to classical STL decomposition
using `ucm`, thanks to the [Stata list][3]. However, the seasonal component is
limited to 52 epochs, so I downsampled the series to 30 minutes instead.

```stata
gen double time_30m = floor(time / 1800000) * 1800000
format time_30m %tc
collapse (mean) value, by(time_30m)
tsset time_30m, delta(1800000)
tsfill
quietly ucm x, model(lltrend) seasonal(48)
predict trend, trend smethod(smooth)
predict seasonal, seasonal smethod(smooth)
predict remainder, residuals smethod(smooth)
```

Plotting the different components is done as follows:

```stata
```

{{% music %}}Sixth June • *Fear of Money*{{% /music %}}

[^1]: With a sampling rate of 1 minute, I have about 1440 observations per day,
    with a RAM footprint of about 8 bytes for the timestamp stored as 64-bit
    datetime, and additional 8 bytes per measurement variables. Using 64-bit
    standard precision, which I assume MMA relies on, I'm in the order of 92 KB
    for 7 floats and a 64-bit timestamp, for a single day. I have 4,084,598
    observations in total, which means about 245 MB in RAM. The Parquet file
    loads fine, single-day analysis (plot + cross-correlation and the like) as
    well, but I didn’t have the patience to wait for MMA to display a
    `DateListPlot`. On the contrary, plotting the full time series with Stata
    was instant.

[1]: https://en.wikipedia.org/wiki/Decomposition_of_time_series
[2]: /pub/nottem.csv
[3]: https://www.statalist.org/forums/forum/general-stata-discussion/general/1724586-timeseries-classical-decomposition-into-trend-seasonal-and-residual-components

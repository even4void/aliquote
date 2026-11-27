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

I’ve come up with a result that looks more or less like something and is, at the
very least, open to interpretation using a gross approximation: no LOESS, no
adaptive linear interpolation, nothing fancy and just moving averages all along.
In a nutshell, let's assume `value` is the variable that stores my measurements
while `time` is the `tsset`ed date variable, with a `delta(60000)`. Here is the
code:

```stata
tssmooth ma trend = value, window(720 1 719)
gen detrended = value - trend
gen minuteday = hh(time)*60 + mm(time)
gen day_idx = floor(dofc(time))
sort minuteday day_idx
by minuteday: gen diurnal = (detrended[_n-3] + detrended[_n-2] + detrended[_n-1] + detrended + detrended[_n+1] + detrended[_n+2] + detrended[_n+3]) / 7
tsset time, delta(60000)
gen remainder = value - trend - diurnal

```

While it's easy to compute the trend as a 24-hour moving average, I choose to
use a 7-day centered moving average of the detrended values for each specific
minute of the day to capture the diurnal cycle.

Let's consider the [nottem][2] dataset used in R `stats::stl`, for which the
command `plot(stl(nottem, s.window = 7, t.window = 50, t.jump = 1))` produces
the following decomposition into trend, seasonal, and remainder:

{{< figure src="/img/2026-11-26-13-17-23.png" >}}

Average air temperatures at Nottingham Castle were collected each month between
1920 and 1939 (240 observations in total). Here's a solution using `ucm` which I
found by browsing [Stata list][3]:

```stata
import delimited https://aliquote.org/pub/nottem.csv
drop v1
gen time = tm(1920m1) + _n - 1
gen month = month(dofm(time))
format time %tm
tsset time
quietly ucm x, model(llevel) seasonal(12)
predict trend, trend smethod(smooth)
predict seasonal, seasonal smethod(smooth)
predict remainder, residuals smethod(smooth)
```

Plotting the different components is done as follows:

```stata
tsline x, title("") xtitle("") ytitle("Raw data") xlabel(,nolabels) name(g1, replace)
tsline trend, title("") xtitle("") ytitle("Trend") xlabel(,nolabels) name(g2, replace)
tsline seasonal, title("") xtitle("") ytitle("Seasonal") xlabel(,nolabels) name(g3, replace)
tsline remainder, title("") xtitle("") ytitle("Remainder") xlabel(,format(%tmCY)) name(g4, replace)
graph combine g1 g2 g3 g4, cols(1) ysize(8)
```

Compare to this simpler version where we do not use a LOESS smoother but rather
a moving average via `tssmooth` and the same parameters for the smoothing window
(seasonal = 7 lags; trend = 50 lags; forget about the linear interpolation.

```stata
keep x-month
tssmooth ma trend = x, window(6 1 5)
gen detrended = x - trend
bysort month: egen seasonal = mean(detrended)
gen remainder = x - trend - seasonal
```

This, however, performs poorly which might be explained by the use of a moving
average

```stata
keep x-month
gen trend = 0
gen seasonal = 0
gen detrended = .
gen deseasonalized = .

forvalues inner = 1/6 {
    replace detrended = x - trend
    replace seasonal = .

    forvalues m = 1/12 {
        tempvar s_m
        quietly lowess detrended time if month == `m', bwidth(0.6) generate(`s_m') nograph
        quietly replace seasonal = `s_m' if month == `m'
        drop `s_m'
    }

    tempvar ma1 ma2 ma3 lowpass
    tssmooth ma `ma1' = seasonal, window(6 1 5)
    tssmooth ma `ma2' = `ma1', window(5 1 6)
    tssmooth ma `ma3' = `ma2', window(1 1 1)
    quietly lowess `ma3' time, bwidth(0.1) generate(`lowpass') nograph
    replace seasonal = seasonal - `lowpass'
    drop `ma1' `ma2' `ma3' `lowpass'

    replace deseasonalized = x - seasonal
    tempvar tr_new
    quietly lowess deseasonalized time, bwidth(0.1) generate(`tr_new') nograph
    replace trend = `tr_new'
    drop `tr_new'
}

gen remainder = x - trend - seasonal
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

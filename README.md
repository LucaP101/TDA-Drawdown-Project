# TDA Drawdown Project

It's 2006. You're 27, eating dinner at Gio's Italian Restaurant after another long Thursday at work. As a plumber, you make a comfortable paycheck, and while finishing your meal, you start thinking about retirement. You desire to be financially secure and live without worrying about money, so after doing some research, you invest most of your savings into the S&P 500 and other index funds, because everyone says they're safe. Month after month, you watch your account grow and feel confident you're on the right path. Then, in early 2007, news of rising mortgage defaults and trouble in the housing market began to spread, but experts insist everything will be fine. By October, the market starts to slide. Every day you open your account and see thousands of dollars disappear. Panic sets in, but you remember what your books and broker told you which was to stay invested. So you hold. By late November 2008, the S&P 500 was down about half from its peak. You sit there wondering, what if there was a way to see the drawdown coming? What would the best way to do that be? Is it any better than readily accessible measures?

In this project, I tested whether a Topological Data Analysis signal could flag financial drawdowns, using Wasserstein distance to measure the distance between the persistence diagrams of two adjacent 20 day windows, that value being the signal, and alerts fired when the signal was greater than a threshold of the rolling mean plus 2 standard deviations. I ran the test on data that spans from January 3rd, 2005 to October 30th, 2026, where drawdowns are defined as a pullback of at least 10% from the previous peak to the trough in the S&P 500 (^GSPC). Additionally, I assessed it against S&P 500 20 day Volatility, questioning if TDA shows any variation in evaluation results from volatility, because it is more complex and computationally heavier, so a signal that is harder to compute only earns its place if it does better. 

Both signals were scored with the same alert rules on two measures, which are lead time, the number of days between the start of each drawdown and the first alert, and false alert days + false alert episodes, the alerts that fire outside any drawdown, and the 30 days leading up to it. Across 10 drawdowns (the two 2018 drawdowns are counted as one event) , TDA had 8 detections, while volatility had 7 detections. TDA’s median lead time was 1 day after, and the same goes for volatility. TDA with 220  versus volatility with 166 false alert days throughout the test, as well as 25 versus 11 False alert episodes. So detection and timing were similar, but TDA had more false alerts.

Topology is a branch of mathematics that studies the properties of shapes that remain unchanged under continuous deformation, like stretching, bending, and twisting. Topological Data Analysis applies Algebraic Topology theories and methodology to high dimensional datasets, asking if there is an underlying geometric shape to the data rather than looking at individual data points themselves, like traditional data analysis that boils data down into a handful of numbers and metrics. TDA was popularized in the Data Science field in the late 2000’s, with the development of Mapper Algorithm and persistent homology, and it is now frontier research in Data Science.

My code adapted from Rai et al. (2024) [1] but is not around the same thesis. In their paper, they apply TDA to pointing out Extreme Events such as the 2008 financial crisis and the COVID-19 crash, and report the Wasserstein distance rising during those crashes, not evaluating lead time. They use TDA to look at multiple different data streams, four major indices per continent, other than just the S&P 500 to tell if and when an Extreme Event happens, and mark them. In my project, I test if a similar signal can alert before said drawdown starts, with lead time, using a makeup of the S&P 500 with 9  sector ETFs, rather than analyzing them to flag if they were an Extreme Event or not. I score its timing against volatility. Their threshold is μ+4σ, while the one I use is μ+2σ on a rolling 504 day lookback.

## TDA Signal Pipeline
![Pipeline](/Figures/Pipeline_.png)
#### Fig. 1: TDA Signal generation pipeline

Let’s dive into how I produced my results for the TDA signal, going through each step of my pipeline. I started by pulling daily adjusted closing prices from Yahoo Finance, for nine S&P 500 sector ETFs (XLK, XLV, XLF, XLY, XLI, XLP, XLE, XLU and XLB), plus the S&P 500 index itself, to use volatility as the benchmark, covering 3 January 2005 to 30 October 2026. I split this into an in-sample period (2005–2013), which includes the 2008 GFC and the 2011 selloff, and an out-of-sample period (January 2014 to October 2026). Drawdown starts are marked at the first close 10% below the previous peak, and I applied the rule by hand. I then turned the raw close price data into log returns, which add up over time and are standard in finance. I then turn the log returns into a numpy array, moving into a for loop, creating 20 day windows for my log return data, where I compare two windows for each step of the loop. This means there is 40 days of data for each step. With the windows, I feed them into the Euclidean Distance Matrix algorithm. This creates a 9 dimensional point cloud, one dimension per sector ETF, which is fed into vietoris rips, with 20 points representing the window size.  The distance matrix looks at Pairwise Euclidean Distance at each day, which is a list of 9 numbers, one return per ETF, and the window gives a 20x20 table of day to day distances. This measures how far, or close, they are relative to each other.

![Point Cloud + Distance MAtrix](/Figures/point_cloud_distance_matrix.png)
#### Fig. 2: Distance Matrix visual 

The Vietoris-Rips method turns the distance matrix into a picture of the cloud’s shape. It does this by choosing a distance threshold, epsilon (ε), and connecting every pair of days that are closer together than ε. When three days are all connected to each other, they form a triangle, and larger groups fill in the same way. At ε=0 every day is its own isolated point. As ε increases, more connections form. 

One kind of features are tracked: Clusters, which are groups of days that are connected to each other. I check persistence by tracking at which epsilon value a point is born, and dies, which then can be visualized with the Persistence diagram. These diagrams are what I compare from window to window in the next step.

![Vietoris Rips](/Figures/vietoris_rips.gif){fig-align="center"}
#### Fig. 3 GIF of Vietoris-Rips point cloud as e increases

The Persistence diagram is a way to interpret what vietoris rips spits out. This helps so you are able to visualize the birth and death of each type of homology group (H_0: Connected components…) in the windows of log returns that I put through the Vietoris Rips filtration.

![Persistence Diagrams visual](/Figures/){fig-align="center"} <--- NEEED THIS!!!!! 
#### Fig. 4: Persistence Diagrams visual

Now, to quantify how market topology shifts over time, I use the Wasserstein Distance. This measures how much you'd have to move the points on one diagram, to turn it into the other, and how much it costs to do so. Every day there is a Wasserstein Distance Value, which is my signal. 

I now get into the feature creation for the volatility comparison. I try to keep everything as constant as possible to the TDA signal. That means the window size (w=20) and the dates are the same. It is simple, I turn S&P 500 close prices into log returns, and then take a rolling standard deviation (σ), with the same 20 day window size as the TDA signal for the rolling window size. Lastly, I make sure to only use the dates that my TDA signal has in it, cutting out only that time period. This gives us a volatility signal.  I also make a volatility change signal that is just looking at day x and how it changed from w (w=20) days ago.

To identify these crashes and when a signal may detect them, I create a threshold with the formula coming out to;  µ+ 2 ∗σ. I do this by setting a lookback window of 504 days (minimum 252 days at the start), and I calculate a rolling standard deviation and mean. I then calculate the values with the formula and I make a variable for the alerts, when the signal is greater then the threshold.

After the two signals I'm analyzing are established, and a way to identify when these signals alert towards a crash, I created an evaluation function to give me a report of each signal and how well they flag drawdowns. For an event, I have a crash catch net of 30 days, meaning if an alert is made 30 days leading up to an event, that counts as detection. For the evaluation I look at alert days, but I also look at episodes, that is one cluster of alarm days counted as a single warning, where alarms with 5 or fewer quiet trading days between them are treated as part of the same episode. The episodes are counted using a function that is run over the alerts to check if and how many there are.The function checks if the signal makes an alert/s around anyone known crash event dates, in the crash net window (30 days before + dates of the actual crash). It then measures how early or late it was, and counts how many alerts went off when nothing was actually happening.

Moving into comparison of the TDA signal to volatility, this is done by utilizing Spearman correlation.The Spearman correlation measures how two things move in the same order, without caring about the actual numerical values of the data. If my TDA signal is directly correlated to volatility it will be a positive 1, meaning if one goes up the other does, and vice versa.

![Main Plots](/Figures/plots.png){fig-align="center"}
#### Fig. 5: Graph 1 - S&P 500 (^GSPC) vs. Wasserstein Distance Values, Threshold, Events plotted. Graph 2 - S&P 500 20 Day Rolling Volatility, Threshold, Events plotted.

Graph #1 (Top) plots the Wasserstein Distance values against the S&P 500, with the Threshold Values, and events as highlighted portions. The events have a lighter highlight before them, showing the 30 day crash catch net. 

In Graph #2 (Bottom), it holds the 20 day rolling volatility of the S&P 500, with the Threshold values, and also with the events. I believe these visually give a good representation of how the market moves, compared to when the signals move. Though, to truly analyze the results, we have to look at the Evaluation table results.

![Eval Tables](/Figures/Eval_table.png){fig-align="center"}
#### Fig. 6: Evaluation Results Table for IS and OOS

This provides accurate, numerical values to show the results of each signal, and how well they did compared to each other. For the in-sample events, each feature had similar results, though, volatility missed the second part of 2008 GFC was the biggest standout.

Moving down to out-of-sample results, the biggest standout, as mentioned before, was the jump in false alerts for TDA from in-sample to out of sample. After 2020, for the 2022 bear market, TDA was late by 133 days, while volatility was late by 72, which is a big difference. Again, for the April 2025 selloff, TDA was late by 22 days, while volatility was only late by 1 day. 

Now, the biggest question, is TDA just a fancy way to produce the same results as volatility? To answer this question, I use the Spearman Correlation to show the relation between the Wasserstein Distance Values compared to the rolling volatility.

![Spearman results](/Figures/Searman-Fig7.png){fig-align="center"}
#### Fig. 7: Spearman correlation results

As stated before, for the spearmen Correlation, the closer the number is to 1, the stronger the relationship between the two are. Meaning, as the value approaches 0.5, a moderate positive monotonic relationship between two variables. Both TDA Vs. Volatility and TDA vs. Volatility Change approaches 0.5, meaning there is a moderate positive relationship between the two. 

So detection and timing were similar, but TDA had more false alerts.

![Combined numbers](/Figures/Combined_table.png){fig-align="center"}
#### Fig. 8: Combined Totals table

## Discussion

As I begin to wrap up this write-up, I want to restate what was found. The most significant thing that was found, in my eyes, was the relation between volatility and TDA in the efforts of trying to alert around when drawdowns started, though even with this solid evidence. These starts were marked by a 10% drop from the previous high. The biggest evidence of this relation was the Spearman correlation showing a moderate positive relation between them, and the analysis that I did with the evaluation numbers. I don’t understand why TDA and volatility behave alike.

I want to also point out some specific limitations that I have identified. One limitation was only looking at one market and the S&P 500 volatility benchmark, where other markets and assets could have helped with alerting each drawdown, so it would be wise to test it. As well as not testing why TDA has a positive relation with volatility, and finishing the project without it, which could help pinpoint and answer why. Additionally, I did not analyze the betti numbers, though using them may have added or negatively impacted the results, which would be interesting to test. Lastly, In this project, I picked 10 events that were based on a rule. So, I should use raw data, not specifically  hand picked, to run the system on and evaluate the differences. 

## Conclusion

Upon final reflection, TDA detected many of the drawdowns, but usually only after they began or right as they began. Plus, as seen when analyzing the measures, TDA is moderately correlated to volatility. This leaves the last question: Is TDA worth the computation (Not timed) that comes with it? In this system and within the context, TDA did not beat volatility.  TDA detected 8/10 drawdowns and volatility detected 7/10, and both had a median lead of 1 day after the start, but TDA had more false alerts (220 days across 25 episodes, vs 166 days across) . Though, there are other ways, which should be explored, that TDA can help flag drawdowns. So, in this test, TDA did not beat volatility. Other uses may still be worth exploring, but as a drawdown alert here, volatility did the job with fewer false alerts.

## References

[1] A. Rai, B. N. Sharma, S. R. Luwang, Md. Nurujjaman, and S. Majhi, “Identifying Extreme Events in the Stock Market: A Topological Data Analysis,” 25 May 2024, arXiv:2405.16052v1

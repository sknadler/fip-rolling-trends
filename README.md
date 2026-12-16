# A Look at Rolling In-Season Trends for Fielding Independent Pitching

This project was inspired by my previous project ["Predicting MLB Pitcher Stamina using Game-Level Stuff Data"](https://github.com/sknadler/mlb-pitcher-stamina), in which I modeled the number of pitches thrown in a game based on in-game changes in a pitcher's delivery. Through that project, I concluded that one possible way to improve a pitcher's in-game stamina is to face as many batters as possible while minimizing basepath traffic. This becomes a little difficult to determine what is caused directly by the pitcher when isolating them from the rest of a team's defense, as common metrics including **Earned Run Average** (ERA) factor in the behaviors and actions of the fielders. However, related metrics can be used to measure pitcher behavior over the course of the season, including **Fielding Independent Pitching** (FIP). FIP only considers what a pitcher can control and is calculated using a pitcher's running counts of the four true at-bat outcomes:

$$
FIP = \frac{13\times HR + 3\times(BB+HBP)-2\times K}{IP} + FIP\text{ constant}
$$

Above, $HR$ counts the number of home runs a pitcher has allowed, $BB$ the number of walks (bases on balls), $HBP$ the number of hit-by-pitches, and $K$ the number of strikeouts recorded. This top term is divided by $IP$, the number of innings pitched (in thirds of an inning). A constant term is added to scale FIP values between pitchers across the league and have it comparable to other metrics including ERA. Last season, [FanGraphs](https://www.fangraphs.com/tools/guts) reported a FIP constant of 3.10; this value is in its fourth year of decline, showing a sign that pitchers typically are becoming more difficult to hit off.

This project considers two questions related to the underlying trends a pitcher may exhibit over the course of the season in terms of FIP:

- What kinds of trends to pitchers exhibit over the course of the season?
- What is the best rolling window and model to fit these trends? That is, how many pitchers ago provides enough information about the pitcher's underlying trends in a shorter portion of their season?

Several conclusions can be made about a pitcher's season behavior, backed by several statistical tests. Among these tests are the complementary **Augmented Dickey-Fuller** and **Kwiatkowski-Phillips-Schmidt-Shin** tests - used to solidify claims about hot streaks and slumps a pitcher will inevitably encounter as the season progresses, generating rolling windows of varying sizes - used to support the claim that said streaks are temporary and do not always accurately reflect who the pitcher is on the mound, and Ljung-Box tests - used to back up the idea that even when the pitcher's isolated behavior is the main focus of the trends that fielding-dependent plays still frequently occur.

From here, I would like to use the results in the attached RMarkdown file to serve as the backend for a FIP trends dashboard, focusing on qualified pitchers for a given season. This dashboard would allow for pitching staffs and analytics departments to visualize the trends their pitchers may be experiencing over the course of a season and contain the functionality of displaying any of the types of charts I generated alongside statistical test results and translations of the results into the "baseball vernacular." Should I create such a dashboard application, all of the relevant Shiny files would appear in this folder.

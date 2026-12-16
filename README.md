# A Look at Rolling In-Season Trends for Fielding Independent Pitching

This project was inspired by my previous project ["Predicting MLB Pitcher Stamina using Game-Level Stuff Data"](https://github.com/sknadler/mlb-pitcher-stamina), in which I modeled the number of pitches thrown in a game based on in-game changes in a pitcher's delivery. Through that project, I concluded that one possible way to improve a pitcher's in-game stamina is to face as many batters as possible while minimizing basepath traffic. This becomes a little difficult to determine what is caused directly by the pitcher when isolating them from the rest of a team's defense, as common metrics including **Earned Run Average** (ERA) factor in the behaviors and actions of the fielders. However, related metrics can be used to measure pitcher behavior over the course of the season, including **Fielding Independent Pitching** (FIP). FIP only considers what a pitcher can control and is calculated using a pitcher's running counts of the four true at-bat outcomes:

$$
FIP = \frac{13\times HR + 3\times(BB+HBP)-2\times K}{IP} + FIP\text{ constant}
$$

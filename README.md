# Premier League Result Predictions
## General Set-up
In this project, I use a Poisson Regression model to predict the result of Premier League matches. For each team i, we learn $\lambda_{H,i}$ and $\lambda_{A,i}$, so that we can model home and away goals for each team as $H_i \sim Po(\lambda_{H,i})$ and $A_i \sim Po(\lambda_{A,i})$ respectively. To predict the result of Team x against Team y, we then calculate the probabilities of the three possible outcomes and select the highest one as the result:
```math
p_{home\_win} = P(H_x > A_y)= \sum_{h=1}^{\infty}\sum_{a=0}^{h-1}P(H_x=h)P(A_y=a)
```
```math
p_{draw} = P(H_x = A_y) = \sum_{h=0}^{\infty} P(H_x=h)P(A_y=h)
```
```math
p_{away\_win} = P(H_x < A_y) = \sum_{a=1}^{\infty}\sum_{h=0}^{a-1}P(H_x=h)P(A_y=a)
```
We also predict i-j as the score where $$(i,j) = \underset{b,c \geq 0}{\arg\max}\; P(H_x=b)P(A_y=c)$$.

On the validation set we achieved 60% accuracy and 11% accuracy on winner prediction and score prediction respectively. On the test set we achieved 47% accuracy and 11% accuracy.

## Modelling decisions
After some EDA, it looked as if the home goals and away goals each had mean $\approx$ variance on a team-by-team basis, and the number of goals formed a right-skewed distribution. This suggested that Poisson regression may be a useful model here. Some teams had very little data, having only been in the Premier League for one or two seasons. This led to overfitting so to combat this teams with less than 2 seasons worth of data were collated into one pooled team. Also, as recent data is more useful in predicting a team's performance to different types of time-based weighted were applied. First, when calculating the rolling averages an exponentially weighted moving average was calculated meaning matches closer to the match date has more impact on the average. Secondly, when training the poisson regressors sample weighting was applied to each data point, with exponentially decreasing weight as we move away from the final game of the 2022/23 season. The halflives of the weightings are selected as hyperparameters. 

The features used were: Goals_ewm, HTGoals_ewm, Shots_ewm, SoT_ewm, Wins_ewm, Draws_ewm, Goals_ewm_Opp, HTGoals_ewm_Opp, Shots_ewm_Opp, SoT_ewm_Opp, Wins_ewm_Opp, Draws_ewm_Opp
The actual opponent for each data point is unknown, we just collect the statistics from their previous games. 

Effort was made to prevent data leakage by not taking any averages across the whole training dataset, not including the current match when calculating the rolling average and keeping the validation/testing data separate.

## Assumptions made + justification
1) Assumption that for any two teams x and y, $H_x \perp A_y$. This allows the probability computations above to be greatly simplified, although is quite a large (and generally untrue) assumption to make, as there are many things which could oocur during the match which influence both home goals and away goals (e.g red cards, injuries etc.)
2) Assumption that all the teams in the pooled team will behave similarly, as so can be represented with the same distribution. This is not too strong an assumptionas they are likely all to be newly promoted teams who have not spent much time in the top flight, and so their home and away goals will follow similar distributions.
3) Assumption that each match is independent given the features. This is a standard assumption for a Poisson regression, and although there are likely some factors influencing datapoints which aren't captured by the features (e.g fatigue, games in Europe) this is still a reasonable assumption
4) Assumption that each distribution is independent of the opponent. A team will have the same lambda for home goals no matter who the opposition for an upcoming game is. This simplifies the model, but is fairly unrealistic.

## Potential improvements to the model
1) Use a better way of filling NAs which appear when calculating the rolling averages for the first match each team plays. At the moment, we fill in 0 which would represent very bad form despite this not necessarily being the case. It would be better to get the season before my data starts and use average from there, or for when newly promoted teams appear later on, we could use the average from another promoted team season before. (important to only use data from before the game to prevent data leakage). 
2) Trim down the training dataset, as early data has virtually no bearing on the model due to the weighting (and probably shouldn't as it's not really relevant).
3) Removing the first assumption and calculating the probabilities using the joint distribution instead.

The test accuracy achieved beat the basic benchmarks but was still not great, and much lower than the accuracy achieved on the validation set. Of course, this would naturally be higher but even before hyperparameter tuning I was achieving ~52% accuracy. Some potential reasons for this poorer performance could be:

1) There was far more draws in 24/25 (30%) compared to 23/24 (21%), and Poisson regression is generally quite bad at predicting draws. It might be worth looking at a confusion matrix to see where the errors were made
2) Potentially 2024/25 was just a more unpredictable season / there were more upsets or unexpected results
3) Being trained on recent data is extremely important for these predictions. Since we used 2023/24 for validation, then model wasn't trained on this season and so might be slighly more inaccurate on 2024/25. It might've been better to include 2023/24 in the training set and use expanding window cross validation instead (since this is time-dependent data). 
4) Home advantage is on a downward trend https://www.skysports.com/football/news/13371530/mohamed-salahs-brilliance-fast-breaks-on-the-rise-the-end-of-the-big-six-premier-league-trends-of-the-season, may have a small impact on the home goals distribution. 

## Future ideas to expand on this project
1) Create a league table based on my results and compare to the actual one. How accurate is the model over a whole season? Are there any teams being favoured?
2) See if there are any interesting proxies for how unpredictable a season is and how hard it is to predict games. Some seasons are likely to be a lot less predictable than others. Could see if there is a way to measure whether a game would be considered an upset, taking into account recent form? 

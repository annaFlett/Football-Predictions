# Premier League Result Predictions
# General Set-up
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
We also predict i-j as the score where $(i,j) = \underset{b,c \geq 0}{\arg\max}\; P(H_x=b)P(A_y=c)$.

# Modelling decisions
After some EDA, it looked as if the home goals and away goals each had mean $\approx$ variance on a team-by-team basis, and the number of goals formed a right-skewed distribution. This suggested that Poisson regression may be a useful model here. Some teams had very little data, having only been in the Premier League for one or two seasons. This lead to overfitting so to combat this teams with less than 2 seasons worth of data were collated into one pooled team. Also, as recent data is more useful in predicting a team's performance to different types of time-based weighted were applied. First, when calculating the rolling averages an exponentially weighted moving average was calculated meaning matches closer to the match date has more impact on the average. Secondly, when training the poisson regressors sample weighting was applied to each data point, with exponentially decreasing weight as we move away from the final game of the 2022/23 season. The halflives of the weightings are selected as hyperparameters. 

The features used were: Goals_ewm, HTGoals_ewm, Shots_ewm, SoT_ewm, Wins_ewm, Draws_ewm, Goals_ewm_Opp, HTGoals_ewm_Opp, Shots_ewm_Opp, SoT_ewm_Opp, Wins_ewm_Opp, Draws_ewm_Opp
The actual opponent for each data point is unknown, we just collect the statistics from their previous games. 

Effort was made to prevent data leakage by not taking any averages across the whole training dataset, not including the current match when calculating the rolling average and keeping the validation/testing data separate.

# Assumptions made + justification
1) Assumption that for any two teams x and y, $H_x \perp A_y$. This allows the probability computations above to be greatly simplified, although is quite a large (and generally untrue) assumption to make, as the number of goals score will heavily depend on the team you are playing against
2) Assumption that all the teams in the pooled team will behave similarly, as so can be represented with the same distribution. This is not too strong an assumptionas they are likely all to be newly promoted teams who have not spent much time in the top flight, and so their home and away goals will follow similar distributions.
3) Assumption that each match is independent given the features. This is needed for use to use a Poisson regression, and although there are likely some factors influencing datapoints which aren't captured by the features (e.g fatigue, games in Europe) this is still a reasonable assumption

# Potential improvements to the model
Potential improvments:
1) A better way of filling NAs. At the moment, it just puts in 0 which would represent very bad form. The Nas occur the first time the team appears in the data, as the rolling averages have nothing to go off. Potentially, get the season before my data starts and use average from there? For newly promoted teams later on, would be good to use the average from another promoted team season before => want to only use data from before the game to prevent data leakage. 
2) Trim down training dataset, as early data has virtually on bearing on the model due to the weighting (and probably shouldn't as it's not really relevant). 


potential reasons for poor performance on 2024/25 compared to the validation set and things to look into that may improve it

-> Obvs tuned on validation set, but even before hyperparamets tuning was getting around 51/52% accuraccy

-> Was far more draws in 24/25 (30%) compared to 23/24 (21%) [maybe do confusion matrix to see where the errors were made]

-> Potentially a more unpredictable season? more upsets? 
-> cross validation instead, as time is importnant

-> Home advantange is on a downward trend https://www.skysports.com/football/news/13371530/mohamed-salahs-brilliance-fast-breaks-on-the-rise-the-end-of-the-big-six-premier-league-trends-of-the-season 
potentially an impact?

Work that I could do in the future:
1) Would be interesting to create a league table based on my results and compare to the actual one. Any teams particuarly favoured / unfavoured
2) Could probably use less data to train, given the weighting the 2000/01 data is going to be effectively useless. Might be interesting to see how little you can use to still get this accuracy
3) Could find a better way of filling the NAs, and see if that improves the model. Currently, I jsut set it to 0, but this gives the impression the team just has horrible form. It would be better to fill with an average of the league / newly promoted teams (using only previous data of course to prevent leakage)
4) See if there are any interesting proxies for how unpredictable a season is. a way to measure upsets? 

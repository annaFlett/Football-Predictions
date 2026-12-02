# Premier League Result Predictions

In this project, I use a Poisson Regression model to predict the result of Premier League matches. For each team, we learn $\lambda_{H,i}$ and $\lambda_{A,i}$, so that we can model home and away goals for each team as $H_i \sim Po(\lambda_{H,i})$ and $A_i \sim Po(\lambda_{A,i})$ respectively. To predict the result of Team x against Team y, we then calcuate the probabilities of the three possible outcomes and select the highest one as the result:
$$p_{home\_win} = P(H_x > A_y)= \sum_{h=1}^{\infty}\sum_{a=0}^{h-1}P(H_x=h)P(A_y=a)$$
$$p_{draw} = P(H_x = A_y) = \sum_{h=0}^{\infty} P(H_x=h)P(A_y=h)$$
$$p_{away\_win} = P(H_x < A_y) = \sum_{a=1}^{\infty}\sum_{h=0}^{a-1}P(H_x=h)P(A_y=a)$$
This is making the (fairly large) assumption that for any two teams x and y, $H_x \perp A_y$, as a way to simplify the computation. We also predict i-j as the score where $(i,j) = \underset{b,c \geq 0}{\arg\max}\; P(H_x=b)P(A_y=c)$.

To create a better model and prevent overfitting, teams with less than 2 seasons worth of data are collated into one "Pooled Team". It's probably fair to assume the teams in this category will all behave fairly similarly, as they are likely all to be newly promoted teams who have not spent much time in the top flight, and so their home and away goals will follow similar distributions.

The models are trained on data from the 2000/01 season up to the 2022/23 season, validation on the 2023/24 season and tested on the 2024/45 season. 

When training the poisson regression, a weighting function is used for each sample which exponentially decreases in the number of days away from the last match of 2022/23. The rolling averages are also calculated using an exponentially weighted moving average to give more importance to more recent matches. 

Potential improvments:
1) A better way of filling NAs. At the moment, it just puts in 0 which would represent very bad form. The Nas occur the first time the team appears in the data, as the rolling averages have nothing to go off. Potentially, get the season before my data starts and use average from there? For newly promoted teams later on, would be good to use the average from another promoted team season before => want to only use data from before the game to prevent data leakage. 
2) Trim down training dataset, as early data has virtually on bearing on the model due to the weighting (and probably shouldn't as it's not really relevant). 


potential reasons for poor performance on 2024/25 compared to the validation set 

-> Obvs tuned on validation set, but even before hyperparamets tuning was getting around 51/52% accuraccy

-> Was far more draws in 24/25 (30%) compared to 23/24 (21%) [maybe do confusion matrix to see where the errors were made]

-> Potentially a more unpredictable season? more upsets? 

-> Home advantange is on a downward trend https://www.skysports.com/football/news/13371530/mohamed-salahs-brilliance-fast-breaks-on-the-rise-the-end-of-the-big-six-premier-league-trends-of-the-season 
potentially an impact?

Work that I could do in the future:
1) Would be interesting to create a league table based on my results and compare to the actual one. Any teams particuarly favoured / unfavoured
2) Could probably use less data to train, given the weighting the 2000/01 data is going to be effectively useless. Might be interesting to see how little you can use to still get this accuracy
3) Could find a better way of filling the NAs, and see if that improves the model. Currently, I jsut set it to 0, but this gives the impression the team just has horrible form. It would be better to fill with an average of the league / newly promoted teams (using only previous data of course to prevent leakage)
4) See if there are any interesting proxies for how unpredictable a season is. a way to measure upsets? 
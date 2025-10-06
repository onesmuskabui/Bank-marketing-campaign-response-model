# Bank-marketing-campaign-response-model
This project analyzes the Bank Marketing Dataset (UCI Machine Learning Repository) to understand factors that influence whether a client subscribes to a term deposit after a marketing campaign. Using logistic regression,the goal was to identify the strongest predictors of subscription and optimize decision-making through threshold tuning.

## Key Objectives
1) Build logistic regression model to predict client subscription rate.
2) Evaluate model performance using accuracy, precision, recall, F1-score,and PR curves.
3) Interpret significant predictors through odds ratios.
4) Provide actionable recommendations for marketing strategy.

## Model evaluation
1) At the default threshold of 0.5 the model is good at identifying subscribers but still missing many positives.
2) At the optimized threshold of 0.22, recall nearly doubled, balanced accuracy improved, though precision decreased.
3) Trade-off: Lower thresholds help capture more true positives but increase false positives.

## Key finding
1) Previous subscribers are 9.5x more likely to subscribe again.
2) March, September, October, June, and December are high-response months; January is the weakest.
3) Clients with loans or defaults are less likely to subscribe.
4) Higher education (especially tertiary) strongly increases likelihood of subscription.
5) Each additional 5 minutes on a call increases subscription odds by 12%.

## Future work
~Handling class imbalance
~Experiment with more advanced models


   
   

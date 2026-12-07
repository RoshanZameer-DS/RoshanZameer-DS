# Hi, I'm Roshan Zameer 👋

Data scientist with 14 years in aviation planning and procurement. I build end-to-end data science projects in Python: clean the data, test the model honestly against a baseline, price the decision it supports, and ship it as a small app.

**Portfolio:** <https://roshanzameer-ds.github.io/>

## Projects

| Project | What it does | Highlights |
|---|---|---|
| [Rider Growth Experiments](https://github.com/RoshanZameer-DS/rider-growth-experiments) | Causal methods graded against a known truth in a simulated rider-city world | Difference-in-differences recovers the planted effect (interval right 95% of the time, naive methods 0 to 14%); CUPED, power and clustering; [live app](https://rider-growth-experiments.streamlit.app/) |
| [Rider Incentive Uplift Engine](https://github.com/RoshanZameer-DS/rider-incentive-uplift) | Uplift analysis of a real randomised e-mail test (64,000 customers) | Average effect real (+7.7 points of visits), targeting not proven, and the README says why; [live app](https://rider-incentive-uplift.streamlit.app/) |
| [Customer Retention Decision](https://github.com/RoshanZameer-DS/customer-retention-decision) | Churn propensity priced against offer cost, with A/B test sizing | Value-based rule beats contacting everyone under stated assumptions; group audit; [live app](https://customer-retention-decision.streamlit.app/) |
| [UK Payment Behaviour](https://github.com/RoshanZameer-DS/uk-payment-behaviour) | Forecasts when large UK companies pay suppliers; wait or take cash now | Tested on filings the model never saw; the fancy model barely beats "same as last time"; [live app](https://uk-payment-behaviour.streamlit.app/) |
| [Aviation Engine Predictive Maintenance](https://github.com/RoshanZameer-DS/aviation-engine-predictive-maintenance) | Remaining-life forecasts on NASA engine data plus a priced pull-or-fly rule | Saves 51 to 62% cost vs the best fixed schedule; uncertainty bands reported as too narrow; [live planner](https://aviation-engine-planner.streamlit.app/) |
| [Bike Sharing Demand Prediction](https://github.com/RoshanZameer-DS/bike-sharing-demand-prediction) | Predicts hourly bike rentals from time, calendar and weather | Random Forest R² 0.94 (0.88 on a time-ordered split); [live demo](https://huggingface.co/spaces/Roshanz/Bike_Sharing) |
| [Energy Consumption Forecast](https://github.com/RoshanZameer-DS/energy-consumption-forecast) | Hourly electricity load for PJM West, 2002-2018 | Benchmarked against a seasonal-average baseline; found the calendar explains the load |
| [Bankruptcy Prevention](https://github.com/RoshanZameer-DS/bankruptcy-prevention) | Scores company bankruptcy risk from six qualitative factors | De-duplicated cross-validation; [live demo](https://huggingface.co/spaces/Roshanz/Bankruptcy_Prevention) |
| [Diabetes Prediction App](https://github.com/RoshanZameer-DS/diabetes-prediction-app) | Logistic-regression risk estimate with a Streamlit UI | Leak-free preprocessing; honest recall reporting |
| [ML Course Assignments](https://github.com/RoshanZameer-DS/ml-course-assignments) | 19 assignments from statistics to RNNs | Regression, trees, boosting, PCA, clustering, ARIMA, Keras, NLP |

## Tools

**Python** · pandas · NumPy · scikit-learn · XGBoost · LightGBM · statsmodels · Keras · Streamlit · Docker · Jupyter · Git

## How I work

- Compare against a simple baseline before trusting a model.
- Check for leakage (duplicate rows, random splits on time series) before reporting a score.
- Write tests for pipelines and apps, and put real numbers and limitations in every README.
- Report the bad news too: when a model or a targeting rule does not beat the simple option, the README says so.

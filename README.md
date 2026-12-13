# Brent crude oil market volatility forecasting
Forecasting volatility in the Brent crude oil market using an EGARCH model in order to capture asymmetry effects of price shocks.

## Project overview
Brent crude oil is used to price roughly two thirds of all internationally traded crude oil. It is one of the most (if not the most) important international market benchmarks. Over the past years, major geopolitical tensions and changes in the supply and demand have triggered extreme price swings in the crude oil market. Unanticipated volatility directly impacts hedging costs, Value-at-Risk, and capital allocation, so it is crucial for traders to have accurate information about the expected volatility of the market, as this translates into potential risk and allows them to hedge their positions accordingly.

## The data
The data for this project was obtained through the Federal Reserve Economic Data's publicly available datasets (managed by the research division of the Federal Reserve Bank of St. Louis). It is a univariate time series for the price per barrel of Brent crude in USD. Observations are provided for every trading day of the year, and this specific analysis was developed with the data from `1987-05-20` to `2026-11-04`. The [specific dataset used for building this model](data/DCOILBRENTEU.csv) can be found in the project's folder. The full dataset is periodically updated and can be accessed [here](https://fred.stlouisfed.org/series/DCOILBRENTEU).

## Project development
This section explains the process of data preprocessing, model selection, and hyperparameter tuning, as well as some insights into the main findings during the process of exploration of the data.

### Data preprocessing
The dataset in question was made up of 10,295 observations, 1,173 of which were missing values. In order to address this issue, a process of linear imputation was utilized in order to fill the missing values in the time series. Given that data had to be scaled later assuming that the year has 252 trading days, it was decided not to drop any rows so as to not violate this assumption. Furthermore, other techniques such as LOCF were discarded because they would imply assuming the same observation for two or sometimes more consecutive periods, and that would entail assuming absolutely no variation in price in a market that is inherently volatile.

In order for the model to produce more accurate results, it was fit using the scaled log returns of the prices rather than the raw prices. Thus, all the values were transformed as follows:

$$r_t = 100 \times \ln\left(\frac{P_t}{P_{t-1}}\right)$$

Performing this transformation ensures:
- stationarity
	- One of the assumptions of the model.
- Time additivity
	- Greatly simplifying the complexity of the algorithm.
- Scaling
	- Given that Python can sometimes produce rounding errors when performing operations with small decimals, multiplying times 100 ensures this does not alter the calculations.

Having done the transformation, the returns and their distribution were examined. They were found to cluster around zero as a mean, but the distribution had extremely fat tails.

### Model selection and hyperparameter tuning
The original approach to this project consisted on developing a hybrid ARIMA-EGARCH model in order to forecast both the expected average returns and the expected volatility of the market associated to the forecast horizon. The ARIMA model was explored first, and, while the stepwise fit approach suggested that the best model would be an AR(2), the results were not really useful. By examining the ACF and PACF of the data, it was found that both the AR and MA components were not particularly strong, and, given that the data was already stationary, there was no need for differencing. Furthermore, given that ARIMA predicts the expected mean of the series into the forecast horizon and the scaled log returns were had a mean of zero over the entirety of the time series, the model defaults to predicting zero at all steps in the future. This result can be seen in Figure 1 below. Thus, this original idea was discarded in favor of simply modelling volatility.

![ARMA forecast](images/arma_forecast.png)
*Figure 1: ARMA forecast against test data*

Regarding the EGARCH portion of the model, the optimal set of parameters were found through a grid search, fitting the model both to symmetric and skewed distributions in order to ensure the best results possible. Additionally, while the literature suggests that EGARCH models are better for capturing asymmetric shocks in crude oil markets, the model was tested against other members of the family of ARCH (GARCH, which does not capture asymmetric shocks and GJR-GARCH, which captures asymmetric shocks but differently) models to corroborate if this was indeed the most accurate way to forecast volatility in the market.

## Value-at-Risk back testing
As one of the approaches to model validation, Value-at-Risk (VaR) backtesting at 95% and 99% was used, with the idea being to gauge whether the model was overpredicting or underpredicting risk in order to assess whether the forecasts are more conservative or more aggressive.

At 95% with an expected breach rate of 5%, the actual breach rate was of 2.73%. Alternatively, at 99% with an expected breach rate of 1%, the actual breach rate was 0%. Consequently, it is clear that the model is on the more conservative side, as it slightly overestimates risk, leading to the lower-than-expected observed breach rate. While this could be interpreted as the model not being as efficient as it could be, this slight overestimation of risk in turn means that all forecasts have a small safety buffer built in. Nonetheless, it unequivocally entails that, while the results are useful, there is room for improvement.

## how to explore this repository
The full process of setting up and validating the model, as well as market forecasts can be found in the Jupyter notebook included in this repository.

_**Analysis:**_ View the full analysis in the [Jupyter notebook](brent_forecasting.ipynb)

_**Reproduction:**_ Run `pip install -r requirements.txt` in the console to set up the virtual environment for this project.

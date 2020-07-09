### Summary

In this approach I have used my Bayesian based uncertainty prediction model on COVID-19 cases of Victoria, Australia. Further details of the model can be found at [Advanced Real-Time Bayesian Prediction Modeling of COVID-19 cases. ](https://github.com/https-seyhan/COVID-19/wiki/Real-time-COVID-19-Infection-Prediction-of-Australian-NSW-population-using-Bayesian-Approach-and-Improved-Poisson-Likelihood-Function).

The Python code implementation of the model is also [[here]](https://github.com/https-seyhan/COVID-19/blob/add-license-1/Victoria_covid19_prediction_BayesianApproach.py)

For almost three weeks, there has been significant jumpy in COVID-19 in Victoria and in other states in lesser extend. This suggests an second wave of COVID-19 pandemic.

Most COVID-19 models underestimate the RO figures in their predictions. For example, U.S government's [Centers for Disease Control and Prevention](https://www.cdc.gov/) data showed that the actual COVID-19 cases are vastly underestimated. And actual number undetected COVID-19 cases could be 10 times higher than detected corona virus cases [according to the data released in the U.S](https://www.nytimes.com/2020/06/27/health/coronavirus-antibodies-asymptomatic.html).

In addition, current COVID-19 prediction models underestimate the future COVID-19 cases due to not incorporating the undetected COVID-19 carriers in the community (This issue, in Artificial Intelligence jargon, is called "Omitted Variable Bias"). The model I developed resolves this issue by estimating the unobserved COVID-19 cases using Bayesian and auxiliary variables. Details of the Real-Time Advanced Bayesian approach can be found at [https://github.com/https-seyhan/COVID-19/wiki/Real-time-COVID-19-Infection-Prediction-of-Australian-NSW-population-using-Bayesian-Approach-and-Improved-Poisson-Likelihood-Function](https://github.com/https-seyhan/COVID-19/wiki/Real-time-COVID-19-Infection-Prediction-of-Australian-NSW-population-using-Bayesian-Approach-and-Improved-Poisson-Likelihood-Function)

In the lights of current spike in Victorian state's COVID-19 cases, I applied above model in order to predict the R0 (R nought) cases of Victoria from the Beginning of March to date.

### Application of Advanced Bayesian R0 prediction Model to State of Victoria COVID-19 Data

Below real-time and 14 days moving average graph shows sharp incline in COVID-19 cases since mid June.

![Victoria Real-Time Covid-19 Cases](https://github.com/https-seyhan/COVID-19/blob/add-license-1/COVID19_Victoria.png)

The graph shows that there is tremendous jumpy in Victorian state's COVID-19 cases, way above it's previous peak. This is definitely the second wave.

### Real-Time R0 prediction using Advanced Bayesian Approach

The results of R0 predictions of my Advanced Real-time Bayesian models is plotted below.

![R0 Predictions overtime](https://github.com/https-seyhan/COVID-19/blob/add-license-1/R0%20COVID19_Victoria_cases.png)
In above graph, the R0 values were below one, until the beginning of May. However, at the beginning of May, the advanced Bayesian R0 model predicts that R0 figures were greater than one for consecutive days. This shows that there were already increased infection rate in the state of Victoria. The this models predicted R0 numbers at the beginning of May is shown in below table.

![May R0 Predicted Values](https://github.com/https-seyhan/COVID-19/blob/add-license-1/jumpinMay.png)

This means that before and after the Victorian state's restrictions were relaxed, there were high rate of undetected COVID-19 cases in the community at the beginning of May and the virus was spreading at the constant rate. I believe that the model(s) used by Victorian government did fail to detect the spike at the beginning of May and therefore Victorian' government felt confident that the COVID-19 spread was under control in the state.



Had the Victorian government seen this improved real-time Bayesian COVID-19 prediction model, it would observe the peak in May and not relax the restrictions. Possibly the second wave would be prevented.

This enhanced Bayesian model predicts that in the last 5 days average infection rate is 2.4. Daily predicted RO figures are shown in the below table. The table shows that there is slight increase in daily R0 values.However, R0 numbers are quite high indicating stopping the rate of spread of COVID-19 is difficult.
![Last Five Day's R0 values](https://github.com/https-seyhan/COVID-19/blob/add-license-1/R0_last5days.png)


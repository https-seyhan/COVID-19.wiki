### [Seyhan Yildiz](https://www.linkedin.com/in/seyhan-yildiz-b3835521/) 
## Summary

Our aim in this exercise is to develop COVID-19 [Basic reproduction number](https://en.wikipedia.org/wiki/Basic_reproduction_number#Notes) estimation model that is accurate and has high explanatory value.
Especially, we would like to build models that predicts COVID-19 reproduction numbers in early stages of the pandemic.

We used the model [ Estimating COVID-19's $R_t$ in Real-Time](https://github.com/k-sys/covid-19/blob/master/Realtime%20R0.ipynb) as our base and benefited greatly of their work. We would like to thank them for their work.

Our proposed model informs the pandemic 8 days earlier making our model better in terms of efficiency, predictability and explanatory value.

### Data 
We used [Australian NSW State's Daily COVID-19 infection](https://data.nsw.gov.au/data/dataset/aefcde60-3b0c-4bc0-9af1-6fe652944ec2/resource/21304414-1ff1-4243-a5d2-f52778048b29/download/covid-19-cases-by-notification-date-and-postcode-local-health-district-and-local-government-area.csv) Australian NSW State's Daily COVID-19 infection and [worldwide daily reported COVID-19 cases data](https://covid.ourworldindata.org/data/owid-covid-data.csv). Both datasets are updated daily. So, we are able observe our COVID-19 Basic reproduction number estimations daily.

### Model
We use the Bayesian approach mentioned in  [ Estimating COVID-19's $R_t$ in Real-Time](https://github.com/k-sys/covid-19/blob/master/Realtime%20R0.ipynb).

But we changed the Poisson [Likelihood function](https://en.wikipedia.org/wiki/Likelihood_function) by introducing undetected and asymptomatic cases into the model. As a result, our approach improved the accuracy of COVD-19 reproduction estimation, especially at early stages of the pandemic.

Our advanced Bayesian model was implemented in Python programing language.The model in Python programing language is [https://github.com/https-seyhan/COVID-19/blob/master/Advanced_covid19_Bayesian_prediction.py](https://github.com/https-seyhan/COVID-19/blob/master/Advanced_covid19_Bayesian_prediction.py)

### Keywords
COVID-19, R0, Bayesian, Poisson, Likelihood Function, Australia, NSW, Artificial Intelligence, Machine Learning,
Australian Department of Health

 

## Background

In these COVID-19 days accurately calculating the R0 ([Basic reproduction number](https://en.wikipedia.org/wiki/Basic_reproduction_number#Notes) or R naught) is tremendously imported in terms of public health and word economy. Currently in Australia COVID-19 pandemic seems to be under control. Daily detected cases, on average, is less than 10 and daily change rate of cases is minimal.

However, due to unknown (undetected and Asymptomatic) COVID-19 cases it is quite hard to R0  accurately.
This is an concerning issue since most of COVID-19 cases are asymptomatic [Over 90% of Covid-19 cases in Michigan treatment center are asymptomatic ](https://www.wxyz.com/news/over-90-of-covid-19-cases-in-michigan-treatment-center-are-asymptomatic). In Australia, 38% of cases accrued the virus locally.

https://www.abc.net.au/news/2020-03-17/coronavirus-cases-data-reveals-how-covid-19-spreads-in-australia/12060704?nw=0

An infected person in communities could potentially spread the virus to four additional healthy individuals ([The problem with combining R ratios](https://plus.maths.org/content/problem-combining-r-rates)). Therefore, underestimated calculation of R0 leads further expansion of COVID-19 in communities. 

In other words, current R0 models are not able to perfectly predict the spread of COVID-19 especially at the beginning stage of spread of the virus.

One of the sophisticated approaches modeling COVID-19's R0 is to use Bayesian modeling. We believe Bayesian models are better in estimating COVID-19 R0s overtime. Bayesian approach enhances the R0 modeling in two fold:
* Incorporates the prior belief of R0 (base rate) with the diagnostics evidence in assessing hypothesis.
* Probabilities of R0 are adjusted as new evidences of COVID-19 cases surface.
 
One of the Real-Time Bayesian R0 calculation models is [Estimating COVID-19's $R_t$ in Real-Time](https://github.com/k-sys/covid-19/blob/master/Realtime%20R0.ipynb). The models is based on USA COVID-19 cases and is based on [Bettencourt & Ribeiro ](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0002185) approach in calculating  daily R0. 

We have used the same approach with further enhancements to the model in order to improve the accuracy and explanatory value of the Bayesian model of COVID-19's R0 estimation. We also use their model as base for our modeling and stayed loyal to the graph structure of their model. We would like to thank for developing such a sophisticated model.

##  Discussion

Only using number of detected cases and previous day's R0 for Bayesian R0 modelling is not sufficient to accurately predict the R (The effective reproduction number) value of an pandemic.

Not adding undetected and asymptomatic cases into the model results in under estimated average number of cases ($\lambda$) [Poisson distribution](https://en.wikipedia.org/wiki/Poisson_distribution) for each reporting day. This called [Omitted Variable Bias](https://en.wikipedia.org/wiki/Omitted-variable_bias).

For example, we applied the model to Australian NSW COVID-19 [cases](https://data.nsw.gov.au/data/dataset/aefcde60-3b0c-4bc0-9af1-6fe652944ec2/resource/21304414-1ff1-4243-a5d2-f52778048b29/download/covid-19-cases-by-notification-date-and-postcode-local-health-district-and-local-government-area.csv) in order to obtain daily R0 figures (we modified the original model NSW cases). The daily R0 Graph is shown below. 

![Figure_RealtimeRtwithnewtotalonpriorandlambda](https://user-images.githubusercontent.com/49085331/82523753-6f0d3380-9b70-11ea-9037-cb816e5bf598.png)

R0 numbers between 25th Feb and 3rd March are below 1 according to the model. R0 figures <1 indicates that the pandemic is under control. However, there is a sharp incline in R0 figures after 3rd March. This inconsistency indicates that the model does not capture true R0 values when there is few COVID-19 tests. And it leads decision makers false sense of confidence. 

##  Proposed Solution

We believe that the main contributor of bias estimation of R0 is not including undetected an asymptomatic cases in the modeling.  We propose adding undetected (and asymptomatic) cases of Covid-19 into the our modeling to get better R0 values. 

Currently, it is impossible to obtain number of unknown and asymptomatic cases unless nation-wide COVID-19 tests. (The other alternative would be to perform nation-wide random testing which would help the modelling). As far as we are aware, this has not been performed in Australia.

However, we could get indirect indication change ratio of undetected an asymptomatic cases. Statistically, daily ratio of new_cases vs. total cases indicates the ratio of undetected and asymptomatic cases vs. daily total cases. Our assumption is that there is positive correlation between detected COVID-19 and undetected cases. That is to say if there is a additional unit of increase in detected daily COVID-19 cases (positive results of COVID-19 test cases of a given day), then there is also additional unit of increase in undetected cases and vice verse.

## Current Model's Likelihood Function

Current model uses Poisson distribution with previous day's R0 and number of cases as input in calculating the likelihood numbers.The authors mention [The derivation](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0002185) of below likelihood function. The likelihood function does not consider the undetected and asymptomatic cases.

$$ \lambda = k_{t-1}e^{\gamma(R_t-1)}$$ 

## Proposed New Likelihood Function

Since above likelihood function does not contain any information on undetected and asymptomatic cases, the lambda (number of average cases per day) will be underestimated (bias).

We propose new Poisson likelihood function that includes change ratio of daily new cases on daily totals. This ratio will indicate unobserved COVID-19 daily cases.

$$ \lambda = k_{t-1}e^{\gamma(R_t-1)}$$ + \casesnew_t / \casestotal_t

By adding ratio of daily new cases over daily total cases will provide more accurate R0 estimation in comparison to current model.

##  Real-time Examples of Australian cases

Let's look at the change of new to total cases ratio overtime of COVID-19 cases in Australia.

We used [Coronavirus (COVID-19) Testing](https://covid.ourworldindata.org/data/owid-covid-data.csv) for our analysis. This dataset contains daily reported world wide COVID-19 testcases by county.

![Figure_newcasestotalcases](https://user-images.githubusercontent.com/49085331/82556764-bcf45c80-9bad-11ea-9035-c591f02b7d79.png)

At start of the testing, we would expect that there would more untested COVID-19 infected individuals in NSW than identified cases. Thus ratio starts at 1 then declines rapidly as more tests are performed. As the number of tested increases and the number of new cases changes daily, ratio becomes wobbly. Finally, overtime, this ratio becomes flat which indicates that there is a decline in pandemic in NSW. So, in light of above graph we would expect that daily R0 numbers will became steady and less than 1 overtime.

## Real-time R0 estimation of NSW COVID-19 pandemic cases

Initially, we use the model of [Estimating COVID-19's $R_t$ in Real-Time](https://github.com/k-sys/covid-19/blob/master/Realtime%20R0.ipynb). We also made some changes to the code to justify it to the daily NSW COVID-19 cases publish by the [NSW Government Daily COV-19 cases](https://data.nsw.gov.au/data/dataset/aefcde60-3b0c-4bc0-9af1-6fe652944ec2/resource/21304414-1ff1-4243-a5d2-f52778048b29/download/covid-19-cases-by-notification-date-and-postcode-local-health-district-and-local-government-area.csv).

We started of by plotting actual daily COVID-19 cases and 14 days Moving Average(MA) of cases overtime.
The reason we chose 14 days MA is that COVID-19 virus, on average, its effect on infected individuals.

![NSW COVID-19 Cases](https://user-images.githubusercontent.com/49085331/82561978-b4088880-9bb7-11ea-81f9-f3b6c8e66435.png)

Number of detected COVID-19 cases are increased significantly in March. We believe the increase was due to the increased number of tests performed and lack of social distance in NSW. Currently, the bell curve is flat and change in number of detected daily cases are minimal. This is due to increased tests and most people adopting the social distance rules.

### Applying Current Bayesian Model to Real-time Australian Data

By applying NSW COVID-19 data to the Bayesian model described in [Estimating COVID-19's $R_t$ in Real-Time](https://github.com/k-sys/covid-19/blob/master/Realtime%20R0.ipynb), we get below results.

![Previous_RealtimeRt](https://user-images.githubusercontent.com/49085331/82565213-6000a280-9bbd-11ea-992d-00e7eae678c6.png)

The issue with the model is that it does not accurately calculate the R0's in the early days of COVID-19 tests. For example, anybody looking at the R0 figures at end of February would think that the pandemic is under control. But in reality, at that time COVID-19 virus was spreading in high velocity.  

date|ML|Low_90|High_90
----|------|----|----
2020-01-22|0|0|5.487179
2020-01-24|0.358974|0|5.435897
2020-01-25|0.461538|0|5.384615
2020-01-30|0.461538|0.051282|5.384615
2020-02-21|0.512821|0|5.333333
2020-02-26|0.564103|0|5.282051
2020-02-27|0.564103|0|5.282051
**2020-02-28|0.564103|0|5.230769**
**2020-02-29|2.615385|0.102564|5.384615**
2020-03-01|3.589744|0.25641|5.538462

Maximum Likelihood (ML) figure of R0 jumped by 5 fold at `2020-02-29` from previous day. This ML sudden jump in a single day indicates that  estimation of R0 in early stages of pandemic is inconsistent in the current model. And it is most likely that ML numbers are under estimated across the period. We believe that it is due to omitting undetected and asymptomatic cases in the model. We address and solve the issue in our proposed approach.

### Applying Proposed Bayesian Model to Real-time Australian Data

We applied the same Australian COVID-19 data to our proposed model. The results outperformed the current model in terms of estimation accuracy and explanatory value of COVID-19 reproduction rate on daily basis.

![improved_RealtimeRt](https://user-images.githubusercontent.com/49085331/82631101-11441e80-9c38-11ea-8811-0f1befe43470.png)

In fact, as can be observed from above graph, at the start of testing period, R0 numbers gradually increase and passes 1. This is contrary to the current model where there is a huge jump from less than 1 to 2.6 in a single day which makes the model less reliable in getting the true R0 figures.

Decision makers will tremendously benefit from above graph when making public and economical decisions.
For example, by observing R0 number consequently 21st to 28th of February, it is obvious that the virus will spread much faster in coming days. But it becomes only obvious on 29th of February (and probably too late to prevent the pandemic on this date.) that the virus will spread faster in the current model.

So, our proposed model informs the pandemic 8 days earlier. Below table shows confidence intervals (CI) and Maximum Likelihood (ML) numbers of first 10 days of pandemic at 90% confidence intervals in NSW, Australia.

In comprehension to the current model's ML and CI table above, based on the same period, our proposed model's ML and CI are much more accurate and consistent in predicting R0 numbers.

date|ML|Low_90| High_90 
----|------|----|----
2020-01-22|0.000000|0.000000|5.487179
2020-01-24|0.461538|0.051282|5.435897
2020-01-25|0.461538|0.000000|5.384615
2020-01-30|0.512821|0.051282|5.384615
2020-02-21|0.615385|0.000000|5.333333
2020-02-26|0.717949|0.051282|5.333333
2020-02-27|0.769231|0.000000|5.282051
2020-02-28|0.820513|0.102564|5.333333
2020-02-29|1.435897|0.205128|5.487179
2020-03-01|2.974359|0.410256|5.692308


Our findings are also supported by daily Bayesian posterior distributions below. The distributions become confident quickly and assemble Poisson distribution in a short time.  

Posteriors are pretty much determined my our improved likelihood function, By observing the posterior distributions below that almost perfectly match with the theoretical Poisson distribution, we could confidently say that the model proposed works well especially in the early days of pandemic.

![Posteriors of Improved model](https://user-images.githubusercontent.com/49085331/82630669-c544aa00-9c36-11ea-8c3d-8ff5c2b73d6e.png)





https://bookdown.org/marklhc/notes_bookdown/
by Mark Lai

# 1 Introduction

## Why Use Baysean Sats?
* Incorporate prior knowledge
* Flexibility
> * more fitting options that feq stats 
> * 
* Handles missing data well
* ease of model comparisons
* people are sick of p-hacking 

### Why is it more flexibility ?
* random 

## Probability
**Classical** probability is equal among independent cases
**Frequentist** probability is the long term relative frequency of an outcome

The problem with the Fequ approach is that some events never repeat (presidential elections, sports competitions... etc.), at least in the way a count toss does.

**Subjectivist probability**
Incorporate your belief into the probability. But the belief must follow the rules of probability and be rational.

## Basics of probability
* Probability has to be less that zero
* sum of all p() for possible events = 1
* p() that one of two mutually exclusive events occur is the sum of the probabilities

### Conditional Probability
The probability of an event given another event 

>p(A|B) _the p() of A given b_

>= P(AnB) _the probability that both A and B will occur (pronounced A-cap-B)_

>/ P(B)

### Indpendence
if the P(A|B) = P(A) then the vents are independent
or P(AnB) = P(A)P(B)

## Law of total Probability
If P(A) is a marginal probability (it woun't happen without some B) then the P(A) is the sum of all of the P(AnB) (or probabilities of A and B)

### Bayes Theorem

P(B|A) = P(A|B)P(B) / P(A)


### Bayseian Statistics

>Posterior Probability ∝ Prior Probability × Likelihood

>P(θ=t|y)∝P(θ=t)P(y|θ=t)

* Posterior Probability P(θ=t|y) 
* likelihood P(y|θ=t)
* prior probability P(θ=t)

The probability that some parameter (θ) is equal to some value (t) given some data (y) is equal to the prior probability that the parameter equals the value P(θ=t) times the probability of the data (y) given the parameter equaling the value P(y|θ=t) 

_the frequentist approach is to leave off the prior_


# 2 Bayesian Inference

"turning the Bayesian crank"

## 1. Collect/observe data

## 2. Choose a model that fits the data and the question
* **Assumption of Exchangability** sub populations don't have different probabilities
* **Probability Distribution** must match the data - discrete/bimodal, normal etc.
* **Liklihood** calculate likelihood of pratamer(s) given data

_The article refers top a descrite distribution as bimodal, but I would have though of it as a Bernoulli distribution. Is there a reason for this?_

## 3. Specify Prior distributions 
* pick a informed prior of the parameter(s) distribution(s)
* Not just picking a value, selecting a probability distribution for that value

## 4. Calculate posterior distributions: 
Use Bayes Rule to calculate the postier

### Methods 

**Grid Approximaition**
* Pick a number of values of parameters 
* Evaulte the posterior for each parameter value
* this provides the poster distribution

**Conjecgate Priors**
* the probability of the pameter give y is distrubution of the sums of the prior and observed numbers of success and falues

>P(θ|y)∼ Beta(a+y,b+n−y)

a -> prior num of success
b -> is the prior number of faluies
y -> observed success  
n-y -> observed falues

_how does this work for a non binary distribution?_

Laplace Approximation with Maximum A Posteriori Estimation
* find the maximum point in the posterior distribution, which is called the maximum a posteriori (MAP) estimate
_what about the other components of the distribution? varaince?_

**Markov Chain Monte Carlo (MCMC)**
* draws samples form the posterior distribution 
* these samples are correlated which requires drawing of more samples
_Is this the same as drawing samples from the data?_
_is this similar to bootstrapping._

### Summarizing the Posterior distribution

**Mean, Meadian, & Mode**
* Posterior Mean -> point generally used as the estimate
* Posterior meaning -> Worth considering as it is more robust to outliers
* Posetier Mode -> the maximum a posteriori (MAP), is the point with the highest posterior probability

**Uncertainty Estomates**
* strandard deviation of the postieror distribution
* mean absolute deviation from the median (MAD) of the posterior distribution (more robust when the distubition is skewed)

**Credible Intervals**
* Similar to confidence intervals
> 90% credible interval is the interval that has 90% probability of containing the true value of the parameter

(This is is different from CIs which show that 90% of the interval constructed with repeated sampling will contain the true parameter)
* Credible intervales can be defined however you want to (50%, 80%, 1st and 51st %iles)

## 5. Postieror predictive check
Does the model fit the distribution?

**Posterior Predictive Distribution:** Weighted prediction of the parameter by the corresponding posterer prediction.

The Posterior Predictive Distribution is used to check dagains the actual data or simulated samples of the data 
_Like a residual?_

## 6. Inteperate/visualize the results
Mentioned as step six but not disccsed in this chapter. 



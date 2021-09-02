# Chapter 1: Why?
## Why do Multilevel Regression Modeling?
MLMs are regression models where the parameters have their own probability models. _I like this definition_

Motivations for MLM
* Effects can vary across groups
* Inferences about groups (even with small samples sizes)
* Can predict group-level outcomes
* Allow use of relevant group-level data
* Better SE estimates -> better understanding of uncertainty

# Chapter 2: Concepts and methods from basic probability and statistics
>The Central Limit Theorem holds in practice—that is, ni=1 zi actually follows an approximate normal distribution—if the individual σ2zi’s are small compared to the total variance σ2z... The Central Limit Theorem applies here because height is affected by many small additive factors. In contrast, the distribution of heights of all adults in the United States is not so close to normality. The Central Limit Theorem does not apply here because there is a single large factor—sex—that represents much of the total variation.

The central limit theorem: if the variances in a population are small, the distribution will be approximately normal. This will not hold if their major contributing variables that cause dis in the population (biological sex in the example above).


# Chapter 12: Multilevel linear models: the basics

Multilevel modeling functions in part as a weighted average, where the group/cluster mean and the overall mean are taken into account. The N  of the cluster determines the amount of weight the raw cluster average and the overall average will have on the predicted cluster mean.

Gelman & Hill refer to MLM as partial pooling with predictors, where no pooling would be running indv models for each cluster (or dummy coding the clusters as cate variables in the model) - ignoring sample size of each cluster and the overall mean - and pooling would ignore the nested nature of the data and provide the overall population mean.

*Hyperparameters* are the overall parameters - estimated betas, and sigmas in the overall model

*intraclass correlation* 
relative variances between the groups over the total variance
viewed as the correlation of outcome between group members
σ^2α/(σ^2α + σ^2y)

_One question that I have always wondered is when is okay and when it is not okay to calculate the interclass correlation. Generally, it is done with the variance from the NULL model (no predictors only intercepts). But what about when individuals are nested within times? the ICC may be low because students' scores may be more associated with the time they took the test (say first grade vs second grade) than being a specific student. Is it better, in this case, to include time in the model before calculating the ICC?_

> Reminder:
> sigma σ is the standard deviation
> sigma squared σ^2 is the variance

## When to use lmer() vs Bugs() or stan()
lmer() is good for large samples with many groups
bugs() is good when number of groups is small or the model is complex

_Note to self: May need to go over the different ways of writing MLM equations again._

## Helpful bits of code I didn't know about

*extract fixed effects*
`fixef(model)`

*exctact random effects*
`ranef(model)`

## Recomended premodling for MLM
1. *Compelete pooled model:* regresion model ignoring the nestedness of the data and the group information
2. *No-pooling model:* regression model with indicator variables for each group
3. *Seperate models:* run a regrestion per cluster (if there are enough observations in each group
4. *Two-Step:* Add the esimaied coeffiencits of geach group into the no-pool model 

_I'm not sure why you would do step 4._

## When MLM is most effect
If the group level variance is small, the estioamtes are more pooled which means that complete pooling estimates will be accurate
If the group level variance is large, the estimates are less pooled which means no-pooling estaimates will be accurate
MLM allows for both to happen similtainiously 

_The section does not really answere the question. It just leads you to beleive that MLM is always apporprate._

### Statsisical signicanace 
Not a prerequisit for inculding a group level idicators.
Group level predictors will be vary in how different they are from the mean. 
Therefore overall sig is not an indicator of value to the model.
Decisions about whether to include ranom effects are deterimened more by constraints on model complexity.



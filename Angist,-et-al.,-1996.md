# Identification of Causal Effects Using Instrumental Variables: Rejoinder

## Purpose
Link the methods of instrumental variables using SEM and the randomized experiments of the Rubin Causal Model (RCM)

> *NOTATION*
> Y <- Outcome
> Z <- Assignment
> D <- Treatment (or compliance)

## SEM and Instrumental Variables
>  Inference in structural equation models often exploits the presence of instrumental variables (IV). These are variables that are explicitly excluded from some equations and included in others, and therefore correlated with some outcomes only through their effect on other variables. 

### Assumptions:
1. Assignment must be uncorrelated with error/residual/deviance and the effect of the Assignment on the outcome only goes through the treatment variables (whether the assignee complied with assignment. 
_These seem like two separate assumptions. I'm not sure what the connection is._ 
2. The covariance between assignment and treatment is not zero (_otherwise you wouldn't have needed the instrumental variable, right?)

### Problems with SEM and IV
* Assumption 1 is often violated because treatment is dependent upon assignment. Therefore Treatment is endogenous.
* Assumptions are based in issues with paramterers that are not generally interpreted -> resdiuals (and maybe not understood by the researchers. _I think this is what the authors mean by "incompletely specified regression functions."_
* Low replicability 

Refresher on SEM:
> endogenous variables are independent 
> exogenous variables are dependent
> latent variables are unobserved and produced by the model 

## Ruban Causal Model
use RCT model 
*estimand:*  average causal effect; average difference between treated and untreated populations
*"potentail outcomes"* predicted values, including the outcomes of interest and compliance/treatment

### Assumptions:
1. **Stable Unit Treatment Value Assumption (SUTVA):** potential ouctomes of each individual are independent of others treatment status
_Why is this really important? Is it just that the we are only predicting the outcome of one person using the data for that person. Also in the papers' example -relation bw Veitnam service and health - isn't this violated because the health outcomes of one service member (death) can contribute to another service members' assignment._ 
2. **Treatment assignment is random:** the probability of being assigned to the treatment is the same for all participants.
3. **Exclustion restriction:** any effect of assignment on outcomes, must be an effect of assignment on treatement
4. **Nonzero average causal effect of assignment on treatement:** Treatment but be caused in part by assignment
5. **Monotonicity:** treatment in assigned for is > or  = treatment in assigned _This def seems too obvious._ 

### Definitions
**Definition 1:** Causal effects of Z on D and Z on Y
> Definition 1: Causal Effects of Z on D and Z on Y The causal effect for individual i of Z on D is Di(1)-Di (0). The causal effect of Z on Y is Y(1, Di(1)) - Yi(0, Di(0)). 

Average causal effect: Treatement control mean differences
IV estimad: ratio of average intent to treat effects

_Is this the treatment control differences dvivded by the effect of assignment on treatment? I feel like I need more explanation for this._

The problem is that treatment is not random due to noncompliance

**Definition 2:** Effect of D on Y
> Definition 2: Causal Effects of D on Y The causal effect of D on Y for person i is Yi(1) - Yi(O)

That effect of treatment on outcome is outcome given treatement minus outcome without treatement.

**Definition 3:** Instrumental Variable for the Causal Effect of D on Y (instrument in RCM)
 
### Interpreting the Instrumental Variables Estimand







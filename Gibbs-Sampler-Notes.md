# Gibbs sampler in my own words:
With a multivariate distribution (x, y), the Gibbs Sampler iteratively estimates one value (yj) of the distribution, given a random value of another distribution (xj). Then estimates the xj given yj to get the coordinates or (xj, yj). Next, the process is repeated starting with xj+1. As the number of these iterations approaches infinity, the estimates 

Questions:
* How is the starting value determined?
* When the number of variables is greater than 2, does the Gibbs sampler estimate yj given x1j, x2j, x3j... or are these estimates always done in pairs? (At least this is who I am interpreting section 4.2 of Casella & George, 1992)
* What makes this process better suited for Bayesian modeling?  

# Resrources

[Casella & George, 1992 - Gibbs Sampler Explained](http://links.jstor.org/sici?sici=0003-1305%28199208%2946%3A3%3C167%3AETGS%3E2.0.CO%3B2-R)

[YouTube Lecture](https://www.youtube.com/watch?v=a_08GKWHFWo)
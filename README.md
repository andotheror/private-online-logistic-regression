# Private Online Logistic Regression by Perturbing the Cumulative Loss

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/private-online-logistic-regression-by-perturbing-the-cumulative-loss.html) | [DOI](https://doi.org/10.5281/zenodo.25627463)

How can online logistic regression protect every released parameter vector under replacement of one example?

The algorithm perturbs cumulative losses using a tensor feature representation and simulates only required Gaussian projections. Against fixed sequences it obtains polylogarithmic horizon dependence at fixed dimension and privacy parameters. For features and parameters in the Euclidean unit ball, the expected regret separates the nonprivate learning cost from an additive privacy term proportional to the square root of dimension divided by the privacy parameter, up to logarithmic factors. The paper also gives lower bounds for approximate differential privacy and extends the method to squared loss.

Keywords: online learning, logistic regression, differential privacy

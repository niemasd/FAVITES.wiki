The **TreeUnit** module converts a phylogenetic tree from units of time to units of per-site mutation rate. See the [source code](../blob/master/modules/TreeUnit.py) to see what is defined by the abstract class.

## List of Implementations
### **[TreeUnit_AutocorrelatedConstantIncrement](../blob/master/modules/TreeUnit_AutocorrelatedConstantIncrement.py)**
* Each branch's length (in time units) is multiplied by a rate. The rate of a given branch is either equal to the rate of its parent with probability 1-*p* or is incremented or decremented by *δ* with probability *p*/2. The root edge has rate R0. The rates are bounded above and below by `rate_max` and `rate_min`, respectively.
    * This model is described in [Sanderson, 1997](https://academic.oup.com/mbe/article/14/12/1218/1273011)
* Requirements:
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_rate_p`: The probability of either incrementing or decrementing when inheriting the parent's rate
    * `tree_rate_delta`: The amount to either increment or decrement the rate
    * `tree_rate_rate_min`: The minimum allowed rate
    * `tree_rate_rate_max`: The minimum allowed rate
    * `tree_rate_R0`: The mutation rate of the root branch
        * [Sanderson, 1997](https://academic.oup.com/mbe/article/14/12/1218/1273011) uses `tree_rate_R0 = 0.5*tree_rate_max`

### **[TreeUnit_AutocorrelatedExponential](../blob/master/modules/TreeUnit_AutocorrelatedExponential.py)**
* Each branch's length (in time units) is multiplied by a rate that is sampled from an [Exponential distribution](https://en.wikipedia.org/wiki/Exponential_distribution) whose mean is the rate of the parent branch
    * This model is described in [Aris-Brosou & Yang, 2002](https://academic.oup.com/sysbio/article/51/5/703/1678442)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_rate_R0`: The mutation rate of the root branch

### **[TreeUnit_AutocorrelatedGamma](../blob/master/modules/TreeUnit_AutocorrelatedGamma.py)**
* Each branch's length (in time units) is multiplied by a rate that is sampled from a [Gamma distribution](https://en.wikipedia.org/wiki/Gamma_distribution) whose mean is the rate of the parent branch and whose variance is the branch length multiplied by a user-specified constant *v*
    * This model is described in [Aris-Brosou & Yang, 2002](https://academic.oup.com/sysbio/article/51/5/703/1678442)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_rate_v `: The scaling constant *v*
    * `tree_rate_R0`: The mutation rate of the root branch

### **[TreeUnit_AutocorrelatedLogNormal](../blob/master/modules/TreeUnit_AutocorrelatedLogNormal.py)**
* Each branch's length (in time units) is multiplied by a rate that is sampled from a [log-normal distribution](https://en.wikipedia.org/wiki/Log-normal_distribution) whose underlying mean is the rate of the parent branch and whose variance is the branch length multiplied by a user-specified constant *v*
    * This model is described in [Thorne et al, 1998](https://academic.oup.com/mbe/article/15/12/1647/963101)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_rate_v `: The scaling constant *v*
    * `tree_rate_R0`: The mutation rate of the root branch

### **[TreeUnit_Beta](../blob/master/modules/TreeUnit_Beta.py)**
* The rate of mutations per time is sampled from a user-parameterized [Beta distribution](https://en.wikipedia.org/wiki/Beta_distribution)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_mutation_a`: The *α* parameter of the desired Beta distribution
    * `tree_mutation_b`: The *β* parameter of the desired Beta distribution

### **[TreeUnit_ChiSquared](../blob/master/modules/TreeUnit_ChiSquared.py)**
* The rate of mutations per time is sampled from a user-parameterized [Chi-Squared distribution](https://en.wikipedia.org/wiki/Chi-squared_distribution)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_rate_df`: The desired Chi-Squared distribution degrees of freedom parameter *df* (aka *k*)

### **[TreeUnit_ConstantRate](../blob/master/modules/TreeUnit_ConstantRate.py)**
* The rate of mutations per time is constant across the entirety of all trees
    * Basically, multiply all branches by a single scaling factor
* Requirements:
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_mutation_rate`: The desired scaling factor (mutation rate per time)

### **[TreeUnit_CoxIngersollRoss](../blob/master/modules/TreeUnit_CoxIngersollRoss.py)**
* The rates of mutations per time are determined by a user-parameterized [Cox–Ingersoll–Ross process](https://www.sciencedirect.com/science/article/pii/S0025556405002051), which is an autocorrelated model
    * The mutation rate at time *t* (*R<sub>t</sub>*) is described by the following differential equation, where *B<sub>t</sub>* is an infinitesimal "random" increment:
        * <a href="https://www.codecogs.com/eqnedit.php?latex=dR_t&space;=&space;b(a-R_t)dt&plus;\sigma\sqrt{R_t}dB_t" target="_blank"><img src="https://latex.codecogs.com/gif.latex?dR_t&space;=&space;b(a-R_t)dt&plus;\sigma\sqrt{R_t}dB_t" title="dR_t = b(a-R_t)dt+\sigma\sqrt{R_t}dB_t" /></a>
    * Given an initial rate *R<sub>0</sub>* = *r<sub>0</sub>*, the random variable *R<sub>t</sub>*|*r<sub>0</sub>* is a noncentral χ<sup>2</sup> random variable with the following parameters:
        * <a href="https://www.codecogs.com/eqnedit.php?latex=\mathrm{Degrees\&space;of\&space;Freedom}\&space;k=\frac{4ab}{\sigma^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mathrm{Degrees\&space;of\&space;Freedom}\&space;k=\frac{4ab}{\sigma^2}" title="\mathrm{Degrees\ of\ Freedom}\ k=\frac{4ab}{\sigma^2}" /></a>
        * <a href="https://www.codecogs.com/eqnedit.php?latex=\textrm{Noncentrality}\&space;\lambda=\frac{4br_{0}e^{-bt}}{\sigma^2&space;(1-e^{-bt})}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\textrm{Noncentrality}\&space;\lambda=\frac{4br_{0}e^{-bt}}{\sigma^2&space;(1-e^{-bt})}" title="\textrm{Noncentrality}\ \lambda=\frac{4br_{0}e^{-bt}}{\sigma^2 (1-e^{-bt})}" /></a>
    * **WARNING: This module is currently bugged in that the rate each branch is multiplied by is the rate at the *end* of the branch, *NOT* the average rate over the *entire* branch. We are working to fix this**
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_rate_a`: The *a* parameter (see [paper](https://www.sciencedirect.com/science/article/pii/S0025556405002051))
    * `tree_rate_b`: The *b* parameter (see [paper](https://www.sciencedirect.com/science/article/pii/S0025556405002051))
    * `tree_rate_sigma`: The *σ* parameter (see [paper](https://www.sciencedirect.com/science/article/pii/S0025556405002051))
    * `tree_rate_R0`: The initial mutation rate at time 0 (see [paper](https://www.sciencedirect.com/science/article/pii/S0025556405002051))

### **[TreeUnit_Dirichlet](../blob/master/modules/TreeUnit_Dirichlet.py)**
* The rate of mutations per time is sampled from a user-parameterized [Dirichlet distribution](https://en.wikipedia.org/wiki/Dirichlet_distribution)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_mutation_alpha`: The *α* parameter of the desired Dirichlet distribution

### **[TreeUnit_Exponential](../blob/master/modules/TreeUnit_Exponential.py)**
* The rate of mutations per time is sampled from a user-parameterized [Exponential distribution](https://en.wikipedia.org/wiki/Exponential_distribution)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_rate_scale`: The desired Exponential distribution scale parameter *β* = 1/*λ*

### **[TreeUnit_F](../blob/master/modules/TreeUnit_F.py)**
* The rate of mutations per time is sampled from a user-parameterized [*F*-distribution](https://en.wikipedia.org/wiki/F-distribution)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_mutation_dfnum`: The degrees of freedom in the numerator of the desired *F*-distribution
    * `tree_mutation_dfden`: The degrees of freedom in the denominator of the desired *F*-distribution

### **[TreeUnit_Gamma](../blob/master/modules/TreeUnit_Gamma.py)**
* The rate of mutations per time is sampled from a user-parameterized [Gamma distribution](https://en.wikipedia.org/wiki/Gamma_distribution)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_mutation_shape`: The desired Gamma distribution shape parameter *k*
    * `tree_mutation_scale`: The desired Gamma distribution scale parameter *θ*

### **[TreeUnit_Gumbel](../blob/master/modules/TreeUnit_Gumbel.py)**
* The rate of mutations per time is sampled from a user-parameterized [Gumbel distribution](https://en.wikipedia.org/wiki/Gumbel_distribution)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_mutation_shape`: The desired Gumbel distribution location parameter *μ*
    * `tree_mutation_scale`: The desired Gumbel distribution scale parameter *β*

### **[TreeUnit_InverseGaussian](../blob/master/modules/TreeUnit_InverseGaussian.py)**
* The rate of mutations per time is sampled from a user-parameterized [Inverse Gaussian (Wald) distribution](https://en.wikipedia.org/wiki/Inverse_Gaussian_distribution)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_mutation_mean`: The desired Inverse Gaussian (Wald) distribution mean *μ*
    * `tree_mutation_shape`: The desired Inverse Gaussian (Wald) distribution shape parameter *λ*

### **[TreeUnit_Logistic](../blob/master/modules/TreeUnit_Logistic.py)**
* The rate of mutations per time is sampled from a user-parameterized [Logistic distribution](https://en.wikipedia.org/wiki/Logistic_distribution)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_mutation_shape`: The desired Logistic distribution location parameter *μ*
    * `tree_mutation_scale`: The desired Logistic distribution scale parameter *β*

### **[TreeUnit_LogNormal](../blob/master/modules/TreeUnit_LogNormal.py)**
* The rate of mutations per time is sampled from a user-parameterized [Log-Normal distribution](https://en.wikipedia.org/wiki/Log-normal_distribution)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_mutation_mean`: The mean of the underlying Normal distribution of the desired Log-Normal distribution
    * `tree_mutation_stdev`: The standard deviation of the underlying Normal distribution of the desired Log-Normal distribution

### **[TreeUnit_NoncentralChiSquared](../blob/master/modules/TreeUnit_NoncentralChiSquared.py)**
* The rate of mutations per time is sampled from a user-parameterized [Noncentral Chi-Squared distribution](https://en.wikipedia.org/wiki/Noncentral_chi-squared_distribution)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_rate_df `: The desired Chi-Squared distribution degrees of freedom parameter *df* (aka *k*)
    * `tree_rate_lambda `: The desired Chi-Squared distribution noncentrality parameter *λ*

### **[TreeUnit_NoncentralF](../blob/master/modules/TreeUnit_NoncentralF.py)**
* The rate of mutations per time is sampled from a user-parameterized [Noncentral *F*-distribution](https://en.wikipedia.org/wiki/Noncentral_F-distribution)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_mutation_dfnum`: The degrees of freedom in the numerator of the desired *F*-distribution
    * `tree_mutation_dfden`: The degrees of freedom in the denominator of the desired *F*-distribution
    * `tree_rate_lambda `: The desired *F*-distribution noncentrality parameter *λ*

### **[TreeUnit_Normal](../blob/master/modules/TreeUnit_Normal.py)**
* The rate of mutations per time is sampled from a user-parameterized [Normal (Gaussian) distribution](https://en.wikipedia.org/wiki/Normal_distribution)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_mutation_mean`: The desired Normal (Gaussian) distribution mean *μ*
    * `tree_mutation_stdev`: The desired Normal (Gaussian) distribution standard deviation *σ*

### **[TreeUnit_Pareto](../blob/master/modules/TreeUnit_Pareto.py)**
* The rate of mutations per time is sampled from a user-parameterized [Pareto distribution](https://en.wikipedia.org/wiki/Pareto_distribution)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_rate_shape`: The desired Pareto distribution shape parameter *λ*

### **[TreeUnit_Power](../blob/master/modules/TreeUnit_Power.py)**
* The rate of mutations per time is sampled from a user-parameterized [Power distribution](https://www.itl.nist.gov/div898/software/dataplot/refman2/auxillar/powpdf.pdf)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_rate_shape`: The desired Power distribution shape parameter *λ*

### **[TreeUnit_Rayleigh](../blob/master/modules/TreeUnit_Rayleigh.py)**
* The rate of mutations per time is sampled from a user-parameterized [Rayleigh distribution](https://en.wikipedia.org/wiki/Rayleigh_distribution)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_rate_scale`: The desired Rayleigh distribution scale parameter *σ*

### **[TreeUnit_Same](../blob/master/modules/TreeUnit_Same.py)**
* No changes are made to the input tree
* Requirements:
    * None
* Config Parameters:
    * None

### **[TreeUnit_Triangular](../blob/master/modules/TreeUnit_Triangular.py)**
* The rate of mutations per time is sampled from a user-parameterized [Triangular distribution](https://en.wikipedia.org/wiki/Triangular_distribution)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_rate_left`: The desired Triangular distribution lower limit parameter *a*
    * `tree_rate_mode`: The desired Triangular distribution mode parameter *c*
    * `tree_rate_right`: The desired Triangular distribution upper limit parameter *b*

### **[TreeUnit_TruncatedNormal](../blob/master/modules/TreeUnit_TruncatedNormal.py)**
* The rate of mutations per time is sampled from a user-parameterized [Truncated Normal distribution](https://en.wikipedia.org/wiki/Truncated_normal_distribution)
* Requirements:
    * [SciPy](https://scipy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_mutation_loc`: The desired Truncated Normal distribution location parameter *μ*
    * `tree_mutation_scale`: The desired Truncated Normal distribution scale parameter *σ*
    * `tree_mutation_min`: The desired Truncated Normal distribution minimum parameter *a*
    * `tree_mutation_max`: The desired Truncated Normal distribution maximum parameter *b*

### **[TreeUnit_Uniform](../blob/master/modules/TreeUnit_Uniform.py)**
* The rate of mutations per time is sampled from a user-parameterized [Uniform distribution](https://en.wikipedia.org/wiki/Uniform_distribution_(continuous))
* Requirements:
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_rate_min`: The desired Uniform distribution lower limit parameter *a*
    * `tree_rate_max`: The desired Uniform distribution upper limit parameter *b*

### **[TreeUnit_Weibull](../blob/master/modules/TreeUnit_Weibull.py)**
* The rate of mutations per time is sampled from a user-parameterized [Weibull distribution](https://en.wikipedia.org/wiki/Weibull_distribution)
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * [TreeSwift](https://github.com/niemasd/TreeSwift)
* Config Parameters:
    * `tree_mutation_shape`: The desired Weibull distribution shape parameter *k*
    * `tree_mutation_scale`: The desired Weibull distribution scale parameter *λ*

Other interesting projects with Boost License
----------------------------------------------

- [Boost::Random](https://github.com/boostorg/random)
- [dstats](https://github.com/dsimcha/dstats) (most parts are from NumPy - not useable)

Interesting projects - not usable
---------------------------------

- [NumPy](http://docs.scipy.org/doc/numpy/reference/routines.random.html) [source](https://github.com/numpy/numpy/blob/master/numpy/random/mtrand/distributions.c)
- [std::random](http://en.cppreference.com/w/cpp/numeric/random), [llvm code](https://github.com/llvm-mirror/libcxx/blob/master/include/random), [gcc code](https://github.com/gcc-mirror/gcc/blob/master/libstdc%2B%2B-v3/include/bits/random.h)

Non-uniform distributions
-------------------------


### Binomial

- Simple via [Box-Muller](https://en.wikipedia.org/wiki/Box%E2%80%93Muller_transform)
- Better [Ziggurat](https://en.wikipedia.org/wiki/Ziggurat_algorithm), [paper](http://www.jstatsoft.org/v05/i08/paper), [c# source](http://heliosphan.org/zigguratalgorithm/zigguratalgorithm.html)
- Buchmann, J. et al. "Discrete Ziggurat: a time-memory trade-off for sampling from a Gaussian distribution over the integers." [paper](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.372.918&rep=rep1&type=pdf)
- Butcher, J. C. "Random sampling from the normal distribution." The Computer Journal 3.4 (1961): 251-253. [paper](http://comjnl.oxfordjournals.org/content/3/4/251.full.pdf)
- Doornik, J. A. "An improved Ziggurat method to generate normal random samples." [paper](http://www.doornik.com/research/ziggurat.pdf)
- Edrees, H. M. et al. "Hardware optimized Ziggurat algorithm for high-speed Gaussian random number generators." [paper](http://www.ee.cooper.edu/~nummey/ersa2009.pdf)
- Karney, Charles FF. "Sampling exactly from the normal distribution." arXiv preprint arXiv:1303.6257 (2013) [paper](http://arxiv.org/pdf/1303.6257.pdf)
- Thomas, D. B. et al. "Gaussian random number generators."  ACM Computing Surveys 39(4): 11 (2007) [paper](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.127.5773&rep=rep1&type=pdf)


### Other

- Devroye, Luc, and Claude Gravel. "Sampling with arbitrary precision." arXiv preprint arXiv:1502.02539 (2015). [source](http://arxiv.org/pdf/1502.02539v5.pdf)
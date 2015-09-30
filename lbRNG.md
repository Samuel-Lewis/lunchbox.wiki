#Lunchbox - lbRNG#
_Jump to [lbRNG Code](https://github.com/Samuel-Lewis/lunchbox/blob/master/include/lbRNG.h)_

#### How to use ####
1. Clone the repo into your project
2. Include `lbRNG.h` in relevant files.
3. You're set! To use, call any of the static functions below.

For a working example, see [here](https://github.com/Samuel-Lewis/lunchbox/blob/master/example/example.cpp).

###Documentation###
Note: This tool is still in early development, and relies heavily on [C++'s random](http://www.cplusplus.com/reference/random/), hence is dependent on c++11 .

#####`T linear(T lower, T upper)`  #####
Returns a random number of type T, between given `lower` and `upper` bounds, with an equal chance of any number being chosen.
- `lower`: Any number, of any data type.
- `upper` Any number, of any data type, greater than `lower`.

***

#####`T normDist(T mean, T stdDev)`  #####
Returns a random number of type T, based on a [normal distribution](https://en.wikipedia.org/wiki/Normal_distribution) of N(`mean`, `stdDev`).
- `mean`: Any number, of any data type.
- `stdDev` Any number, of any data type. Must be greater than 0.

***

#####`T normDist(T mean, T stdDev, T lower, T upper)`  #####
Returns a random number of type T, between `lower` and `upper`, based on a [normal distribution](https://en.wikipedia.org/wiki/Normal_distribution) of N(`mean`, `stdDev`).
- `mean`: Any number, of any data type.
- `stdDev` Any number, of any data type. Must be greater than 0.
- `lower`: Any number, of any data type.
- `upper` Any number, of any data type, greater than `lower`.

***

Note: There are more to come. Plans include:
- Exponential
- Polynomials
- Logarithmic
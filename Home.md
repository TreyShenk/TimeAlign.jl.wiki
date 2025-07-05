# TimeAlign.jl

This module implements the time alignment algorithm described by Coakley in [[1]](#1). In particular, this module will focus on corrrelation-based alignment, both the naive and complete methods (and possibly the adaptive method).

## Developement

Development will follow the steps of 1) Make It Work, 2) Make It Clean, and 3) Make It Fast, in that order. Early versions are expected to be struggle with a large number of signals using the complete method. This method scales with the square of the number of signals. Once everything is working as expected, then further efforts will be made towards optimizing or approximating the complete results.

## References
<a id="1">[1]</a> 
Coakley, K.J. and Hale, P., 2002. 
Alignment of noisy signals. 
IEEE Transactions on Instrumentation and Measurement, 50(1), pp.141-149.
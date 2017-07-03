# Welcome to the FinancialModule.jl wiki!
## Aim of the Module:
This module is built in order to provide some missing functionalities of the Julia Language, specifically provides
some functions that are contained in the Matlab Financial Toolbox regarding the Black & Scholes Model.
The name of any function is chosen from the Matlab Toolbox, in order to facilitate a Matlab user to switch to Julia.

In detail, the following functions are implemented:

- blsprice :  Price for European Options.
- blsdelta :  Delta sensitivities for European Options.
- blsgamma :  Gamma sensitivities for European Options.
- blstheta :  Theta sensitivities for European Options.
- blsvega  :  Vega sensitivities for European Options.
- blsrho   :  Rho sensitivities for European Options.
- blsimpv  :  Implied Volatility for European Options (using Brent method from Optim.jl package).

The module has been tested for Real Numbers, Complex Numbers, Dual Numbers, and HyperDual Numbers.


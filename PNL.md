# PNL explained
  
There are two methodologies for calculating Pnl Explained, the **sensitivities** method and the **revaluation** method.  
  
**sensitivities** is good because it's scaled to a unit change in the risk factor. But is bad because there will be some unexplained (see figure below) and theta pnl is always one business day so the numerical rather than analytic (instantaneous) value would be more useful.  
  
**revaluation** is good because there is no unexplained and theta pnl is accurate. But is bad because yesterdays results are not scaled for unit changes in the risk factor. Note there is also an implicit assumption in behaviour of volatility smile between scenarios (sticky smile or delta). And theta pnl will also include the change in volatility resulting from mapping the (constant) surface from marks in delta space to strike space. This is good!
  
[https://en.wikipedia.org/wiki/PnL_Explained](https://en.wikipedia.org/wiki/PnL_Explained)  
[http://www.pnlexplained.com/index.html](http://www.pnlexplained.com/index.html)
  
![](https://github.com/peternortonuk/peternortonuk.github.io/blob/main/images/PnL%20Explained.JPG)  
  
# Sensitivities
  
## Taylor Series
  
[https://en.wikipedia.org/wiki/Taylor_series#Definition](https://en.wikipedia.org/wiki/Taylor_series#Definition)  
  
![](https://github.com/peternortonuk/peternortonuk.github.io/blob/main/images/Taylor%20series.JPG)  
  
  
## Taylor Series in several variables
[https://en.wikipedia.org/wiki/Taylor_series#Taylor_series_in_several_variables](https://en.wikipedia.org/wiki/Taylor_series#Taylor_series_in_several_variables)  
  
![](https://github.com/peternortonuk/peternortonuk.github.io/blob/main/images/Taylor%20series%20in%20several%20variables.JPG)
  
  
## Black-Scholes pnl attribution
[http://faculty.baruch.cuny.edu/lwu/9797/Lec7.pdf](http://faculty.baruch.cuny.edu/lwu/9797/Lec7.pdf)  
![](https://github.com/peternortonuk/peternortonuk.github.io/blob/main/images/P%26L%20attribution%20via%20the%20BSM%20model.JPG)  
  
  
# Revaluation
  
## Volatility assumption
  
Volatility smile shows volatility marks versus strike. If you want to model the effect of a **price** change then what happens to **volatility**?  
**sticky strike** the implied volatility of an option with a given absolute strike does not change  
**sticky delta** the implied volatility of options with the same moneyness (delta); will be the same  
  
So if we want to model a price move from $100 to $120:  
**sticky strike** would predict that the implied volatility would be unchanged because the smile ie volatility versus strike is unchanged. The value of the option would change only due to the movement in price.  
**sticky delta** would predict that the implied volatility of a $120 strike option after the move, would be the same as a $100 strike option previously (as they are both ATM at the time).
  
[https://en.wikipedia.org/wiki/Volatility_smile#Evolution:_Sticky](https://en.wikipedia.org/wiki/Volatility_smile#Evolution:_Sticky)
  
# Risk
  
# Smile-adjusted delta
[https://www.researchgate.net/profile/Sami_Vaehaemaa/publication/226498536_Delta_hedging_with_the_smile/links/00b4951908eb4c1c3e000000/Delta-hedging-with-the-smile.pdf](https://www.researchgate.net/profile/Sami_Vaehaemaa/publication/226498536_Delta_hedging_with_the_smile/links/00b4951908eb4c1c3e000000/Delta-hedging-with-the-smile.pdf)  
   

  
![](https://github.com/peternortonuk/peternortonuk.github.io/blob/main/images/Smile-Adjusted%20Delta.JPG)  

The key statement is:  
  
> Therefore, the delta must control not only for the direct impact of the underlying price change on the option price, but also for the indirect impact of the volatility change which is correlated with the underlying price change.  
  
So convention is:  
* delta ← smile adjusted delta  
* delta_bs ← unadjusted Black-Scholes delta  
  
# Other
  
## Markov & Martingale processes
  
### Markov process
  
The information required to calculate the price tomorrow is available in the price today.  
  
![](https://github.com/peternortonuk/peternortonuk.github.io/blob/main/images/Markov%20Property.JPG)
  
### Martingale process
  
A special case of the Markov process where the functions *f*=*g*
  
The expectation of tomorrows price is equal to the price today.
  
[http://www.deltaquants.com/markov-and-martingale-processes](http://www.deltaquants.com/markov-and-martingale-processes)
  
  
## Resources
[http://www.columbia.edu/~mh2078/ContinuousFE/BlackScholesCtsTime.pdf](http://www.columbia.edu/~mh2078/ContinuousFE/BlackScholesCtsTime.pdf)  
[http://www.columbia.edu/~mh2078/QRM/BasicConceptsTechniques.pdf](http://www.columbia.edu/~mh2078/QRM/BasicConceptsTechniques.pdf)  

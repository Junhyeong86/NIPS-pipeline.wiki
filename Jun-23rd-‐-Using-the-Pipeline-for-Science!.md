## Bi-Weekly Meeting
There were a LOT of ideas presented from the bi-weekly meeting, so right now I'm just gonna put it all down:
* The parameters at the moment are not interesting
  * Some additives, find out different ways to spice things up for the science
  * Replace the clear solution with an additive for now?
* Possibly adding more testing procedures aside from compression
  * Needs space + a code architecture that can actually implement vastly different features relatively easily (aka doesn't break the code the moment you change something)
* Post-mortem SEM capability
  * Ethan-centric, make the discard pile a bath
* Strain at 50 bar as a FALLBACK
  * The concept of bad data is essentially thrown out the window -- need to re-evaluate, well, **everything**
  * Data sent to the LLM no matter what, preDiscard and postDiscard use, good fit
    * Focus on flagging predictability rather than censoring?
  * Make up an elastic modulus if its not like that
  * Look at POROSITY, ELASTIC MOD and STRAIN AT STRESS

A lot of big changes, a lot of discussions, I'm really excited to see what's next and I may take a peek into the OpenTrons code and find out how it works, because if there's one thing I've done right it's to implement systems -- and *this* is the ultimate system. 
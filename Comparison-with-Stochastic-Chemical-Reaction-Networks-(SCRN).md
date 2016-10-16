The system is very similar. The main difference is that SCRNs use the exponential distribution in the intuitive and proper way of generating events in a Poisson process, while my model uses the exponential cumulative distribution function to establish a relationship between a quantity (of regulatory protein) and the probability of an event (a burst). Strictly speaking maybe I should no longer talk about exponential distributions but about functions mappings (sigmoids, whatever) of positive integers to a probability [0,1].

SCRNs recalculates every time the exponential distribution's parameter as concentrations change, but my model keeps the function curveness (which is what is controlled by the parameter) and calculates the probability of burst from it according to transcription factor's concentration in each time step.

So while SCRNs dynamics are characterized by continuous-time Markov process, my model's dynamic would be a is discrete Markov process.

One possible variant of my model could be to module bursts size instead of bursts frequency. If we permit burts of size zero it will turn out that we can control frequency and size at the same time

========

my model is mathematically equivalent to the SCRN's in the stochastic aspect. In my model the probability of bursting in a time step is 1 − e−λx being λ the exponential's parameter and x the quantity of regulatory protein. In SCRN's calculate λ from concentrations through formula (1) and the missing thing in my model is the calculation of λ from concentrations instead of tuning it manually (in any case concentration is already in my formula in the x term)
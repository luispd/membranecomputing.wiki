[Comparison-with-Stochastic-Chemical-Reaction-Networks-(SCRN)](Comparison-with-Stochastic-Chemical-Reaction-Networks-(SCRN))  
[Niall's-suggestions](Niall's-suggestions)  
[Open-questions](Open-questions)  

Things to review:

I've investigated a little on protein's half-life and I think the proper way to trigger the rules that degrades protein, independently of formalization is:

1- Forget all the exponential distributions stuff regarding degradation.  
2- Instead, LacI, TetR and CI's half-lifes will be parameters of the model.  
3- From [1] and [2]:  
if "t" is one protein's half life and "T" is that same protein's mean lifetime,  
T = t / ln(2)  
and the probability "p" of one protein to dissapear in one time step is  
p = 1 / T  

so the probability of a protein to be deleted from the system (i.e the probability of execution of a rule that deletes a protein) in each time step is fixed at the begining of the simulation.

I've simulated this in Java and I've observed an exponential decay curve of proteins (as expected).

sources:  
[1] http://www.sprawls.org/ppmi2/RADIOACT/#Transformation%20Constant%20%28Decay%20Constant%29  
[2] http://www.sprawls.org/ppmi2/RADIOACT/#Half-Life  
[3] http://math.ucr.edu/home/baez/physics/ParticleAndNuclear/HalfLife/halfLife.html  

Note that saying that the probability "p" of one protein to dissapear in one time step is p = 1 / T is a kind of linear approximation. Actually 1 / T = lambda, which is the decay rate, and the proper expresion for the probability of a protein to degradde after one unit time is:

p = 1-e^(-lambda)

[This](http://www.sciforums.com/showthread.php?119299-decay-constant-definition&p=2993545&viewfull=1#post2993545) post explains how this expression is obtained. The linear/non-linear issue is explained in [3]

So maybe a better approach for modeling degradation is just saying that any object (protein) can evaporate in a time step with a probability p = 1-e^(-lambda), being lamba the protein's decay rate.

If we want to keep the p system spirit this is the same as saying that the rule "A->λ; p" that degrades protein A executes in a maximally parallel manner. (This is asuming that we are now considering no more that one compartment)
# Initial Thoughts

So I was having a think and have thought of some parameters that could start up the simulation and comparison of teams.

I am assuming that for each game there is a certain probability for a team to win. This probability would be determined by comparing different statistics (these will be our parameters). We would have to determine what weight these parameters will have when calculating the probability. There is probably no right way of doing this, but we should probably analyze past championship results to determine these weights. After the probability is determined, the actual result of the simulation would be done using a random number generator.

To determine what teams we would bet for, I imagine we could run the simulation many times and get a distribution of championships won. I believe this would look like a Gaussian distribution? 

I believe the implementation of this project would be mostly around classes and objects. As it can be seen in the Parameter's section, there can be both static and evolving parameters in this simulation. The static parameters could probably be stored as variable constants in the class, and whenever you say, for example, "UCLA", it automatically loads the static parameters for UCLA. The evolving parameters can probably be handled outside the class.
To compare the teams we can maybe create some score system so that a team can have that score, which would be compared to another team's score. A public class function would probably be in charge of extracting this raw score, which could then be normalized for probability's sake through another function. 

It would be cool if we can connect some statistical mechanics to this. Maybe we can use analogs of concepts and apply them here? I have no idea about how far we can take this project, but I am excited to see!

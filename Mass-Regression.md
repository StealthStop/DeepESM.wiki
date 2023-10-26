We use a mass regression to estimate the mass of the stop in an event prior to training the binary classifiers. This value is concatenated with the other network inputs and is used as an extra input for classification. This was implemented as an attempt to inform the network about the varying kinematic behavior of the possible signal decays stemming from large difference in the hypothesized stop mass. 

The mass regression is a single layered, 200 node MLP with a single output node. All network inputs are used as inputs for the mass regression. 

We have found that a 25/1 scaling of the BCE to mass regression loss output values gives the best network performance for both mass identification and signal to background discrimination. 

Note that the truth value of the mass regression is computed using generator level information. That is, the mass computed by summing the four vectors of all decay products of the stop is used to determine the mass label for the regression. This variable is available within our inputs under the name `stop1_ptrank_mass`

The mean squared error of the predicted and observed mass is used for the mass regression loss function. 
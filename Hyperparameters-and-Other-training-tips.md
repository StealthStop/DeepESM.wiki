Other than the loss scaling hyperparamets (lambdas), the hyperparameters that have had the largest impact on the performance of the network are the learning rate and the batch size.

A slightly larger batch size of 4096 is used to improve the performance of the network in terms of closure. The learning rate we use with the ADAM optimizer is 1E-4. This has shown the greatest improvement in closure performance as the network no longer "fixates" on a singles set of bin edge choices while learning to conform to the closure equation. 

Additionally, we have noticed interesting network behavior with trainings greater than 100-200 epochs. Often the signal vs. background discrimination performance plateaus and then the shape of the background distribution is heavily dictated by the distance correlation and closure loss functions. We currently do not use early stopping due to the variability of the closure and disco losses per epoch, but one might consider implementing this with a slightly looser epsilon parameter to ensure good training length. 


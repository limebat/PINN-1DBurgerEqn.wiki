# Global Objective {#global-objective .unnumbered}

The prediction and simulation of fluid partial differential equations
(PDEs) are inherently challenging due to the nonlinear nature of the
simulations and their design. In this study, we demonstrate the
application of PINNs to the 1D Burgers' PDE to further explore the topic
of neural networks in the context of physics-informed predictions.

Direct solving of the PDE is compared and given to the resolution
methods of lines proposed by Biazar et al. [@BiazarBERGER]. The accuracy
and efficiency are directly compared to the feasibility and prediction
of the PINN [@MENG2023116172]. The direct solution is compared and
estimated from the residuals of the epochs of the machine learning
process, and the data is feed-forwarded from the PDE residuals to
epochs. The final prediction for the 1D Burgers' equation is solved and
compared to the exact solution.

![Equation](https://latex.codecogs.com/png.latex?\frac{\partial%20u}{\partial%20t}%20+%20u\frac{\partial%20u}{\partial%20x}%20=%20\nu%20\frac{\partial^20u}{\partial%20x^2})

Derived by Harry Bateman [@harryBateman1915], the solution for $f^{+}=2, f^{-}=0, c=1$ results to the following analytical
solution to the PDE.

![Equation](https://latex.codecogs.com/png.latex?u(x,t)%20=%20\frac{2}{1+e^{\frac{x-t}{\nu}}})

# Pre-processing strategem

## Standardization

Standardize the distribution of data to a mean of zero and standard
deviation of 1. Improves the model learning speed, alongside
distributing equal importance to all features.

## Normalization

Normalize the data between 0 and 1, allowing the features to not
disproportionately affect the model in bias.

## Sampling Strategies

Uniform grid is used to avoid sensitivity comparisons of non-uniform
bias grids.

# Models

## Standard unsupervised PINN

In unsupervised learning, the CNN of the model is based on PDE's without
labeled data (initial and boundary conditions for CFD applications). The
loss is only derived from the residuals to base a solution on learned
behaviors, eg. input-output pairs.

![Equation](https://latex.codecogs.com/png.latex?\mathcal{L}_{\text{PDE}}%20=%20\frac{1}{M}%20\sum_{j=1}^{M}%20\left(%20u_t(x_j,%20t_j)%20+%20u(x_j,%20t_j)%20u_x(x_j,%20t_j)%20-%20\nu%20u_{xx}(x_j,%20t

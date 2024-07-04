# PINN -- Midterm Report of Supervised and Unsupervised Predictions of 1D Burger Equation

**He. Anwen, Felicity. N, I. Aziz, William E. Zhang**

**May 2024**

## Introduction/Background

The prediction and simulation of fluid partial differential equations (PDEs) are inherently challenging due to the nonlinear nature of the simulations and their design. In this study, we demonstrate the application of PINNs to the 1D Burgers' PDE to further explore the topic of neural networks in the context of physics-informed predictions.

Direct solving of the PDE is compared and given to the resolution methods of lines proposed by Biazar et al. [1]. The accuracy and efficiency are directly compared to the feasibility and prediction of the PINN [2]. The direct solution is compared and estimated from the residuals of the epochs of the machine learning process, and the data is feed-forwarded from the PDE residuals to epochs. The final prediction for the 1D Burgers' equation is solved and compared to the exact solution.

![Equation 1](https://latex.codecogs.com/svg.latex?%5Cdisplaystyle%20%5Cfrac%20%7B%5Cpartial%20u%7D%7B%5Cpartial%20t%7D%20&plus;%20u%5Cfrac%20%7B%5Cpartial%20u%7D%7B%5Cpartial%20x%7D%20%3D%20%5Cnu%20%5Cfrac%20%7B%5Cpartial%20%5E2u%7D%7B%5Cpartial%20x%5E2%7D)

Derived by Harry Bateman [3], the solution for \( f^+ = 2, f^- = 0, c = 1 \) results in the following analytical solution to the PDE:

![Equation 2](https://latex.codecogs.com/svg.latex?%5Cdisplaystyle%20u(x,t)%20%3D%20%5Cfrac%20%7B2%7D%7B1%2Be%5E%7B%5Cfrac%20%7Bx-t%7D%7B%5Cnu%20%7D%7D%7D)

## Problem Definition and Motivation

Solving systems of turbulent flow is a persistent and challenging issue in the field of fluid dynamics. Understanding these systems is important for many problems including those in aerodynamics, fluid spray dynamics, and atmospheric modeling to name a few.

Physics-informed neural networks (PINNs) are a new way to solve tough problems that follow physical laws, especially when there is a lack of available data. To make predictions, PINNs embed prior knowledge of physical laws in the learning process. Traditional high-fidelity methods like computational fluid dynamics (CFD) or FEM are computationally expensive, but PINNs offer an alternative method that is much faster and requires less data. These methods can be applied in many real-world scenarios to make predictions and facilitate in design and decision-making processes, including problems in thermodynamics, climate sciences, and CFD. In our project, we apply PINN models to solve the 1D Burger's equation. The 1D Burger's equation is a simplification of the Navier-Stokes equation and solving this simplified system using a neural network is a preliminary step in applying machine learning methods to more complex representations of fluid dynamical systems.

## Methods

We use a Supervised Extended Physics-Informed Neural Network to solve the Burger's Equation.

### Data Pre-processing

The data is simplified from the full Burger's equation under steady propagating wave solutions [3].

![Equation 1](https://latex.codecogs.com/svg.latex?%5Cdisplaystyle%20%5Cfrac%20%7B%5Cpartial%20u%7D%7B%5Cpartial%20t%7D%20&plus;%20u%5Cfrac%20%7B%5Cpartial%20u%7D%7B%5Cpartial%20x%7D%20%3D%20%5Cnu%20%5Cfrac%20%7B%5Cpartial%20%5E2u%7D%7B%5Cpartial%20x%5E2%7D)

Which simplifies to the below expression.

![Equation 3](https://latex.codecogs.com/svg.latex?%5Cdisplaystyle%20u(x,t)%3Dc-%5Cfrac%20%7Bf%5E&plus;-%5Ef%5E-%7D%7B2%7D%5Ctanh%5Cleft%5B%5Cfrac%20%7Bf%5E&plus;-%5Ef%5E-%7D%7B4%5Cnu%20%7D(x-ct)%5Cright%5D)

For the analytical solution comparison with the extended supervised model, additional parameters of \( f^+ = 2 \), \( f^- = 0 \), and \( c = 1 \) are used to compare with the analytical solution below; the simplification with these given parameters is in accordance with Bateman's [3] solutions simplifications.

![Equation 2](https://latex.codecogs.com/svg.latex?%5Cdisplaystyle%20u(x,t)%20%3D%20%5Cfrac%20%7B2%7D%7B1%2Be%5E%7B%5Cfrac%20%7Bx-t%7D%7B%5Cnu%20%7D%7D%7D)

### Dataset Generation

The analytical training dataset included within the PDE generation of Berger's Equation via the analytical function below.

![Equation 2](https://latex.codecogs.com/svg.latex?%5Cdisplaystyle%20u(x,t)%20%3D%20%5Cfrac%20%7B2%7D%7B1%2Be%5E%7B%5Cfrac%20%7Bx-t%7D%7B%5Cnu%20%7D%7D%7D)

And the residual dataset from the PDE is generated via the function below for residual losses; this function is equivalent to the analytical solution given \( f^+ = 2 \), \( f^- = 0 \), and \( c = 1 \).

![Equation 3](https://latex.codecogs.com/svg.latex?%5Cdisplaystyle%20u(x,t)%3Dc-%
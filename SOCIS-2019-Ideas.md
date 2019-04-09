## Addition of null geodesics for Schwarzschild and Kerr Geometries.

*Mentor*: Ritwik Saha

*Difficulty* : Intermediate

*Physics Knowledge* : Basic knowledge of differential geometry, solutions of Einstein's field equation is nice to have, but not necessary

*Programming Skills* : Python

### Description

Null-geodesics is the path traced by light rays in 4-D space-time. We aim to calculate null geodesics around non-rotating (Schwarzschild) and rotating (Kerr) massive bodies given the initial conditions.

Further, it would allow us to calculate the ergosphere around a Kerr black hole. As in the trajectory of photon through space-time, the proper time remains zero, we generally have to introduce an affine parameter for the geodesic equations. Equations are generally obtained from analysis of radial and axial momentums of photon as energy and angular momentum are constants of motion in Kerr space-time.

Raytracing can also be made possible after this is implemented.

#### Some links to relevant papers :
  - https://arxiv.org/abs/1601.02063
  - https://www.aanda.org/articles/aa/abs/2004/36/aa0814/aa0814.html
  - http://www.math.mcgill.ca/gantumur/math599w17/project-kerr.pdf

### Expected Outcomes

  - Null geodesic in Kerr space-time
  - Null geodesic in Schwarzschild space-time
    - It can be implemented by creating a class inheriting from Kerr null geodesics and setting a=0. However, it would lead to unnecessary calculation and therefore, seperate Schwarzschild-Null class is necessary.
  - Plotting class for both Kerr and Schwarzschild null geodesics.
  - If possible, make the functions run on multiple cores
  - If time permits, implement Kerr-Newman time-like geodesics

## Extension of the library as a package for symbolic calculations

*Mentor*: Ritwik Saha

*Difficulty* : Beginner

*Physics Knowledge* : None

*Programming Skills* : Python

### Description

Currently, the library has functions to symbolically calculate Christoffel Symbols, Riemann Curvature Tensor from a given metric tensor using symbolic calculations library [Sympy](https://www.sympy.org/). However the functions currently resides in `utils`. However, a symbolic GR should be developed as a seperate module within the library and many other relevant quantities like Ricci Tensor, Ricci Scalar need to be added. The idea involves a fair amount of research about the commonly used quantities in GR and implementation.

### Expected Outcomes

  - Development of seperate module for symbolic calculations
  - Move existing functions from `utils`, refactor them, convert them into classes
  - Additions of new quantities like Ricci Tenssor, Ricci Scalar
  - Simplification of obtained expressions
  - Calculation of metric tensor given Ricci Tensor, Stress-Energy Tensor
  - If possible, make the functions run on multiple cores


## Visual Relativity using EinsteinPy

*Mentor* : Shreyas Bapat

*Difficulty* : Intermediate

*Programming Skills* : Python, JavaScript

### Description

The current state of EinsteinPy includes some basic plotting functions and classes like the `StaticGeodesicPlotter` and the historic and premature `ScatterGeodesicPlotter`. While the plotting module has a lot of bugs, which needs to be fixed, this project aims to introduce an interactive and dynamic plotting interface based on EinsteinPy. This also includes development of a web interface to show results.

### Expected Outcomes

  - Interactive Plotting in EinsteinPy
  - Introduction to orbit animations
  - Web App for accessing all the EinsteinPy functions

## Implementation of gravitational lensing in Schwarzschild hypersurface

*Mentor*: Bhavya Bhatt

*Difficulty* : Intermediate

*Physics Knowledge* : Basic knowledge of differential geometry and embedding hypersurface (not nessesary but would be beneficiary). Some basic understanding of numerical methods for solving differential equations like Runge-Kutta methods.

*Programming Skills* : Python

### Description

Gravitational lensing is the effect on the path of light rays caused by the spacetime curvature around a massive body. This results in the bending of light rays around the body which are perceived in the spacial components of the 4d spacetime (which is essentially the embedding hypersurface in spacial 3 dimensions).

These embedding can easily be obtained analytically for Schwarzschild geometries and can be used to model a large class of galactic optical phenomena.

Optical informations from outer space is often used to model the structure of extragalactic objects.

#### Some important books :
  - Ray Optics, Fermat's Principle, and Application to General Relativity by Volker Perlick (springer)

#### Some important video links :
  - https://www.youtube.com/watch?v=wOY5K42nsFM

### Expected Outcomes

  - Finding geodesic equations of embedding hypersurface and numerically solving them to get null trajectories of light rays.
  - Expand the functionality of an existing code for embedding hypersurface to cases below schwarzschild radius.
  - Scaling the plots to include asymtotically large radial distant points to trace the rays.
  - If possible plot these paths of light rays on the hypersurface and visualize the gravitational lensing effect.
  - If time permits, some calculations related to deviation angles in gravitational lensing can be done to ensure completeness of the module

## Adaptive Mesh Refinement for EinsteinPy

*Mentor* : Priyanshu Khandelwal

*Difficulty* : Beginner

*Programming Skills* : Python

### Description

The goal is to implement basic Adaptive Mesh Refinement (AMR) in EinsteinPy which would lay the foundation for planned future black hole simulations. Lot of open source work exists for AMR which can be used as a reference. The student should port some of the AMR techniques from these existing solutions into EinsteinPy.

### Expected Outcomes

  - Basic implementation of some AMR techniques
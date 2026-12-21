# TMA4215 Numerical Mathematics project 1

Author Herman Halvorsen Berggreen

In this project, we investigate different interpolation models.
I use simple lagrangian iinterpolation, interpolation with a radial basis function kernel.
I use equidistant nodes and chebyshev nodes, and use gradient descent to find optimal node placement.

The final product is a jupyter notebook, with code, plots and comments.

The first task I make a class functions to be able to call the lagrange polynomials later. 
Later I see that this approach is not the best. The vectorised approach is better, because then all values are computed in parallell, and we avoid slow for-loops.
There are some more errors in this projects.


Libraries used:
Numpy, matplotlib, autograd.'
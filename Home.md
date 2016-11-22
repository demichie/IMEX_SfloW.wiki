Welcome to the IMEX_SfloW wiki!

_This page in under construction._

## IMEX_SfloW - Shallow Water Finite volume solver

IMEX_SfloW is a FORTRAN90 code designed to solve a 1D shallow equations model (as presented in Kurganov and Petrova, 2007, described by a hyperbolic system of partial differential equations with relaxation and source terms. 

The model is discretized in time with an explicit-implicit Runge-Kutta method (Pareschi and Russo, 2005) where the hyperbolic part is solved explicitly and the other terms (relaxation and source) are treated implicitly. 

The finite volume solver for the hyperbolic part of the system is based on a semidiscrete central scheme and it is not tied on the specific eigenstructure of the model.

The implicit part is solved with a Newton-Raphson method where the elements of the Jacobian of the nonlinear system are evaluated numerically with a complex-step derivative technique (Martins et al., 2003).

### References

Kurganov, A. & Petrova, G. A second-order well-balanced positivity preserving central-upwind scheme for the Saint-Venant system Communications in Mathematical Sciences, International Press of Boston, 2007, 5, 133-160

Martins, J. R. R. A.; Sturdza, P. & Alonso, J. J. The complex-step derivative approximation ACM Trans. Math. Softw., ACM, 2003, 29, 245-262

Pareschi, L. & Russo, G. Implicit--explicit Runge--Kutta schemes and applications to hyperbolic systems with relaxation Journal of Scientific computing, Springer, 2005, 25, 129-155



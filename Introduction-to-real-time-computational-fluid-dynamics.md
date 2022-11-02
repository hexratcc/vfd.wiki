# Computational Fluid Dynamics (CFD)

<p align="left">
  <img src="https://media.discordapp.net/attachments/1015250933204144178/1019618782899097662/unknown.png?width=1692&height=466" />
</p>

CFD by itself is a branch of fluid mechanics that uses numerical analysis and data structures to analyze and solve problems that involve fluid flows, however, when we talk about real time CFD, we move away from numerical methods towards approximations of said methods, since traditional numerical methods tend to slow things down quite a bit. The fact that we use approximations instead of precise (or mostly precise) numerical methods does decrease the overall accuracy of the resulting simulation, making them unsuitable for applications with low levels of tolerance, but, on the other hand, makes them perfect for applications requiring high iteration counts and frequent reworks (ie. an animated movie).

## Navier-Stokes Equations

Fluids are governed by the incompressible Navier-Stokes equations, which are most often formulated in the following way: 

## ${\partial \vec{u} \over \partial t} + \vec{u} \times \nabla \vec{u} + {1 \over \rho} = \vec{g} + v \nabla \times \nabla \vec{u}$


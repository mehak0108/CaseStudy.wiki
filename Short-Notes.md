- The major difference of these formats lies in the pressure and stress tensor terms in the momentum equation. 
  - In Model A, the momentum equation is normalized by extracting the porosity, leaving a volume averaged fluid-solid interaction force. The normalized equation has the similar form as the Navier-Stokes equation except for the body force term, which can simplify the numerical implementations. 
  - Model B assumes the pressure drop is shared by the fluid phase as well as the solid phase. So both the pressure term and the stress tensor term have been averaged by porosity.
  - In contrast, Model C assumes only the fluid phase shares the pressure drop and there is no averaged porosity in front of the pressure gradient (Gidaspow, 1994, Jackson, 2000). Previous research shows Model B and Model C give similar results for fluid-solid system with mono-sized solid particles. However, for binary mixtures of particles, it was projected that there can be a significant difference between Model B and Model C

- Lagrangian description of fluid motion is based on the theory to follow a fluid particle which is large enough to detect properties. Initial coordinates at time t0 and coordinates of the same particle at time t1 have to be examined. To follow millions of separate particles through the path is almost impossible. 
- In the Eulerian method, any specific particle across the path is not followed, instead, the velocity field as a function of time and position is examined. This missile example precisely fits to emphasize the methods.
-  The Euler-Lagrange models solves the newtonian equations of motion for the particle phase and the trajectory of
each particle is tracked. The interactions between particles is treated in a hard or soft sphere
model. The hard sphere assumes the interactions between particles is instantaneous and binary
collisons, whereas in the soft sphere approach the contact forces are calculated from the overlap
between particles. The generalized Navier-Stokes equations are used to solve for the gas phase.
The Euler-Lagrange models are computationally inefficient for the simulation of large scale
reactors and Euler-Euler models are more suitable.

- Euler-Euler models assume the gas and solid phase as continuous and interpenetrating phases. The equations are the generalization of the Navier Stokes equations forinteracting continua. As the solid phase is treated as a continuous phase, closure models arerequired for the solid stress tensor and the gas-solid drag. The Euler-Euler model are feasablefor simulation of commercial scale reactors.

- ### Constitutive Relations
   -  **Gas-Particle Interaction Force** : The drag models widely used in literature are the Gidaspow model, Syamlal-O’Brien and Wen-Yu model. Wen-Yu model is applicable in dilute particle flow regime and
Gidaspow model can be used for dense regimes
   - **Particle-Particle Drag Interaction**
   - **Radial Distribution Function** : The radial distribution function g0 modifies the probability of collision between particles.
g0 is close to one (dilute particle flows) and diverges to infinity at maximum packing in dense
systems
   - **Solids Pressure** : The particle pressure need to be calculated to compute the pressure gradient term ∇psα in
the solid phase momentum equation. The solids pressure term is composed of a kinetic term
(transport) and an additional term due to particle collisions
   - **Granular Temperature** : The granular temperature of a solid phase is proportional to the kinetic energy of the
random motion of the particles
   - **Solids Shear Stresses** : The solid shear stress tensor contains the shear and bulk viscosities arising from particle momentum exchange due to translation and collision. A frictional component is also included
to account for the viscous-plastic transistion that occurs when particles of a solid phase reach
a maximum solid volume fraction.

- Gas-solid flows are present in various industrial processes such as pneumatic conveyors,
fluidized-beds, coal combustion and polymerization reactors. Due to particle-particle and
particle-wall collisions, charge develops on the particles and this phenomena is known as triboelectrification. The charged particles effect the hydrodynamics of the fluid flow and can cause
channeling in pneumatic conveyors, defluidization and reactor fouling in fluidized-bed reactors.
To describe these phenomena an electrostatic model is required and coupled with the existing
CFD multi-fluid models.<br/>
A steady,
fully developed gas-solid flow model is used and a poisson equation for the electric field is
solved. The particles were assumed to be monodisperse and a prescribed fixed charge. They
observed radial segregation of particles and compared their results with published literature.
In the present work a poisson equation for the electric potential is solved and coupled with the
multi-fluid CFD model. Time-dependent electric field is computed. The electrostatic model is
applied for a polydisperse flow with a fixed size dependent charge.
The algorithm for the coupling is as follows.
Step 1: Solve the multi-fluid model equations shown in chapter 2 at every grid point. From
the multi-fluid model we obtain the volume fractions of the gas and solid phases.
Step 2: Solve the Poisson equation (Eq. 3.11) for the electric potential using the volume
fractions of the gas and solid phases from step 1 and the user-defined specified charges.
Step 3: Evaluate the electrostatic force (Eq. 3.12) using the gradient of the electric potential.
Step 4: Add electrostatic force to each of the solid-phase momentum equations and repeat
steps 1-4 for the next iteration.
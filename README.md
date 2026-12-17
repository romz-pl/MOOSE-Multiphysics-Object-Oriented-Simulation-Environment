# MOOSE: Multiphysics Object-Oriented Simulation Environment

<table>
<tr>
<td>2023 MOOSE Workshop Part 1</td>
<td><a href="https://www.youtube.com/watch?v=QPuK6OdF2hM"><img src="./img/2023-moose-workshop-part-1.png" alt="2023 MOOSE Workshop Part 1" width="50%"></a></td>
</tr>
<tr>
<td>2023 MOOSE Workshop Part 2</td>
<td><a href="https://www.youtube.com/watch?v=JwbtDXRYPYo&t=11101s"><img src="./img/2023-moose-workshop-part-2.png" alt="2023 MOOSE Workshop Part 2" width="50%"></a></td>
</tr>
<tr>
<td>2020 MOOSE Workshop Part 1</td>
<td><a href="https://www.youtube.com/watch?v=2tJwBsYaLaI"><img src="./img/2020-moose-workshop.png" alt="2020 MOOSE Workshop" width="50%"></a></td>
</tr>
</table>

## Overview

[MOOSE](https://mooseframework.inl.gov/) is an open-source, parallel finite element framework for building simulation tools that solve coupled systems of partial differential equations. Idaho National Laboratory (INL) leads its development. Work began there in May 2008, and the project is released under the GNU Lesser General Public License (LGPL). The code is written in C++, and the source is hosted on GitHub under the `idaholab` organization.

MOOSE is a framework, not a finished simulation program. A standalone program does not come out of it by default. It is a development and run-time environment that a scientist or engineer uses to build an application for a specific problem. The INL developers often compare it to a spreadsheet: the framework does nothing useful until someone supplies the equations, and then it does the numerical work of solving them.

[MOOSE on GitHub](https://github.com/idaholab/moose)

## Motivation and Design Philosophy

Multiphysics problems, where heat transfer, fluid flow, mechanics, chemistry, and neutronics interact, have traditionally been handled by linking separate codes written by different research groups. That approach is slow, error-prone, and hard to parallelize well. MOOSE was designed to replace it with a shared ecosystem in which groups reuse common infrastructure and each contributes only the physics specific to their field.

The central idea is separation of concerns. The application developer writes the physics and material models. The framework handles mesh management, discretization, nonlinear and linear solves, parallel communication, adaptive refinement, input parsing, and output. Developers can express a problem as a set of equations and boundary conditions without writing the Newton iteration, the assembly loops, or the MPI code. INL's own material says that a project that once would have taken a team of ten people about five years could be done by three people in one year. That claim comes from a developer quoted by INL and should be read as a marketing-level example rather than a benchmark.

## Mathematical Foundation

The original rationale for MOOSE was the Jacobian-free Newton-Krylov (JFNK) method. Traditional codes often use operator splitting, solving one physics at a time and passing results between them. MOOSE instead solves all physics together in a fully coupled, fully implicit system. Newton's method linearizes the full residual, and a Krylov solver handles the linear system. In JFNK, the Jacobian is never formed explicitly. Its action on a vector is approximated by finite differences of the residual. This keeps memory use manageable for large systems and lets developers add physics without deriving and coding a full analytic Jacobian.

The solution strategy is handled through PETSc, the Portable, Extensible Toolkit for Scientific Computation. The finite element machinery and mesh handling come from libMesh, another INL-influenced library. MOOSE builds on these rather than replacing them, so its contribution is the higher-level abstraction and the infrastructure around them.

## Core Architecture

The framework is organized around a set of object types, each with a specific role. Developers subclass these types and register them with the system, and the input file determines which objects are created at run time.

**Kernels** are the heart of MOOSE, and the description "a piece of physics" is the standard one. Each kernel contributes one term to the weak form of a PDE. A diffusion equation, for example, is assembled from a diffusion kernel, and a source term from a body-force kernel. Adding a physical effect means adding a kernel.

**Boundary conditions** specify behavior on mesh boundaries, including Dirichlet, Neumann, Robin, and more specialized conditions.

**Materials** hold constitutive relations and material properties such as conductivity, elastic moduli, or equations of state. They are evaluated at quadrature points and passed to kernels.

**AuxKernels and AuxVariables** compute auxiliary fields that are derived from the solution, such as stresses computed from displacements. They are not part of the coupled solve.

**Postprocessors** reduce fields to scalars, such as total energy or maximum temperature, and can be written to output or used as controls. **VectorPostprocessors** do the same for sets of values.

**Functions** define spatially or temporally varying data, and **Executioners** control the solve, including time stepping, convergence criteria, and nonlinear and linear solver options. **Outputs** handle writing results, with formats such as Exodus, VTK, and CSV.

**Dampers, Preconditioners, Constraints,** and **Transfers** round out the system, covering solver control, linear solver setup, constraints such as contact or periodicity, and data movement between applications.

## Input File Syntax

MOOSE applications are typically driven by text input files, conventionally with a `.i` extension. The format is a block-structured hierarchy of named sections, roughly along these lines:

```
[Mesh]
  type = GeneratedMesh
  dim = 2
  nx = 50
  ny = 50
[]

[Variables]
  [u]
  []
[]

[Kernels]
  [diff]
    type = Diffusion
    variable = u
  []
[]
```

The input is parsed by a hierarchical parser known as Hit. Each object is instantiated by its `type` name, and its parameters are validated against declared defaults and constraints. This is one of the framework's more distinctive design choices. Physics configurations can be changed without recompiling, and a mistyped parameter typically produces a clear error at startup. Parameters can be documented and checked in the code itself, which supports the framework's extensive generated documentation.

## Parallelism and Scalability

MOOSE is designed for large distributed-memory machines. It uses MPI for communication and supports hybrid parallelism with threads, so a single run can span many nodes and cores. Mesh partitioning, ghosting, and data distribution are handled by the framework. The project has reported scalability to over 30,000 cores, and INL's homepage cites that figure. The developers have also written about memory and speed optimization as an ongoing effort.

Adaptive mesh refinement is supported, so the mesh can be refined where the solution changes rapidly, such as at moving fronts or cracks. This is an important part of efficient large-scale simulation, because uniform fine meshes are often too expensive.

## Multiscale and Multi-Application Capability

A distinctive feature the framework offers is the ability to run multiple simulations simultaneously at different scales and exchange data between them. These are called sub-applications, or MultiApps, and the data movement between them is handled by Transfers. A reactor-scale thermal-hydraulics model can, for example, call a fuel-pin mechanics model or a microstructure model at each point, and information passes between the levels during the solve. The original MOOSE paper highlights this as one of the framework's unique capabilities.

## Ecosystem of Applications and Modules

Much of MOOSE's value lies in the applications and modules built on it. Some well-known examples include:

- **BISON**, a fuel performance code for nuclear fuel behavior under normal and accident conditions.
- **MARMOT**, a phase-field code for irradiation-induced microstructure evolution, which can couple to BISON.
- **RELAP-7**, a next-generation systems analysis tool in the RELAP series, built on MOOSE.
- **Falcon**, under development for coupled fluid, rock, and heat processes in geothermal reservoirs, including fracture stimulation.

Official MOOSE modules cover areas such as phase-field methods, porous flow, solid mechanics, heat transfer, Navier-Stokes flow, level set methods, stochastic tools, and optimization. The module list changes over time, so the current documentation is the authoritative source. Because many groups share the same base framework, a capability developed for one application can often be reused in another without modification. Research groups can also build on each other's work in a way that would be difficult with standalone codes.

## Development Workflow and Quality Assurance

Developers typically create an application by deriving from the framework's application class and registering their custom objects. A large test suite, run through the project's TestHarness, checks correctness, regression behavior, and performance. Continuous integration keeps the codebase stable as contributions arrive. Visualization is commonly done with ParaView, which reads the framework's output formats. Documentation is generated from source-level annotations, which helps keep parameter descriptions synchronized with the code.

## Recognition and Impact

MOOSE has been recognized with an R&D 100 award, which INL cites as a 2014 win, and the project emphasizes its wide variety of applications. Its most prominent use is in nuclear engineering, supporting INL's reactor safety and fuel performance programs, but it has also been applied to geothermal energy, materials science, seismic and geomechanics problems, compressible and incompressible flow, and advanced manufacturing.

## Strengths and Limitations

The framework's strengths are its fully coupled implicit solve, its strong separation between physics and infrastructure, its scalability, its reuse across applications, and its clear input and documentation system. These make it well suited to research groups that need to build new multiphysics models quickly and reliably.

Its limitations are also real. The learning curve is steep, because effective use requires understanding finite element concepts, the object model, and sometimes the underlying PETSc and libMesh behavior. Fully coupled Newton solves can be expensive and sensitive to poor initial guesses or badly scaled variables, so practitioners put real effort into nondimensionalization and solver tuning. The framework is also oriented toward production-style finite element analysis, which makes it less natural for purely explicit, particle-based, or lattice methods. As with any large framework, a substantial amount of time goes into understanding its conventions before productive work begins.

## Where to Learn More

The official site is `mooseframework.inl.gov`, which hosts documentation, tutorials, and release notes. The source is at `github.com/idaholab/moose`. The original 2019 SoftwareX paper, "MOOSE: Enabling Massively Parallel Multiphysics Simulation" by Permann and colleagues, is the standard academic reference. Because MOOSE is actively developed, version-specific details such as module names, default solver settings, and supported platforms should be checked against the current documentation rather than taken from older sources.


# Bibliography

## Core MOOSE framework papers (SoftwareX "original software" and "software update" articles)

1. *MOOSE: Enabling massively parallel multiphysics simulation.* [SoftwareX (2020) 11, 100430](https://doi.org/10.1016/j.softx.2020.100430)
2. *2.0 – MOOSE: Enabling massively parallel multiphysics simulation.* [SoftwareX (2022) 20, 101202](https://doi.org/10.1016/j.softx.2022.101202)
3. *3.0 – MOOSE: Enabling massively parallel multiphysics simulations.* [SoftwareX (2024) 26, 101690](https://doi.org/10.1016/j.softx.2024.101690)
4. *4.0 MOOSE: Enabling massively parallel Multiphysics simulation.* [SoftwareX (2025) 31, 102264](https://doi.org/10.1016/j.softx.2025.102264)
5. *5.0 MOOSE: Enabling massively parallel multiphysics simulation.* [SoftwareX (2026) 36, 103122](https://doi.org/10.1016/j.softx.2026.103122)

## MOOSE module and application papers in SoftwareX

6. *MOOSE Navier–Stokes module.* [SoftwareX (2023) 23, 101503](https://doi.org/10.1016/j.softx.2023.101503)
7. *MOOSE Stochastic Tools: A module for performing parallel, memory-efficient in situ stochastic simulations.* [SoftwareX (2023) 22, 101345](https://doi.org/10.1016/j.softx.2023.101345)
8. *The MOOSE electromagnetics module.* [SoftwareX (2024) 25, 101621](https://doi.org/10.1016/j.softx.2023.101621)
9. *MOOSE optimization module: Physics-constrained optimization.* [SoftwareX (2024) 26, 101754](https://doi.org/10.1016/j.softx.2024.101754)

**Mentioned in references but not fully verified:**

- *Enabling scientific machine learning in MOOSE using Libtorch*, SoftwareX 23, 101489 (2023). Cited in the Torch-DPhys preprint.
- *Kokkos-MOOSE: GPU-based multiphysics simulation in the MOOSE Framework* (Choi et al.), listed as submitted to SoftwareX in 2026. It may not be published yet.

The MOOSE Thermal Hydraulics Module appeared in the search results, but it was published in the Journal of Open Source Software, not SoftwareX, so I've left it out.

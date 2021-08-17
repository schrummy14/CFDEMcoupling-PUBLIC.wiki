# Fibers in Tube Tutorial

[Home](Home)

[Installation](installation)

[Tutorial](tutorial)

![image](Images/fiberInTube.png)

## Tutorial Information

### Tutorial Location

tutorials/bonds/simpFibersInTube

### Overview

This tutorial simulates four fibers inside a confined tube. The void fraction is estimated utilizing the Imsersed Boundary method.

### Quick Start

This tutorial can be run immediantly by issuing the command

```bash
./Allrun.sh
```

## Building the Mesh

The mesh is created by using the `blockmesh` utility. The fluid domain is contained within a box with an inlet, outlet, and walls. The mesh is built by issuing the command:

```bash
blockMesh
```

The box is defined by the min/max values of:

```text
(0.00, 0.00, 0.00) to (0.01, 0.01, 0.04) meters
```

## Building the DEM

The complete DEM run is contained in the file:

```text
in.liggghts_run
```

You will need to create the post directory as the input file does not do this for you.

Four fibers are inserted into the box in a random orientation and in a random location inside of the box with a initial velocity of (0, 0, -1.0) m/s.

Output is recorded every 10,000 steps (100 ns). The following properties are recorded:

```text
id - particle id
type - atom type 
x y z - particle position
vx vy vz - particle velocity
fx fy fz - particle forces
omegax omegay omegaz - particle angular velocities 
radius - particle radius
```

## Building the CFD

### Boundary Conditions

- Inlet
  - U
    - fixed value (0.0, 0.0, 1.0) m/s.
  - Pressure (p)
    - zero gradient
- Outlet
  - U
    - zero gradient
  - Pressure (p)
    - zero gradient
- Walls
  - U
    - zero gradient
  - Pressure (p)
    - zero gradient

### Initial Conditions

- U = (0,0,0) m/s
- pressure = 100,000 Pa

There are additional variables, do not adjust these from their original settings.

### Solvers

- pressure
  - Solver = GAMG
  - Preconditioner = DIC
  - Smoother = DICGaussSeidel
- U
  - Solver = PBiCG
  - Preconditioner = DILU

## Running the Simulation

With the CFD and DEM folders set, run the simulation using:

```bash
./Allrun.sh
```

`Allrun.sh` is a utility program that should be used for all simulation cases. `Allrun.sh` sets enviromental variables and then calls the secondary script `parCFDDEMrun.sh`.

Most simulation specific variables are found in `parCFDEMrun.sh`.

```bash
headerText="What you want your header file to say"
solverName="Solver Name" # "cfdemSolverIB"
nrProcs="Number of Proccesors to use"
machineFileName="none"   # yourMachinefileName | none
debugMode="give extra info" # on | off| strict
```

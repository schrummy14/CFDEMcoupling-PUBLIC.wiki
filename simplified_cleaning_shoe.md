# Simplified Cleaning Shoe Tutorial

[Home](Home)

[Installation](installation)

[Tutorial](tutorial)

## Building the Mesh

### Prebuilt Mesh

A previously build mesh is available if you would simply like to build and continue.

```bash
gmsh -3 -format msh 
```

### Building Your Own Mesh

1) Open GMSH
2) Using the picute below, add in your control points.
   1) This can be done either in the .geo file that is created
   2) Or you can use the gui to add each dot
3) Create a boundary from your points
4) Create a surface from your boundary
5) Extrude your surface to create a 3d object
6) Add physical surfaces

## Building the DEM

## Building the CFD

## Running the Simulation

Welcome to the seacas wiki!

 * [Parallel-ID-Issues](https://github.com/SandiaLabs/seacas/wiki/Parallel-ID-Issues) ID Mapping issues in parallel 
 * [How Do I](https://github.com/SandiaLabs/seacas/wiki/How-Do-I).  A few examples of what code and command to use to accomplish certain tasks.  (Not much yet)
 * [Python Examples](https://github.com/SandiaLabs/seacas/wiki/Python-Examples)
 * [Exodus Fortran Strangeness](https://github.com/SandiaLabs/seacas/wiki/Exodus-Fortran-Strangeness)
 * [Exodus Capacity](https://github.com/SandiaLabs/seacas/wiki/Exodus-Capacity)

## Recent extensions to Exodus format
 * [ ] [Enhanced Field Metadata](https://github.com/sandialabs/seacas/wiki/Enhanced-Field-Metadata-(was-Discontinuous-Galerkin)) 
   * Previously named "Discontinuous-Galerkin"
   * This also includes the "Non-scalar fields – Displacement is a vector; Stress is a symmetric tensor.  Currently done via naming conventions" extension. 
 * [x] [Assemblies](https://github.com/SandiaLabs/seacas/wiki/Assemblies) Also known as _Groups_ [Implemented]
 * [x] [Blobs -- Arbitrary storage of "Binary Large Objects"](https://github.com/SandiaLabs/seacas/wiki/Blobs) [Implemented]
 * [x] [Entity Attributes](https://github.com/SandiaLabs/seacas/wiki/Entity-Attributes) Arbitrary “provenance” or annotation data on entities and fields. [Implemented]
 * [x] [Compression](https://github.com/SandiaLabs/seacas/wiki/Compression)
 * [x] [Dynamic Topology](https://github.com/SandiaLabs/seacas/wiki/Dynamic_Topology)
   * [Adding support for change_sets (groups) to SEACAS applications](https://github.com/SandiaLabs/seacas/wiki/Supporting-Change-Sets)


## Potential extensions to Exodus format
 * [Units / Dimensions](https://github.com/SandiaLabs/seacas/wiki/Units-Dimensions) 
 * [x] [Separate Transient](https://github.com/SandiaLabs/seacas/wiki/Separate-Transient) Separation of transient data from the mesh data—useful for Burst Buffer or other output methods; possibly for topology changes. [Experimental implementation currently in IOSS]
 * [Geometry Association](https://github.com/SandiaLabs/seacas/wiki/Geometry_Association)
 * [Block-Dominant Models](https://github.com/SandiaLabs/seacas/wiki/Block-Dominant) 
   * (node block per element block with explicit contiguous node lists between blocks)
 * Integer field data – Currently handled by conversion to/from double floating point data.  OK up to about 53-bits, but won’t work for larger integers
 * Structured Mesh storage; Hybrid (structured / unstructured) mesh.

Evolutionary instead of Revolutionary – Better to evolve current format in a hopefully backward-compatible manner instead of coming up with a new format which is “Exodus III” and would require translators back and forth and creation of completely new toolset…

Perhaps native mapping down to HDF5 instead of to NetCDF (Not sure of this since there are benefits having NetCDF layer).

## IOSS Enhancements
 * Read M files on N mpi ranks.  
   * Useful for postprocessors with M >> N typically.
   * Also useful for restarting a run that used FPP on a different number of ranks M != N
   * Use HDF5's [Subfiling](https://www.hdfgroup.org/wp-content/uploads/2022/09/HDF5-Subfiling-VFD.pdf) Started looking at this here: [Subfiling](https://github.com/sandialabs/seacas/wiki/Subfiling)


## [Developer-Oriented things](https://github.com/sandialabs/seacas/wiki/Developer%E2%80%90Oriented)
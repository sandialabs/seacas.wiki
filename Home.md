Welcome to the seacas wiki!

 * [Parallel-ID-Issues](https://github.com/gsjaardema/seacas/wiki/Parallel-ID-Issues) ID Mapping issues in parallel 
 * [How Do I](https://github.com/gsjaardema/seacas/wiki/How-Do-I).  A few examples of what code and command to use to accomplish certain tasks.  (Not much yet)
 * [Python Examples](https://github.com/SandiaLabs/seacas/wiki/Python-Examples)
 * [Exodus Fortran Strangeness](https://github.com/gsjaardema/seacas/wiki/Exodus-Fortran-Strangeness)
 * [Exodus Capacity](https://github.com/gsjaardema/seacas/wiki/Exodus-Capacity)

## Recent extensions to Exodus format
 * [x] [Assemblies](https://github.com/gsjaardema/seacas/wiki/Assemblies) Also known as _Groups_ [Implemented]
 * [x] [Blobs -- Arbitrary storage of "Binary Large Objects"](https://github.com/gsjaardema/seacas/wiki/Blobs) [Implemented]
 * [x] [Entity Attributes](https://github.com/gsjaardema/seacas/wiki/Entity-Attributes) Arbitrary “provenance” or annotation data on entities and fields. [Implemented]

## Potential extensions to Exodus format
 * [x] [Separate Transient](https://github.com/gsjaardema/seacas/wiki/Separate-Transient) Separation of transient data from the mesh data—useful for Burst Buffer or other output methods; possibly for topology changes. [Experimental implementation currently in IOSS]

 * [Discontinuous Galerkin](https://github.com/gsjaardema/seacas/wiki/Discontinuous-Galerkin)
 * [Units / Dimensions](https://github.com/gsjaardema/seacas/wiki/Units-Dimensions)
 * [Block-Dominant Models](https://github.com/gsjaardema/seacas/wiki/Block-Dominant) 
   * (node block per element block with explicit contiguous node lists between blocks)
 * [Geometry Association](https://github.com/gsjaardema/seacas/wiki/Geometry_Association)
 * [Dynamic Topology](https://github.com/gsjaardema/seacas/wiki/Dynamic_Topology)

 * Non-scalar fields – Displacement is a vector; Stress is a symmetric tensor.  Currently done via naming conventions. 
   * See [Discontinuous Galerkin](https://github.com/gsjaardema/seacas/wiki/Discontinuous-Galerkin)
 * Integer field data – Currently handled by conversion to/from double floating point data.  OK up to about 53-bits, but won’t work for larger integers
 * Structured Mesh storage; Hybrid (structured / unstructured) mesh.

Evolutionary instead of Revolutionary – Better to evolve current format in a hopefully backward-compatible manner instead of coming up with a new format which is “Exodus III” and would require translators back and forth and creation of completely new toolset…

Perhaps native mapping down to HDF5 instead of to NetCDF (Not sure of this since there are benefits having NetCDF layer).

## IOSS Enhancements
 * Read M files on N mpi ranks.  
   * Useful for postprocessors with M >> N typically.
   * Also useful for restarting a run that used FPP on a different number of ranks M != N

### Developer-Oriented Things
 * Codespell: `codespell -I codespell-ignore.txt --skip="*.eps,*.pdf,*.png,*.cgns,*.g"`
 * Coverity: `git checkout coverity; git merge master; git push; git checkout master`
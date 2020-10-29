### (Also non scalar fields or "higher-order" fields)

### Comments/Discussion from 09/15/202 Meeting --
* Need description of what the basis functions are...
  * Order may be important (maybe guess from count)
  * Describe type for interpolation -- lagrange/bezier/legendre polynomials/
  * Describe what this type of function means...
  * Example: https://docs.trilinos.org/dev/packages/intrepid/doc/html/classIntrepid_1_1Basis__HCURL__HEX__I1__FEM.html, https://docs.trilinos.org/dev/packages/intrepid/doc/html/classIntrepid_1_1Basis.html, https://docs.trilinos.org/dev/packages/intrepid/doc/html/basis_page.html

### Basis Definition (per element block): HGRAD_QUAD_C2_FEM Example:
|   DoF   |            | DoF definition |              |              |        |       |      |
|:-------:|:----------:|:--------------:|:------------:|:------------:|-------:|------:|-----:|
| ordinal | subc dim   | subc ordinal   | subc DoF ord | subc num DoF |   &xi; |  &eta;|&zeta;|
| 0       | 0          | 0              | 0            | 1            |  -1.0  | -1.0  | 0.0  |
| 1       | 0          | 1              | 0            | 1            |   1.0  | -1.0  | 0.0  |
| 2       | 0          | 2              | 0            | 1            |   1.0  |  1.0  | 0.0  |
| 3       | 0          | 3              | 0            | 1            |  -1.0  |  1.0  | 0.0  |
| 4       | 1          | 0              | 0            | 1            |   0.0  | -1.0  | 0.0  |
| 5       | 1          | 1              | 0            | 1            |   1.0  |  0.0  | 0.0  |
| 6       | 1          | 2              | 0            | 1            |   0.0  |  1.0  | 0.0  |
| 7       | 1          | 3              | 0            | 1            |  -1.0  |  0.0  | 0.0  |
| 8       | 2          | 0              | 0            | 1            |   0.0  |  0.0  | 0.0  |
| MAX     | maxScDim=2 | maxScOrd=3     | maxDfOrd=0   | -            |        |       |      |

 * `DoF ordinal` is not stored -- implicit numbering
 * `subc dim`: dimension of the subcell associated with the specified DoF ordinal -- 0 node, 1 edge, 2 face
 * `subc ordinal`: ordinal of the subcell relative to its parent cell -- 0..n for each ordinal with the same `subc dim`
 * `subc DoF ordinal`: ordinal of the DoF relative to the subcell
 * `subc num DoF`: cardinality of the DoF set associated with this subcell.
 * &xi;, &eta;, &zeta; -- Parametric coordinate location of the DoF (Only first `ndim` values are valid)

### Potential Exodus/NetCDF CDF Representation:
 * Entity attribute on an element block:
   * Basis:name, text
   * Basis:num_dof, scalar (or cardinality?)
   * Basis:subc_dim, vector of size num_dof integers
   * Basis:subc_ordinal, vector of size num_dof integers
   * Basis:subc_dof_ordinal, vector of size num_dof integers
   * Basis:subc_num_dof, vector of size num_dof integers
   * Basis:xi, vector of size num_dof doubles
   * Basis:eta  (if 2D/3D), vector of size num_dof doubles
   * Basis:zeta (if 3D), vector of size num_dof doubles
   * Do we need `type` or `degree` or parse from name:
     * HCURL_TRI_I1_FEM -- type=FEM, degree=1
     * HGRAD_WEDGE_C2_FEM -- type=FEM, degree=2

As an example, assume `HCURL_TRI_I1_FEM` basis being used on an element block of triangles:
```properties
        int64 connect1(num_el_in_blk1, num_nod_per_el1) ;
                connect1:elem_type = "tri4" ; // Current Exodus
                connect1:Basis@name = "HCURL_TRI_I1_FEM" ; 
                connect1:Basis@num_dof = 3 ;
                connect1:Basis@subc_dim = 1, 1, 1 ;
                connect1:Basis@subc_ordinal = 0, 1, 2 ;
                connect1:Basis@subc_dof_ordinal = 0, 0, 0 ;
                connect1:Basis@subc_num_dof = 1, 1, 1 ;
                connect1:Basis@xi = 0.5, 0.5, 0.0 ;
                connect1:Basis@eta = 0.0, 0.5, 0.5 ;
```

### Notes...
  * Eric -- Typically cell - HGRAD, edge - HCURL, and face - HDIV
  * Possibly look at what Visit does...

### WORK IN PROGRESS -- DON'T MAKE ANY DECISIONS BASED ON WHAT IS BELOW...

* Need to support representing fields of size `num_basis_points` by `num_element_in_block` at each timestep.
  * The `num_basis_points` will be consistent for a block, but can be different for different blocks.
* Can also use to store fields at quadrature points?
* Easiest modification is to store `num_basis_points` separate fields as normal element fields.
  * This has problems of ordering -- which field corresponds to which basis point
    * can use convention of field name suffix [0..num_basis_points)
* Could create multi-component field (`num_basis_points` by `num_element_in_block`)
  * How are these distinguished from "normal" exodus fields (1 x `num_element_in_block`)
  * A proposed extension is to support "higher-order" fields (vector, sym_tensor, tensor, ...) which this is a step towards.
  * Flesh out extension so API doesn't have multiple changes...
  * What is the interleave for this:
    * all values for element 1, all values for element 2, ...
    * all element values for basis point 1, all element values for basis point 2, ...
    * The second ordering makes it easier to modify exodus and is probably better for apps?

* Option 1:  
  * Fields are stored in the same manner as current exodus
  * There is additional metadata which groups fields together and indicates how fields relate to each other.
  * For example, for a scalar field `Temperature` with 3 basis points, we would store `Temperature_1`, `Temperature_2`, and `Temperature_3` as normal fields.
  * Each field would have metadata or attribute which indicates the "base name" (Temperature), number of components, and which component this field is.  E.g., `Temperature_1` would have attributes `base_name: Temperature`, `component_count: 3`, `component_index: 1`
    * Could also include parametric location of basis / quadrature point  `parametric_location: -1, 1, 1`
  * There would be an API function which would return this information for each entity.
    * Number of `fields`
    * For each field, return a structure defining:
      * Base field name
      * Number of components
      * Name of each component field in correct order (Is storage allocated by callee, or by api function...)
      * [?] Parametric location of each component (Is storage allocated by callee, or by api function...)
   * How are "composite fields" handled -- 3D vector at each basis point or quadrature point:
     * A vector field `Velocity` with component fields `Velocity_X`, `Velocity_Y`, and `Velocity_Z`
     * This field exists at each of 3 basis points...  `Velocity_X_1`, `Velocity_Y_1`, `Velocity_Z_1`, ..., `Velocity_Z_3`
     * Does the `Velocity_X_1` field return a component count of 3 or 9 and is the base name `Velocity` or `Velocity_X`
       * If the base name is `Velocity_X`, then there is no place to store an attribute to recover the `Velocity` field unless there is additional metadata stored somewhere for that purpose.
       * Maybe there is something similar to the assembly structure which stores the field hierarchy.  Disadvantage is that it needs to be done for each entity, so lots of metadata.
     

### CDF Representation
```c
        # Velocity_X_1, Velocity_Y_1, Velocity_Z_1, Velocity_X_2, ..., Velocity_Z_3 
        double vals_elem_var7eb1(time_step, num_el_in_blk1) ;
             vals_elem_var7eb1:name = "Velocity_X_1" ;
             vals_elem_var7eb1:base_name = "Velocity" ;
             vals_elem_var7eb1:component_count = 9 ;
             vals_elem_var7eb1:component_index = 1 ;
```

Or, should the attributes more fully describe the composite field:

```c
        # Velocity_X_1, Velocity_Y_1, Velocity_Z_1, Velocity_X_2, ..., Velocity_Z_3 
        double vals_elem_var7eb1(time_step, num_el_in_blk1) ;
             vals_elem_var7eb1:name = "Velocity_X_1" ;
             vals_elem_var7eb1:base_name = "Velocity" ;
             vals_elem_var7eb1:order = 2 ;  // Composite
             vals_elem_var7eb1:component_count = 3,3 ; // First is X,Y,Z second is the 1,2,3
             vals_elem_var7eb1:component_index = 1,1 ;
```

Could also more fully describe the "storage type(s)" of the field

```c
        # Velocity_X_1, Velocity_Y_1, Velocity_Z_1, Velocity_X_2, ..., Velocity_Z_3 
        double vals_elem_var7eb1(time_step, num_el_in_blk1) ;
             vals_elem_var7eb1:name = "Velocity_X_1" ;  // Not sure this should be there since duplicates existing element variable names...
             vals_elem_var7eb1:base_name = "Velocity" ;
             vals_elem_var7eb1:component_count = 3,3 ; // First is X,Y,Z second is the 1,2,3
             vals_elem_var7eb1:component_index = 1,1 ;
             vals_elem_var7eb1:storage_type = "Vector3D, Basis3" ;  // Tensor, SymTensor, Quaternion, Count, Quadrature, ...
             vals_elem_var7eb1:storage_type = "EX_VECTOR_3D, EX_BASIS" ; // Alternative with pre-defined types...
```
There can be an API function which will return the number of "top-level" fields on the entity.  (The current API will still return all of the low-level fields and their names).  A second API function will return either an array of structures describing each top-level field or an individual top-level field.  Structure will be something like:

```c
typedef struct ex_field
{
  int   index;  // 0-based, can be used to retrieve a specific field ?
  char *base_name; // Memory provided by application or by library?
  int   component_count[MAX_FIELD_DEPTH];
  int   storage_type[MAX_FIELD_DEPTH]; // EX_VECTOR_3D, EX_TENSOR33, EX_BASIS, EX_QUADRATURE, EX_USER
} ex_field;
```

Internally, the exodus library will maintain a mapping which lets it efficiently access the fields corresponding to each component of the "top-level" field.  
* This could probably be provided in the `ex_field` struct, but then that would mean the user would have to allocate additional memory for that storage.  
* The library *could* build that structure internally and then return a pointer to it for use by the application which would eliminate all memory allocation issues...  (This looks like a good idea; investigate further)
* Is there a way to indicate any common fields across different entities (The same top-level field exists on element blocks 1, 3, 5, 9)...
* API Function will permit accessing all data in the field, or a particular component.
  * Interleave would be all of each component (all X, all Y, all Z; not x1, y1, z1, x2, y2, z2, ..., xn, yn, zn)

### Storage Type
* Predefined symbols `EX_FIELD_VECTOR` or `EX_FIELD_VECTOR_3D` that indicate which field is being stored.
* Do we need the component count `VECTOR_3D` vs `VECTOR`.  Can possibly get the information from the component count, but may be ambiguous in the symmetric or anti-symmetric tensor cases.
* Probably best to fully specify field names -- `EX_VECTOR_3D`
* Alternative is to just use strings.  Easier to extend, but also ambiguous...


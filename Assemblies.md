## Motivation
The primary entity in an exodus model is the element block which describes  a collection of one or more elements of homogenous topology (i.e., all hexes or all tets or all quads). The model also contains nodes, and various node, edge, face, element sets and blocks; however, the element block is the primary grouping mechanism.  

As model complexity increases, a mesh (or exodus model) can contain hundreds to thousands of element blocks.  As geometric model complexity increases, it may be necessary to split geometric volumes include multiple "meshable volumes" each of which becomes an individual element block.  It can become very difficult for an analyst to remember the mapping from element block back to geometric volume.

Another issue is that any model or assembly hierarchy in the original solid model or geometry is lost in the exodus file where there is simply a bunch of element blocks. 

The `group` concept described herein is an attempt to solve both of these issues in the exodus model.  A group will be a homogenous collection of one or more element blocks OR one or more groups.  Note that a mixed collection of element blocks AND groups is not allowed. [may be relaxed depending on representation chosen in file].  A group cannot contain itself, either directly or indirectly. 

A group will have:
* Member list. Either:
  * list of element blocks belonging to group
  * list of groups belonging to group.
* unique id (required)
* unique name (required)
* one or more named floating point attributes (optional)
  * attribute is a single value per group, not a value for each entity in the group?
* transient data, one or more real variables which are output on each timestep. (optional)
  * The variables can be unique to a specific group
  * Not all variables must be on all groups.
  * Value is per group, not per entity in the group. Reduction variable
  * [future] Also add _reduction variables_ to other blocks and sets.

_Note that although the `group` feature will represent a directed acyclic graph of groups / element blocks, the exodus file might not know how to manipulate this graph or do any queries based on the graph. Exodus might not know about parent-child relations or roots or leaves of the tree/graph.  The structure of this graph; however, will be able to be constructed based on the data stored in the file._

_Note that, conceptually, there is a "global group" which contains all element blocks in the model.  The current "global variables" are in essence the reduction variables for this global group.  Not sure yet if this provides any benefit in the implementation..._

## Undecided
* Can a group or element block be in more than one group.  Is this a tree or a graph?
* Is there a benefit to supporting non-homogenous groups -- containing BOTH groups and element blocks.
* Do we need to include other entity types (node sets, side sets, ...) in the groups [I would prefer just element blocks]

## API

### Determine number of groups on an exodus file:
`int num_groups = ex_inquire_int(exoid, EX_INQ_GROUP);`

### Define number of groups which will be defined in an exodus file:
The `ex_init_params` struct will be extended with an additional field `int64_t num_groups;`
The call to the `ex_put_init_ext()` function with that struct will then define the number of groups.

_Note that possible that an older code will not know about added argument and therefore not initialize it so possible that uninitialized value will result in large number of unintended groups.  Maybe add a function which enables use of groups (and future extensions).  If not set, then the group field is ignored..._

### Get / Put names of all groups or an individual group:
May only be called after call to `ex_put_init_ext()` for output file.
* `ex_put_name(exoid, EX_GROUP, group_id, name);`
* `ex_put_names(exoid, EX_GROUP,  names[]);`
* `ex_get_name(exoid, EX_GROUP, group_id, name);`
* `ex_get_names(exoid, EX_GROUP,  names[]);`

### Define and output group
```c
typedef struct ex_group
{
  int64_t        id;
  char           *name;
  ex_entity_type type; /* EX_ELEM_BLOCK or EX_GROUP */
  int64_t        entity_count;
  void_int       *entity_list;
} ex_group;

ex_put_group(exoid, ex_group group);
ex_put_groups(exoid, num_group, ex_group *groups);
```

Defines and outputs a group with id `id` and name `name` consisting of `entity_count` entities of type `entity_type` (EX_GROUP or EX_ELEM_BLOCK).  The list of `entity_count` entities is given by the ids in `entity_id_list`.

```c
   ex_init_params init;
   init.num_group = 3;
   ex_put_init_ext(exoid, init);

   /* conceptual; not real C code */
   ex_group group[3];
   group.id = {11, 22, 3};
   group.name = {"Fred";
   group.type = {EX_ELEM_BLOCK, EX_ELEM_BLOCK, EX_GROUP};
   group.entity_count = {2, 2, 2};
   group[0].entity_list = {10, 20};
   group[1].entity_list = {30, 40};
   group[2].entity_list = {11, 22};
   ex_put_groups(exoid, 3, group);
```

### Read group
`ex_get_group(exoid, 
### Define/Query group attributes and attribute names
### Read/Write group attribute

### Define number of variables on a group
### Define names of variables on a group
### Query number of variables on a group
### Query names of variables on a group
### Write data for group variable(s) at a time step
### Read data for group variable(s) at a time step


## CDF Representation options
```properties
dimensions:
	num_group = 3 ;
	num_group_members = 11 ; # num_group + num_elem_blk

variables:
	int group(num_group, num_group_members) ;
	char name_group(num_group, len_name) ;
		name_group:_FillValue = "" ;
	# Option 1 -- group vars per group per variable
	# + Can specify only vars that exist on a group
	# + best granularity for type, dimension, unit [if ever supported in exodus]
	# - Verbose O(#group * #var) variables
	# - small output size -- double / timestep
	double vals_group_var1g1(time_step) ;
	double vals_group_var2g1(time_step) ;
	double vals_group_var3g1(time_step) ;
	double vals_group_var1g2(time_step) ;
	double vals_group_var3g2(time_step) ;
	double vals_group_var1g3(time_step) ;
	double vals_group_var2g3(time_step) ;

	# Option 2 -- group vars blob of all vars on all groups -- zero-fill if not valid for particular group
	# - Data for a variable even if doesn't exist on a specific group
	# + Compact O(1) variable
	# - All vars on all groups are of same type, dimension, unit [if ever supported in exodus]
	# + largest output size -- num_var * num_group doubles / timestep
	double vals_group(time_step, num_group, num_var) ;

	# Option 3 -- group vars -- all vars on a particular group.
	# + Can specify only vars that exist on a group
	# - All vars are of same type, dimension, unit [if ever supported in exodus]
	# + can have different variables on each group
	# o Somewhat Compact O(#groups) variables
	# o smallish output size -- num_var / timestep
	double vals_group1(time_step, num_vars_group1) ;

	# Option 3 -- group vars -- all vars on a particular group.
	# + Can specify only vars that exist on a group
	# + var for all groups are of same type, dimension, unit [if ever supported in exodus]
	# o Somewhat Compact O(#groups) variables
	# o smallish output size -- num_group / timestep
	double vals_group_var1(time_step, num_groups) ;

# How do we represent a group in the file:
# Note that groups are homogenous, so members are either all element blocks or all groups
# 1. Define each group individually.  Either a set of element blocks or a set of groups

	int group1(num_elem_blk) ;
	    group1:name = "Fireset" ;
	    group1:type = "element" ;

	int group2(num_group) ;
	    group2:name = "Stronglink" ;
	    group2:type = "group" ;
	    
# 2. Define all groups at one time.
#    + can access all groups and all group names with single calls
     	int group(num_group, num_group_members) ;  # `num_group_members = num_group + num_elem_blk`
        char group_names(num_group, len_name) ;
```
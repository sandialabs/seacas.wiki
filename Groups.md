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
  * [todo] is attribute a single value per group, or a value for each entity in the group?
* transient data, one or more real variables which are output on each timestep. (optional)
  * The variables can be unique to a specific group
  * Not all variables must be on all groups.

Note that although the `group` feature can represent a directed acyclic graph of groups / element blocks, the exodus file might not know how to manipulate this graph or do any queries based on the graph. Exodus might not know about parent-child relations or roots or leaves of the tree/graph.  The structure of this graph; however, will be able to be constructed based on the data stored in the file.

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

### Get / Put names of all groups or an individual group:
May only be called after call to `ex_put_init_ext()` for output file.
* `ex_put_name(exoid, EX_GROUP, group_id, name);`
* `ex_put_names(exoid, EX_GROUP,  names[]);`
* `ex_get_name(exoid, EX_GROUP, group_id, name);`
* `ex_get_names(exoid, EX_GROUP,  names[]);`

### Define a group

### Output a group

### Query a group

### Read group membership

### Define/Query group attributes and attribute names
### Read/Write group attribute

### Define number of variables on a group
### Define names of variables on a group
### Query number of variables on a group
### Query names of variables on a group
### Write data for group variable(s) at a time step
### Read data for group variable(s) at a time step


## CDF Representation options
```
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
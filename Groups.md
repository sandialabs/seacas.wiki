# API
`int num_groups = ex_inquire_int(exoid, EX_NUM_GROUP);`

# CDF Representation options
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
* Need a field of size `num_basis_points` by `num_element_in_block` at each timestep.
* Can also use to store fields at quadrature points?
* Easiest modification is to store `num_basis_points` separate fields as normal element fields.
  * This has problems of ordering -- which field corresponds to which basis point
  * can use convention of field name suffix [0..num_basis_points)
* Could create multi-component field (`num_basis_points` by `num_element_in_block`)
  * How are these distinguished from "normal" exodus fields (1 x `num_element_in_block`)
  * A proposed extension is to support "higher-order" fields (vector, sym_tensor, tensor, ...) which this is a step towards.
  * Flesh out extension so API doesn't have multiple changes...
* IOSS should already be able to support either mode.

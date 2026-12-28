Fix `wp.utils.graph_coloring_assign()` and `wp.utils.graph_coloring_balance()` ignoring the strides of `node_colors`,
which overwrote neighboring memory when given a view such as `colors[:, 0]`.

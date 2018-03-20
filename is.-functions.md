## is.cgraph(graph)
Returns whether or not `graph` is a causality-graph in the sense that `class(graph)` contains "causality-graph"
## is_valid_cgraph(graph)
Checks to following things:
1. The `adjacencies` is correct based off `edges`
2. Every node in `adjacencies` and `edges` shows up in  `nodes`
2. The graph is simple

## is.directed(cgraph)
Returns true if the only edge type in `cgraph` is `-->`. Else, return false.

## is.nonlatent(cgraph)
Returns true if `cgraph` only contains [[nonlatent edge types|causality-graphs#nonlatent-causal-model-edge-types]]. Else, return false.
## is.latent(cgraph)
Returns true `cgraph` if only contains [[latent edge types|causality-graphs#latent-causal-model-edge-types]]. Else, return false.
## is.cyclic(cgraph)
Returns true if `cgraph` is cyclic. Currently, this function is bugged. Only applicable to nonlatent models.
## is.dag(cgraph)
Returns whether or not `cgraph` is a causality-dag in the sense that `class(cgraph) =  .CLASS_DAG`
## is.pdag(cgraph)
Returns whether or not `cgraph` is a causality-pdag in the sense that `class(cgraph) =  .CLASS_PDAG`
## is.pattern(cgraph)
Returns whether or not `cgraph` is a causality-pattern in the sense that `class(cgraph) =  .CLASS_PATTERN`
## is.pag(cgraph)
Returns whether or not `cgraph` is a causality-pag in the sense that `class(cgraph) =  .CLASS_PAG`
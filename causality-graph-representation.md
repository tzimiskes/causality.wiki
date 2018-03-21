# The core structure of the causality package: causality-graph

The core structure of the `causality` package is "causality-graph", or cgraph for short. This page explains some of the mathematical background on causal graphs, and then defines the "causality-graph" representation of causal graphs, as well as related (sub)structures.


## Some mathematical background
An _(undirected) graph_  is typically defined as a list of a set of vertices, V , and a set of edges, E, where the elements of E are 2 element subsets of V. 

_Directed graphs_ turn the elements of E into lists instead of subsets, so that the direction of the edge can be represented by the order in which each vertex appears.

Causal graphs are (at least somewhat) directed, as directionality usually indicates causation in everyday usage, as in `Smoking --> Cancer`.

_Simple graphs_ add the following restrictions:
1. There cannot be an edge, E = {X, X}, where X is a vertex in V
2. If E1 is an edge, then there cannot be an edge, E2, such that E1 = E2

Causal graphs are simple graphs, as self loops like `Cancer --> Cancer` are somewhat difficult to interpret, and duplicate edges like `Smoking --> Cancer`, `Smoking --> Cancer` do not not make sense in a causal model, as they are redundant.



Now one can use directed simple graphs as a causal model, but researchers in causal graphical models discovered that purely directed graphs are not sufficient due to the idea of "statistical indistinguishable" graphs. 

In short, recall the trite adage that "correlation does not imply causation." A completely directed causal model does not allow for this fact of life to be represented. This also ignores the role latents (also known as hidden, exogenous, unknown etc) could play in confounding the relationships between non-latent variables in the causal model. Hence, a richer set of edge types is needed to be able to represent causal graphs effectively. The various edge types for latent/nonlatent models are listed below:

### Nonlatent Causal Model Edge Types
* `-->`
* `---`

### Latent Causal Model Edge Types
* `-->`
* `++>`
* `~~>`
* `o->`
* `o-o`

Detailed and formal discussions on all the topics covered can be found in the references.
## The causality-graph structure
Now, some R related information!


A causality-graph consists of three things
* `nodes`: a character vector of the nodes of the in the causal graph
* `adjacencies` a list of character vectors that contain the adjacencies of each node
* `edges` a n x 3 character matrix which represents the edges in a causal graph in the form (from, to, edge)

Technically, `adjacencies` is redundant and primarily exists because the genesis of the `causality` package was to do simulation studies on causal discovery algorithms in R. Perhaps this will be removed in the future, but `adjacencies` is also used in certain algorithms when we want to know whether two nodes are adjacent and we don't need information about how that are adjacent. 

The valid edge types in 'edges' are the union of edge types in NLCM/LCMs described the the section above.
A fun wrinkle in the way causality-graphs represent edges is that the the edges `(X1, X2, ---)` and `(X1, X2, o-o)` are ambiguous. `(X1, X2, ---) = (X2, X1, ---)`,  and `(X1, X2, o-o) = (X2, X1, o-o).`
The extra fun wrinkle is that there is not a way to represent this ambiguity in memory in the current data structure (a matrix). This is a source of many bugs, and when writing code that makes of causality-graphs it is **important to think about this** wrinkle, particularly on the C level.

You might be thinking, "That's annoying why did you pick a data structure that forces you to do these checks?"
Great question! I strongly suspect that ultimately storing the data in this way will result in the fastest algorithms, and I would like to reiterate that this is more annoying on the C level, as opposed to the R. There R (lol) advantages to high level programming languages, after all.

An R object, `graph`, with the attribute causality-graph is guaranties the following result
```R
is.cgraph(graph) == TRUE
is_valid_cgraph(graph) == TRUE
```
Strictly speaking, if a user labels something a causality-graph, `is_valid_cgraph` might not return true, if this library labels something a causality-graph, it is.

## causality-dag
A causality-dag is a causality-graph that is directed and is acyclic. That is, the following functions are are guarantied to have the following results
```R
is.cgraph() == TRUE
is_valid_cgraph(graph) == TRUE
is.directed == TRUE
is.nonlatent == TRUE
is.latent == TRUE 
is.cyclic == FALSE 
```
## causality-pattern
```R
is.cgraph() == TRUE
is_valid_cgraph(graph) == TRUE
is.nonlatent == TRUE
is.cyclic == FALSE 
```
## causality-pdag
```R
is.cgraph() == TRUE
is_valid_cgraph(graph) == TRUE
is.nonlatent == TRUE
is.cyclic == FALSE 
```
## causality-pag
There isn't really support for latent variable models, yet but the class exists

```R
is.cgraph() == TRUE
is_valid_cgraph(graph) == TRUE
is.latent == TRUE
```


## Internal class names
If you read the code, and see something like below, note that behind the scenes class labels are contained in contained `cgraph.R` 
```R
.CGRAPH_CLASS  <- c(                     "causality-graph")
.DAG_CLASS     <- c("causality-dag"    , "causality-graph")
.PDAG_CLASS    <- c("causality-pdag"   , "causality-graph")
.PATTERN_CLASS <- c("causality-pattern", "causality-graph")
.PAG_CLASS     <- c("causality-pag"    , "causality-graph")
```
This kind of abstraction is useful if we ever change the names; we won't have to run around `crtl+f` ing everywhere.
## References:
*  Pearl J. Causality. Cambridge university press; 2009.
* Spirtes P, Glymour CN, Scheines R. Causation, prediction, and search. MIT press; 2000.
## See also
[[is. functions|is.-functions#]]
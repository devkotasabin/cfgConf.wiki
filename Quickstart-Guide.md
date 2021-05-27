Welcome to the quick start guide for **CFGConf** to get you up and running. **CFGConf** is a JSON-based language for describing graph drawing requirements for Control Flow Graphs (CFGs). Based on the specified JSON, CFGConf produces graph visualization that matches your mental model and suited to the task at hand. 

This guide introduces common ways CFGConf can be used. To learn how to run these files, refer to the [getting started guide](Getting-Started). For more details on the JSON language, refer to the [reference guide](Reference-Guide).

**Table of Contents**
- [1. Minimal example containing only graph data](#1-minimal-example-containing-only-graph-data)
- [2. Adding functions to the graph](#2-adding-functions-to-the-graph)
- [3. Loading data from dot file and structure file](#3-loading-data-from-dot-file-and-structure-file)
- [4. Setting common rendering options](#4-setting-common-rendering-options)
- [5. Filtering large graphs](#5-filtering-large-graphs)
- [6. Collapsing functions](#6-collapsing-functions)

In this quickstart tutorial, we start with a minimal example and progressively showcase more features of CFGConf.

## 1. Minimal example containing only graph data

This is an example of a _CFGConf JSON file_ that contains only the data related to the Control Flow Graph (CFG) without any rendering options. The data includes the [`nodes`](Reference-Guide#nodes-array), [`edges`](Reference-Guide#edges-array), and [`loops`](Reference-Guide#loops-array) for a graph that contains nested loops. The rendering options use default values which we describe below (see [reference guide](Reference-Guide) for detailed rendering options).

```
{
	"nodes": [
		{"id": "A"},
		{"id": "B"},
		{"id": "C"},
		{"id": "D"},
		{"id": "E"},
		{"id": "F"},
		{"id": "G"}
	],

	"edges": [
		{
			"source": "A",
			"target": "B"
		},
		{
			"source": "B",
			"target": "C"
		},
		{
			"source": "B",
			"target": "G"
		},
		{
			"source": "C",
			"target": "D"
		},
		{
			"source": "D",
			"target": "E"
		},
		{
			"source": "D",
			"target": "F"
		},
		{
			"source": "E",
			"target": "D"
		},
		{
			"source": "F",
			"target": "B"
		}
	],

	"loops": [
		{
			"backedges": [["F", "B"]], 
			"id": "loop_1",
                        "nodes": ["F", "D", "C", "E", "B"],
			"loops": [
				{
					"backedges": [["E", "D"]],
					"id": "loop_2",
		 			"nodes": ["E", "D"]
				} 
			]
		}
	]
}
```

This example contains only the required attributes inside the `nodes`, `edges`, and `loops` keyword to make it a valid JSON file in the CFGConf schema. Based on the default rendering options, the loops are drawn using the domain-specific algorithm from [CFGExplorer](https://github.com/hdc-arizona/cfgexplorer). The loop background is drawn in orange color. The inner loop has a darker orange background. The back edges are larger in width and drawn in magenta color.

Here is the resulting visualization.

<img src="imgs/nestedwhile.png" alt="result" width="30%" align="middle"/>

The [`nodes`](Reference-Guide#nodes-array) key contains an array of nodes. Each node is described as an object and has the property `id`. The graph in the above example has seven nodes "A", "B", "C", "D", "E", "F", "G".

The [`edges`](Reference-Guide#edges-array) key contains an array of edges. Each edge is described as an object which has two properties `source` and `target`. Together, these two properties describe a directed edge that originates from the source node and ends at the target node. The keys contain the `id`s of the respective nodes.

The [`loops`](Reference-Guide#loops-array) key contains an array of loops. The inner loops are always fully contained by the outer loop. The loop is described by an object with the properties `id`, `nodes`, and `backedges` respectively.

- `id` contains the identifier for the loop. **The id should be unique across all nodes, loops, and functions.**
- `nodes` contains an array of node ids that belong to the loop. 
- `backedges` contains an array of back edges associated with the nodes inside the loop. Each back edge is specified as a two-element array `[source node id, target node id].` Back edges are edges within the loop with a target of the top or *head* of the loop. See [`Reference Guide: Back Edges`](Reference-Guide#backedges-array---required) for more information.

**Note on Nested Loops**: A loop object can also contain the `loops` property which contains all the loops nested inside the current loop. See the [`Reference Guide: Loops`](Reference-Guide#loops-array) for more information on specifying nested loops. 

## 2. Adding functions to the graph 

This example shows you how to add functions to the graph. The [`functions`](Reference-Guide#functions-array) key specifies array of functions in the graph. Each function is represented by an object with the properties: 

- `id` -- an identifier unique among all nodes, functions, and loops. Often this is the function name
- `nodes` -- an array of node ids belonging to the function

```
{
	"nodes": [
		{"id": "A"},
		{"id": "B"},
		{"id": "C"},
		{"id": "D"},
		{"id": "E"},
		{"id": "F"},
		{"id": "G"}
	],

	"edges": [
		{
			"source": "A",
			"target": "B"
		},
		{
			"source": "A",
			"target": "C"
		},
		{
			"source": "B",
			"target": "G"
		},
		{
			"source": "C",
			"target": "D"
		},
		{
			"source": "C",
			"target": "E"
		},
		{
			"source": "D",
			"target": "F"
		},
		{
			"source": "E",
			"target": "F"
		},
		{
			"source": "F",
			"target": "G"
		}
	],

	"functions": [
		{
            "id": "main",
            "nodes": ["A", "B", "C", "D", "E", "F", "G"]
        }
	]
}
```

As with the [previous example](#1-minimal-example-containing-only-graph-data), we have not specified any rendering options so the default is used: nodes in a function are grouped together and enclosed in a blue rectangular boundary with the `id` used as the group label.

Here is the resulting drawing.

<img src="imgs/nestedif.png" alt="result" width="20%" align="middle"/>


## 3. Loading data from dot file and structure file

This example shows how to load the graph from a [_dot file_](http://www.graphviz.org/doc/info/lang.html) instead of entering the nodes and edges directly in the _CFGConf JSON file_. The _dot format_ contains the nodes and edges in the graph and may also contain rendering options for the graph. This example has the same graph as the [previous example](#2-adding-functions-to-the-graph). 

Instead of providing the `nodes` and `edges` properties, we provide the filename for the dot file by setting the `graphFile` property inside the [`data`](Reference-Guide#data-object) object. **NOTE: Files listed inside the `data` section must be in the same directory as the _CFGConf JSON file_.** 

```
{
	"data": {
		"graphFile":"nestedif.dot",
		"structureFile":"nestedif_fns.json"
	}
}
```

In addition, the program structures (i.e., `functions` and `loops`) can be provided in a separate JSON file. We can set the `structureFile` property inside the `data` object to the filename of this file. **NOTE: Files listed inside the `data` section must be in the same directory as the _CFGConf JSON file_.**   

Below is the dot file used for the graph.
```
digraph {
	A -> B;
	A -> C;
	B -> G;
	C -> D;
	C -> E;
	D -> F;
	E -> F;
	F -> G;
}
```

Below is the structure file containing the functions in the program. 
```
{
	"functions": [
		{
            "id": "main",
            "nodes": ["A", "B", "C", "D", "E", "F", "G"]
        }
	]
}
```

This specification and set of files produces the same drawing as the drawing in the [previous example](#2-adding-functions-to-the-graph).

## 4. Setting common rendering options

The example shows common rendering options. The [`rendering`](Reference-Guide#graph-rendering-options) keyword inside the _CFGConf JSON file_ includes styling of the nodes and edges, domain-specific options for loops, and visual hints for portions of the graph not drawn. This example focuses on rendering style like colors and shapes.

The data files used in this example are available at [_singlefile.dot_](files/singlefile.dot) and [_singlefile.structures.json_](files/singlefile.structures.json).

```
{
	"data": {
		"graphFile":"singlefile.dot",
		"structureFile":"singlefile.structures.json"
	},

	"rendering": {
		"node": {
			"shape": "diamond",
			"style": "filled",
			"fillcolor": "#78d838",
			"fontcolor": "white",
			"label": "id"
		},
		"edge": {
			"style": "solid",
			"color": "black"
		},
		"loop": {
			"background": true
		},
		"function": {
			"boundary": true
		}
	}
}
```

The `node`, `edge`, `loop`, and `function` keys in the `rendering object set global style options for their respective structures. 

Any style can be overridden for a specific node, edge, etc. in the individual specifications in the data file. After the _CFGConf JSON file_ is processed, the program generates a final graph in [dot format](http://www.graphviz.org/doc/info/lang.html). Hence, CFGConf supports all the rendering options supported by [dot graphviz](http://www.graphviz.org/doc/info/attrs.html). In addition, it supports additional options related to visualizing CFGs.

Common style properties used here include:

- `shape`, which sets the node shape
- `style`, which includes the fill and line styles
- `fillcolor`, which sets the fill color
- `fontcolor`, which sets the text color
- `label`, which sets whether to use `id` or `full` labels from the node definitions

This example also: 

- sets the `loop`'s `background` property to `true`, the default, which colors the spanning area behind all node in a loop in orange. Nesting is shown by darker orange colors.
- sets the `function`'s `boundary` property to `true`, which draws an enclosing rectangle around the function and labels it. This will also affect the layout, forcing the function nodes closer together.

Here is the resulting visualization:

![Here is the result](imgs/single_unfiltered_colored_nodes.png)

## 5. Filtering large graphs

The example shows the use of filtering options. Filtering is beneficial for focusing on a subgraph of interest, such as a particular loop nest, function, or selected nodes and their neighborhood. 

Filtering is also important for large graphs (i.e. graphs with more than a thousand nodes) as the graph layout can take a long time to solve or possibly even fail in these scenarios. Thus, we recommend filtering to a manageable size. 

```
{
	"data": {
		"graphFile":"singlefile.dot",
		"structureFile":"singlefile.structures.json"
	},

	"rendering": {
		"node": {
			"label": "id"
		}
	},

	"filtering": {
		"isHopFilterOn":true, 
		"selectedNodes": ["B44"],
		"maxHops":4, 
		"minNodes":10, 
		"isLoopFilterOn": true
	}
}
```

The [`filtering`](Reference-Guide#graph-filtering-options) keyword contains all filtering options. Filtering is mainly done by distance, or _hops_ as described below. Thus, the `isHopFilterOn` key determines whether or not filtering is on. 

The main logic of filtering is:

1. Select nodes of interest/focus with the `selectedNodes` array. These comprise the initial subgraph. 
2. If `isLoopFilterOn` is true, the nodes of the loops to which the selected nodes belong are added.
3. The subgraph is expanded to include any nodes reachable within `maxHops` of the nodes from the first two steps.

The `minNodes` and `maxNodes` keys can further tweak the size of the filtered graph, expanding or limiting the selection respectively when `maxHops` retrieves to few or too many nodes.s

The resulting visualization for the above is shown below. Note this is the same graph as in the previous [rendering options example](#4-setting-common-rendering-options), but filtered around node **"B44"**, which is thus highlighted with a teal border.

<img src="imgs/singlefile_filtered.png" alt="result" width="20%" align="middle"/>

#### Boundary Nodes (ellipses)

We use the term **boundary nodes** to refer to the nodes which are just outside the filtered graph, e.g., connected to the nodes in the filtered graph but not inside. These nodes are shown as small ellipses for context. Multiple boundary nodes attached to a filtered node are depicted as stacked ellipses.

## 6. Collapsing functions

```
{
	"data": {
		"graphFile":"singlefile.out.dot",
		"structureFile":"singlefile.structures.json"
	},

	"rendering": {
		"node": {
			"label": "id"
		},
		"function": {
			"collapsingRules": {
				"isCollapsingEnabled": true,
				"minIncomingEdges": 4,
				"minOutgoingEdges": 0,
				"alwaysCollapseList": [],
				"neverCollapseList": [],
				"maxCollapseSize": "25p" 
			}
		}
	}
}

```

This example demonstrates the function collapsing feature.

The `collapsingRules` key contains the rules/conditions for collapsing the functions. The rules describe which functions to collapse.  When all the conditions for collapsing the function are met, the function is collapsed. **Note: Functions containing loops are never collapsed**. When a function is collapsed, the function boundary and the nodes inside the function are removed and the function is replaced with a single node representing the whole function. This function node is duplicated throughout the graph i.e. whenever there is an edge between the nodes in the collapsed function and an outside node, an edge is drawn from a duplicated version of the function node to the outside node. The feature for collapsing functions is aimed to reduce clutter in the graph drawing. Generally, the collapsing is aimed at functions that do not play a part in the main logic of the program but are library/utility functions.

The `isCollapsingEnabled` key determines if function collapsing is enabled. Default value is false.
The `minIncomingEdges` key determines the minimum number of incoming edges to the function for the function to be eligible for collapsing. The `minOutgoingEdges` key determines the minimum number of outgoing edges from the function for the function to be eligible for collapsing.

The `maxCollapseSize` key determines the maximum size of the function in the visible graph for the function to be eligible for collapsing. It can be specified as a number or percentage of the nodes in the visible graph. Append p at the end of the value to specify percentage. e.g. a value of "5p" equals 5 percent of nodes in the visible graph.

The `alwaysCollapseList` key provides a list of function ids that should always be collapsed. Generally, the rules provided above are used to collapse the functions. However, this option provides a manual override in case a function always needs to be collapsed.

The `neverCollapseList` key provides a list of function ids that should never be collapsed. Generally, the rules specified above are used to collapse the functions. However, this option provides a manual override in case a function should never be collapsed.

Here is the visualization result.

![Here is the result](imgs/singlefile_unfiltered_collapsed_fns.png)

To inspect the figure, **right click** on the image and select **Open Image in New Tab**. Compared to the figure in the quick start example [setting common rendering options](Quickstart-Guide#4-setting-common-rendering-options), the functions `puts` and `printf` are collapsed. The collapsed nodes are drawn with dotted boundaries. The label for the node is the id of the function that is collapsed. On hovering over the collapsed node in the web app, the number of nodes belonging to this function in the visible graph is displayed.

 

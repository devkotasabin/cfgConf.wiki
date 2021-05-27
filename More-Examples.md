This page contains more examples for different usage scenarios for CFGConf. You can refer to the [reference guide](Reference-Guide) for more details.

**Table of Contents**
1. [Loading graph data from json file](#1-loading-graph-data-from-json-file)

## 1. Loading graph data from JSON file 

```
{
	"data": {
		"graphFile":"singlefile.graph.json",
		"structureFile":"singlefile.structures.json"
	}
}
```

Similar to the example of [loading data from dot file](Quickstart-Guide#3-loading-data-from-dot-file-and-structure-file) from the quickstart guide, we can load the graph data from a JSON file instead of a dot file. Instead of entering the `nodes` and `edges` keys in the CFGConf JSON file, we can provide a JSON file that contains the `nodes` and `edges` keys. We set the `graphFile` property inside the `data` object to the filename of this JSON file. Similarly, we can include the functions and loops from another JSON file by setting the `structureFile` property inside the `data` object to the filename of the JSON file containing `functions` and `loops`. **NOTE: The files listed inside the `data` keyword must be in the same directory as the CFGConf JSON file.** 


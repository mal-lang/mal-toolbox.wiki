## Visualize a MAL Model or Attack Graph
### Option 1: Visualize Model in Mal GUI
#### Prerequisites
- Create/find a MAL model file (.yml/.json)

Install and use [mal-gui](https://github.com/mal-lang/mal-gui) to load your model file (.yml or .json). You can follow [this tutorial](https://github.com/mal-lang/mal-tutorials/blob/main/tutorials/tutorial3/mal-gui-tutorial.md).

### Option 2: Visualize Model + Attack Graph with maltoolbox CLI
#### Prerequisites
- Create/find a MAL model language file (.mal)
- Create/find a model file (.py)

The MAL-toolbox CLI supports visualizing an attack graph in `graphviz` and `neo4j` when it is generated through the CLI.

`maltoolbox attack-graph generate <model_file> <lang_file> --graphviz`

### Option 3: Visualize Model + Attack Graph programatically
- Create/find a MAL model language file (.mal)
- Create/find a model file (.py)
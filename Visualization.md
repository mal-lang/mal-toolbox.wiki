## Visualize a MAL Model or Attack Graph
### Option 1: Visualize Model in mal-gui
#### Prerequisites
- Create/find a MAL scenario file (.yml/.json)

Install and use [mal-gui](https://github.com/mal-lang/mal-gui) to load your model file (.yml or .json). You can follow [this tutorial](https://github.com/mal-lang/mal-tutorials/blob/main/tutorials/tutorial3/mal-gui-tutorial.md).

### Option 2: Visualize Model + Attack Graph with mal-toolbox CLI
For this option, you need:
- A MAL model language file (.mal)
- A MAL model file (.yml/.json)

The MAL-toolbox CLI supports visualizing an attack graph in `graphviz`, `neo4j` or `drawio` when it is generated through the CLI.
#### Graphviz
In this case, we need to install Graphviz first. You can follow this [link](https://graphviz.org/download/).

Run this command: `maltoolbox generate-attack-graph --graphviz <model_file> <lang_file>`

This command will output two visualization files:
- `<model_name>-attack_graph.gv`
- `<model_name>-attack_graph.gv.pdf`

### Option 3: Visualize Model + Attack Graph programatically
- Create/find a MAL model language file (.mal)
- Create/find a model file (.py)
# LanguageGraph
The `maltoolbox.language.languagegraph.LanguageGraph` contains a graph representation of the MAL language that is loaded. [Read more about MAL](https://mal-lang.org/).

It will also contain a language specification, which is a dictionary containing the language (asset types, association types, and attack steps).

## Load a LanguageGraph

```python
from maltoolbox.language import LanguageGraph

# Will load the MAL language (.mal/.mar) or a saved language graph (yml/json)
lang_graph = LanguageGraph.load_from_file(lang_file_path)
```

# Model
With a MAL language (e.g., [coreLang](https://github.com/mal-lang/coreLang)) defined in a .mar or .mal-file, a `maltoolbox.model.Model` can be created either from a model instance file or empty.

## Assets and associations
A model consists of assets and associations.
- An asset is an instance of an asset type (`LanguageGraphAsset`)
- An association is a relation between two or more assets (an instance of a `LanguageGraphAssociation`)

The MAL language defines which assets can have an association with each other and what the ‘field names’ between them are called.

**Example**: _Application_ is an asset type defined in the MAL Language coreLang. The association _AppExecution_ is defined in coreLang. It can exist between _Application_ and _Application_ through field names _hostApp_ and _appExecutedApps_, this is defined in the MAL language coreLang, but can look different in other MAL languages.

## Load/create a model
### With the MAL GUI
You can use the [MAL GUI](https://github.com/mal-lang/mal-gui/) to create models. This is a program that lets you drag and drop assets and associations, given that you have a MAL language definition already. It will output model files.

### In Python code
First, you have to load the MAL language:

```python
from maltoolbox.language import LanguageGraph

# First load the language either from .mal / .mar / .yml / .json
lang_graph = LanguageGraph.load_from_file(lang_file_path)
```

With existing model instance file ([see example](https://github.com/mal-lang/mal-toolbox-tutorial/blob/main/res/mal-toolbox/common/simple_example_model.yml)):

```python
from maltoolbox.model import Model

# Load the model (i.e. the simple_example_model.json, can also be .yml/yaml)
model_file_path = "example_model.yml"
instance_model = Model.load_from_file(model_file_path, lang_graph)
```

Without an existing model instance file:

```python
from maltoolbox.model import Model

# Create an empty model
instance_model = Model("Example Model", lang_graph)

# Create and add assets of type supported by the MAL language
asset1 = instance_model.add_asset('Application', 'Application1')
asset2 = instance_model.add_asset('Application', 'Application2')

# Create association between the assets
asset1.add_associated_assets('appExecutedApps', asset2)
```

For more info on how to use MAL Toolbox, refer to the [tutorial repo](https://github.com/mal-lang/mal-toolbox-tutorial).

## The instance model file
The model file contains metadata, assets, and optionally attackers. It is NOT suggested to add attackers to model files since this will be deprecated.
- _metadata_ is to keep track of the version of the toolbox and the language used.
- _assets_ contain all the assets in your instance model.
- _attackers_ contain attackers' entrypoints (If you plan to run simulations, please use the scenario file instead of the model file to define entrypoints)

# AttackGraph
From a Model it is possible to create a `maltoolbox.attackgraph.AttackGraph`.

The point of the AttackGraph is to give an abstraction that shows each step an attacker can take, analyze paths for an attacker, and run simulations.

While a Model consists of assets and associations, an AttackGraph instead contains `maltoolbox.attackgraph.AttackGraphNode`. The AttackGraphNode can be an attack or defense step (defined in the MAL language for each type of asset).

## AttackGraphNode
An AttackGraphNode is an attack step or a defense step, decided by its type. If the node has type and or or, it is considered an attack step.

Nodes can have these properties:
- **Viable**
    - Determine if a node can be traversed under any circumstances or if the model structure or active defense steps make it unviable.
- **Necessary**
    - Determine if a node is necessary for the attacker or if the model structure means it is not needed(it behaves as if it were already compromised) to compromise children's attack steps.
- **Compromised**
    - An attacker compromises an attack step by reaching it (performing the attack step).
- **Traversable**
    - Determines whether an attack step can be compromised in the next step.
- **Reachable**
    - Determines if a specific or any attacker can reach an attack step any time in the future from its currently reached attack steps.

## Generating an AttackGraph
If you already have an instance model file and .mal/.mar, the easiest way to create an AttackGraph is to use the wrapper `maltoolbox.attackgraph.create_attack_graph()` which combines all steps from the model file to the AttackGraph:

```python
from maltoolbox.attackgraph import create_attack_graph

lang_file = "org.mal-lang.coreLang-1.0.0.mar"
model_file = "example-model.yml"
attack_graph = create_attack_graph(lang_file, model_file)
```

To generate an AttackGraph from an existing lang graph and model, use the init of `maltoolbox.attackgraph.attackgraph.AttackGraph()`:

```python
# Create the attack graph from the existing LanguageGraph and Model
attack_graph = AttackGraph(lang_graph, model)
```

From AttackGraph file `maltoolbox.attackgraph.attackgraph.AttackGraph.load_from_file()`:

```python
from maltoolbox.attackgraph import AttackGraph

# Load the attack graph
example_graph_path = "attackgraph.yml"
loaded_attack_graph = AttackGraph.load_from_file(example_graph_path)
```

## Analyzers
The `maltoolbox.attackgraph.analyzers` contains analyzers for the attack graph used to calculate viability and necessity.

## Pattern matching
The `maltoolbox.patternfinder.attack_graph_patterns` contains a regex-like feature to search for patterns in an attack graph.

Example:
```python
attack_graph: AttackGraph

# Create the search pattern to find paths from Node1 to any node
pattern = SearchPattern(
    [
        SearchCondition(
            lambda node: node.name == "Node1"
        ),
        SearchCondition(
            SearchCondition.ANY
        ),
        SearchCondition(
            lambda node: node.name == "Node4"
        )
    ]
)

# Returns a list of node paths that match
paths = pattern.find_matches(attack_graph)
```

# MAL-Toolbox

## maltoolbox.language

Contains tools to load and parse MAL languages.

### maltoolbox.language.languagegraph

- A LanguageGraph is used to represent MAL languages in the MAL Toolbox
- Created from a language specification and can be loaded from file (`LanguageGraph.load_from_file`)

### maltoolbox.language.compiler

- A MALCompiler parses `.mal`-files and converts them to language specifications

## maltoolbox.model

- A Model is a representation of a specific system modeled in a MAL language
- Contains ModelAssets that can be associated to each other

## maltoolbox.attackgraph

- An Attack Graph is a representation of all paths an attacker can take in a specific system based on a MAL language.
- Contains AttackGraphNodes that has parents and children
- Contains rules that define whether they are reachable or not from other nodes

```
DESCRIPTION
    Contains tools used to generate attack graphs from MAL instance
    models and analyze attack graphs.

PACKAGE CONTENTS
    analyzers (package)
    attackgraph
    node

CLASSES
    builtins.object
        maltoolbox.attackgraph.attackgraph.AttackGraph
        maltoolbox.attackgraph.node.AttackGraphNode

    class AttackGraph(builtins.object)
     |  AttackGraph(lang_graph: 'LanguageGraph', model: 'Model | None' = None)
     |
     |  Graph representation of attack steps
     |
     |  Methods defined here:
     |
     |  __deepcopy__(self, memo)
     |      Custom deepcopy implementation for attack graph
     |
     |  __init__(self, lang_graph: 'LanguageGraph', model: 'Model | None' = None)
     |      Initialize self.  See help(type(self)) for accurate signature.
     |
     |  __repr__(self) -> 'str'
     |      Return repr(self).
     |
     |  add_node(self, lg_attack_step: 'LanguageGraphAttackStep', node_id: 'int | None' = None, model_asset: 'ModelAsset | None' = None, ttc_dist: 'dict | None' = None, existence_status: 'bool | None' = None, full_name: 'str | None' = None) -> 'AttackGraphNode'
     |      Create and add a node to the graph
     |      Arguments:
     |      lg_attack_step      - the language graph attack step that corresponds
     |                            to the attack graph node to create
     |      node_id             - id to assign to the newly created node, usually
     |                            provided only when loading an existing attack
     |                            graph from a file. If not provided the id will
     |                            be set to the next highest id available.
     |      model_asset         - the model asset that corresponds to the attack
     |                            step node. While optional it is highly
     |                            recommended that this be provided. It should
     |                            only be ommitted if the model which was used to
     |                            generate the attack graph is not available when
     |                            loading an attack graph from a file.
     |      ttc_dist            - the ttc distribution to assign to the node. This
     |                            is relevant for when we want to override the ttc
     |                            distribution as it is defined in the language.
     |                            Frequently used for defenses.
     |      existence_status    - the existence status of the node. Only, relevant
     |                            for exist and notExist type nodes.
     |
     |      Return:
     |      ------
     |      The newly created attack step node.
     |
     |  get_node_by_full_name(self, full_name: 'str') -> 'AttackGraphNode'
     |      Return the attack node that matches the full name provided.
     |
     |      Arguments:
     |      ---------
     |      full_name   - the full name of the attack graph node we are looking
     |                    for
     |
     |      Return:
     |      ------
     |      The attack step node that matches the given full name.
     |
     |  regenerate_graph(self) -> 'None'
     |      Regenerate the attack graph based on the original model instance and
     |      the MAL language specification provided at initialization.
     |
     |  remove_node(self, node: 'AttackGraphNode') -> 'None'
     |      Remove node from attack graph
     |      Arguments:
     |      node    - the node we wish to remove from the attack graph
     |
     |  save_to_file(self, filename: 'str') -> 'None'
     |      Save to json/yml depending on extension
     |
     |  ----------------------------------------------------------------------
     |  Class methods defined here:
     |
     |  load_from_file(filename: 'str', lang_graph: 'LanguageGraph', model: 'Model | None' = None) -> 'AttackGraph'
     |      Create from json or yaml file depending on file extension
     |
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |
     |  __dict__
     |      dictionary for instance variables
     |
     |  __weakref__
     |      list of weak references to the object

    class AttackGraphNode(builtins.object)
     |  AttackGraphNode(node_id: 'int', lg_attack_step: 'LanguageGraphAttackStep', model_asset: 'ModelAsset | None' = None, ttc_dist: 'dict | None' = None, existence_status: 'bool | None' = None, full_name: 'str | None' = None)
     |
     |  Node part of AttackGraph
     |
     |  Methods defined here:
     |
     |  __deepcopy__(self, memo) -> 'AttackGraphNode'
     |      Deep copy an attackgraph node
     |
     |      The deepcopy will copy over node specific information, such as type,
     |      name, etc., but it will not copy attack graph relations such as
     |      parents, children, or attackers it is compromised by. These references
     |      should be recreated when deepcopying the attack graph itself.
     |
     |  __init__(self, node_id: 'int', lg_attack_step: 'LanguageGraphAttackStep', model_asset: 'ModelAsset | None' = None, ttc_dist: 'dict | None' = None, existence_status: 'bool | None' = None, full_name: 'str | None' = None)
     |      Initialize self.  See help(type(self)) for accurate signature.
     |
     |  __repr__(self) -> 'str'
     |      Return repr(self).
     |
     |  info = <functools.cached_property object>
     |  to_dict(self) -> 'dict'
     |      Convert node to dictionary
     |
     |  ----------------------------------------------------------------------
     |  Readonly properties defined here:
     |
     |  full_name
     |      Return the full name of the attack step. This is normally a
     |      combination of the asset name to which the attack step
     |      belongs and attack step name itself, but can also be
     |      explicitly set or a combination of the step id and step name.
     |
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |
     |  __dict__
     |      dictionary for instance variables
     |
     |  __weakref__
     |      list of weak references to the object

FUNCTIONS
    create_attack_graph(lang: 'str | LanguageGraph', model: 'str | Model') -> 'AttackGraph'
        Create and return an attack graph

        Args:
        ----
        lang    - path to language file (.mar or .mal) or a LanguageGraph object
        model   - path to model file (yaml or json) or a Model object
```

## maltoolbox.visualization

- Functions to visualize Models and Attack Graphs.
- graphviz, draw.io, neo4j

## maltoolbox.translators

- Functions to convert model files from older formats

## maltoolbox.patternfinder

- Functions to find specific patterns in AttackGraphs
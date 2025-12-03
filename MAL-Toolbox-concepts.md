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
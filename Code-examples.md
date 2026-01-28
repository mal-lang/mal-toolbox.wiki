## Creating a MAL Model using the mal-gui

1. Install [mal-gui](https://github.com/mal-lang/mal-gui/).
2. Launch mal-gui using the command `malgui` from command line and select your language.
3. Drag and drop the assets you want and create associations between them by SHIFT+Left clicking and dragging from one asset to another.
4. Export the model to either .yml or .json (you can export scenario files as well, this is for the `mal-simulator`)


## Create a MAL Model programatically

1. Load your language using maltoolbox.language.LanguageGraph.
2. Use the maltoolbox.model.Model class to create a model and add assets.
3. Add associations to your assets using `asset.add_associated_assets`.

```python
"""Run the script from this directory"""

from maltoolbox.model import Model
from maltoolbox.language import LanguageGraph

# You can load language from .mar archives (created with 'malc')
# or directly from .mal-files
file_path = "org.mal-lang.coreLang-1.0.0.mar"
corelang_graph = LanguageGraph.load_from_file(file_path)

# Create an empty model from the language
model = Model("Test Model", corelang_graph)

# Add two assets to the model using the asset type name
# defined in your MAL Language
app1 = model.add_asset(asset_type = 'Application', name = 'Application 1')
app2 = model.add_asset(asset_type = 'Application', name = 'Application 2')

# Create an association between app1 and app2 using the field name of
# the association which was defined in your MAL Language
app1.add_associated_assets(fieldname='appExecutedApps', assets={app2})

# Save your model for later use
model.save_to_file('model.yml')
```

## Generate attack graph from model

```python

from maltoolbox.attackgraph import create_attack_graph

# The .mar archive created with `malc`
lang_file = "../resources/org.mal-lang.coreLang-1.0.0.mar" 

# The model file created by maltoolbox
model_file = "../resources/model.yml"

# Generate attack graph from language + model
attack_graph = create_attack_graph(lang_file, model_file)

# Save your attack graph for later use
attack_graph.save_to_file('attack_graph.yml')

```

## Compile a MAL Language
### Prerequisites:
- Install [maltoolbox](https://github.com/mal-lang/mal-toolbox)
- Create/download a MAL language in .mal file(s)

Note: You can also load .mal-files directly in the MAL-toolbox, but compiling the language with malc is still adviced since it has better error handling than the toolbox.

<!-- ## Option 1: Use the MAL Toolbox to compile the language

- Use `maltoolbox compile` to output a language specification that can be used in the mal-toolbox

Example compile coreLang:

```bash
## Download coreLang (you can do this without git as well)
git clone https://github.com/mal-lang/coreLang.git

## Move into the coreLang directory
cd coreLang

## Compile coreLang (we are in the coreLang root directory)
# This will output coreLang.json which is a language specification
maltoolbox compile src/main/mal/main.mal coreLang.json
``` -->

### Compile a MAL Language with malc

- Use [malc](https://github.com/mal-lang/malc/releases)
- Compile your language with malc: https://github.com/mal-lang/malc?tab=readme-ov-file#usage
- This will result in a .mar-archive of your language that can be used by the MAL toolbox.

Example compile coreLang on ubuntu machine:

```bash
# Download coreLang (you can do this without git as well)
git clone https://github.com/mal-lang/coreLang.git

# Move into the coreLang directory
cd coreLang

# Download malc (correct version for your OS can be found on https://github.com/mal-lang/malc/releases)
wget https://github.com/mal-lang/malc/releases/download/release%2F0.2.0/malc_0.2.0-1_amd64.deb

# Install malc
sudo dpkg -i malc_0.2.0-1_amd64.deb

# Compile coreLang (we are in the coreLang root directory)
# This will output org.mal-lang.coreLang-1.0.0.mar which,
# a '.mar'-archive containing the language.
malc src/main/mal/main.mal

```

## Configure MAL-toolbox

MAL-toolbox uses a config file that sets logging and visualizer settings.

To write your own config file, create a file called 'maltoolbox.yml' and place it in the directory from where you are running mal-toolbox. The content of the file should be this:

```yml
logging: 
  log_level: INFO
  log_file: "logs/log.txt"
  attackgraph_file: "logs/attackgraph.yml"
  model_file: "logs/model.yml"
  langspec_file: "logs/langspec_file.yml"
```

You can change log level, log file, and output file paths.

## Create a MAL Model

### Prerequisites:
- You have [mal-toolbox](https://github.com/mal-lang/mal-toolbox) installed.
- You have a language compiled language with `malc` or a file with a `mal` extension.

### Creating a MAL Model using the mal-gui

1. Install [mal-gui](https://github.com/mal-lang/mal-gui/).
2. Launch mal-gui using the command `malgui` from the command line and select your language.
3. Drag and drop the assets you want and create associations between them by SHIFT+Left clicking and dragging from one asset to another.
4. Export the model to either .yml or .json (you can export scenario files as well, this is for the `mal-simulator`)


### Create a MAL Model programatically using the mal-toolbox package

1. Load your language using maltoolbox.language.LanguageGraph.
2. Use the maltoolbox.model.Model class to create a model and add assets.
3. Add associations to your assets using `asset.add_associated_assets`.

See [example script](https://github.com/mal-lang/mal-toolbox-tutorial/blob/main/guides/scripts/create_model.py).

## Generating an AttackGraph

Prerequisites:
- [MAL Toolbox](https://github.com/mal-lang/mal-toolbox)
- A compiled MAL Language or a .mal-file.
- A model file (.yml/.json).

### Option 1: Using the MAL Toolbox cli

`maltoolbox attack-graph generate [options] <model_file> <lang_file>`

#### Example:
```bash

### Language given as a .mal
maltoolbox attack-graph generate [options] model.yml main.mal

### Language given as a .mar
maltoolbox attack-graph generate [options] model.yml org.mal-lang.coreLang-1.0.0.mar

```

This will output the attack-graph (.yml) to the logging directory of mal-toolbox.

The default logging directory is './logs' in the directory where the maltoolbox command is run.

### Option 2: Generating an attack graph programatically

Use `maltoolbox.attackgraph.create_attack_graph`

See [example script](https://github.com/mal-lang/mal-toolbox-tutorial/blob/main/guides/scripts/generate_attack_graph.py).

## Run a simulation

Prerequisites:
- [MAL Simulator](https://github.com/mal-lang/mal-simulator)
- A MAL Language [Compiling a MAL Lanugage](compile_language.md).
- A model file (.yml/.json) - [Creating a MAL model](create_model.md).

### Option 1: Scenario file

A scenario contains the language file, the model file and agents.
A scenario can also contain rewards, observability, actionability, false positive/negative rates.

Refer to the README on how to create an up-to-date scenario file, but it will look something like this (yml):

```
lang_file: <.MAR | .MAL file path>
model_file: <.yml | .json file path>
agents:
    <agent_name>:
        type: 'attacker' | 'defender'
        agent_class: <AGENT CLASS>

        # below only for attacker
        entry_points: [<ATTACK STEP FULL NAME>]   # required
        goals: [<ATTACK STEP FULL NAME>]          # optional

rewards:
    per_asset_type:
        <ASSET TYPE>:
            <ATTACK STEP NAME>: float
    per_asset_name:
        <ASSET NAME>:
            <ATTACK STEP NAME>: float

# Format is the same for observable_steps, actionable_steps, false_positive_rates, false_negative_rates and all are optional.
```

The scenario file can be run with the MalSimulator cli: `malsim guides/scripts/scenario.yml` which also takes some optional args like seed and ttc mode.

It can also be run programatically like this:
```python

from malsim import MalSimulator, load_scenario, run_simulation

scenario = load_scenario(SCENARIO_PATH)
sim = MalSimulator.from_scenario(scenario)
run_simulation(sim, scenario.agents)

```

See [example script](scripts/run_simulation.py).

### Option 2: Scenario object

If you don't want to load a scenario file but create the scenario in memory, you can do it like this:

```python

from malsim import MalSimulator, run_simulation
from malsim.scenario import Scenario

scenario = Scenario(
    lang_file=LANG_FILE,
    model_file=MODEL_FILE,
    agents={
        'Attacker1': {
            'type': 'attacker',
            'agent_class': 'BreadthFirstAttacker',
            'entry_points': ['User:3:phishing', 'Host:0:connect']
        },
        'Defender1': {
            'type': 'defender',
            'agent_class': 'PassiveAgent'
        }
    }
)

sim = MalSimulator.from_scenario(scenario)
run_simulation(sim, scenario.agents)
```

## Visualize a MAL Model or Attack Graph

### Prerequisites:
- Create / find a MAL model file (.yml / .json)
- Compile / download a MAL langage: either a .mar or a .mal-file.

### Option 1: Visualize Model in Mal GUI

Install and use [mal gui](https://github.com/mal-lang/mal-gui) to load your model file (.yml or .json).


### Option 2: Visualize Model + Attack Graph with maltoolbox CLI

The MAL-toolbox cli supports visualizing an attack graph in `graphviz` when it is generated through the CLI.

`maltoolbox attack-graph generate <model_file> <lang_file> --graphviz`


### Option 3: Visualize Model + Attack Graph programatically

See [example script](https://github.com/mal-lang/mal-toolbox-tutorial/blob/main/guides/scripts/visualize.py).
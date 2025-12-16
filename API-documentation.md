# MAL-Toolbox Framework
## Subpackages
* **`maltoolbox`** (Main Package)
    * **`maltoolbox.attackgraph`** (Subpackage)
        * **Subpackages:**
            * `maltoolbox.attackgraph.analyzers`
        * **Submodules:**
            * `maltoolbox.attackgraph.attacker`
            * `maltoolbox.attackgraph.attackgraph`
            * `maltoolbox.attackgraph.node`
            * `maltoolbox.attackgraph.query`
    * **`maltoolbox.ingestors`** (Subpackage)
    * **`maltoolbox.language`** (Subpackage)
        * **Subpackages:**
            * `maltoolbox.language.compiler`
        * **Submodules:**
            * `maltoolbox.language.languagegraph`
    * **`maltoolbox.patternfinder`** (Subpackage)
        * **Submodules:**
            * `maltoolbox.patternfinder.attackgraph_patterns`
    * **`maltoolbox.translators`** (Subpackage)
        * **Submodules:**
            * `maltoolbox.translators.securicad`(Depricated)
            * `maltoolbox.translators.updater`

## Submodules
* **maltoolbox.exceptions** (Module)
	* `AttackGraphException`
	* `AttackGraphStepExpressionError`
	* `DuplicateModelAssociationError`
	* `LanguageGraphAssociationError`
	* `LanguageGraphException`
	* `LanguageGraphStepExpressionError`
	* `LanguageGraphSuperAssetNotFoundError`
	* `MalToolboxException`
	* `ModelAssociationException`
	* `ModelException`
* **maltoolbox.file_utils** (Module)
	* `load_dict_from_json_file()`
	* `load_dict_from_yaml_file()`
	* `save_dict_to_file()`
	* `save_dict_to_json_file()`
	* `save_dict_to_yaml_file()`
* **maltoolbox.model** (Module)
* **maltoolbox.wrappers** (Module)
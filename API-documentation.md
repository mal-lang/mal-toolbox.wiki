# mal-toolbox API documentation

## maltoolbox.language.languagegraph

### Overview

Defines the in-memory representation of a compiled MAL language. It models asset types, attack steps, associations, and expression chains used when building attack graphs.

### Key Classes

#### LanguageGraph

Description: Central representation of a MAL language specification.

Important Methods

__init__(lang) — Initialize from parsed language structure.

from_mal_spec(mal_spec_file) — Build language graph from a MAL source file.

from_mar_archive(mar_archive) — Load from compiled MAR archive.

associations() — Return all defined associations.

save_to_file(filename) — Serialize language graph to disk.

load_from_file(filename) — Load serialized language graph.

save_language_specification_to_json(filename) — Export spec as JSON.

process_attack_step_expression(target_asset, step_expression) — Entry point for resolving attack step expressions.

process_step_expression(target_asset, expr_chain, step_expression) — Core recursive expression resolver.

reverse_expr_chain(expr_chain, reverse_chain) — Reverse traversal logic for expressions.

regenerate_graph() — Recompute internal graph structures.

### LanguageGraphAsset

Description: Represents an asset type in the MAL language.

Important Methods

to_dict() — Serialize asset definition.

is_subasset_of(target_asset) — Check inheritance relationship.

sub_assets() — Get all subtypes.

super_assets() — Get all supertypes.

associations_to(asset_type) — Associations toward another asset.

associations() — All associations involving this asset.

variables() — Asset variables defined in MAL.

get_all_common_superassets(other) — Shared ancestors.

### LanguageGraphAssociation

Description: Defines an association between asset types.

Important Methods

to_dict() — Serialize association.

full_name() — Fully qualified association name.

get_field(fieldname) — Retrieve a specific association field.

contains_fieldname(fieldname) — Check if field exists.

contains_asset(asset) — Check if asset participates.

get_opposite_fieldname(fieldname) — Get reverse field.

### LanguageGraphAttackStep

Description: Represents an attack step defined on an asset.

Important Methods

children() — Steps reachable from this step.

parents() — Steps leading to this step.

full_name() — Fully qualified step name.

to_dict() — Serialize attack step.

requires() — Preconditions for the step.

### ExpressionsChain

Description: Internal structure representing parsed attack step expressions.

Important Methods

__init__(type, left_link, right_link, sub_link, fieldname, association, subtype)

to_dict() — Serialize expression chain.

### Detector

Description: Represents a detector definition in MAL.

Important Methods

to_dict()

### Context

Description: Detector context wrapper.

Important Methods

__init__(context)

to_dict()

## maltoolbox.language.compiler

### Overview

Implements the MAL language compiler pipeline: parsing, semantic analysis, and transformation into the LanguageGraph.

## maltoolbox.language.compiler.mal_compiler

### ParseTreeVisitor

Description: Base visitor for traversing the MAL parse tree.

Important Methods

compile(malfile) — Compile MAL source.

visit(cursor, params) — Generic dispatch.

visit_source_file(cursor)

visit_comment(cursor, params)

skip() — Skip nodes.

### MalCompiler

Description: Converts MAL parse tree into internal language structures.

Important Methods

visit_asset_declaration(cursor, category)

visit_asset_definition(cursor)

visit_attack_step(cursor)

visit_association(cursor)

visit_define_declaration(cursor)

visit_category_declaration(cursor)

visit_include_declaration(cursor)

visit_meta(cursor)

visit_detector(cursor)

visit_ttc(cursor)

visit_preconditions(cursor)

visit_reaching(cursor)

visit_asset_expr(cursor)

visit_multiplicity(cursor)

## maltoolbox.language.compiler.mal_analyzer

### malAnalyzer

Description: Performs semantic validation on parsed MAL.

Important Methods

has_error()

has_warning()

check_source_file(node)

check_asset_declaration(node, asset)

check_attack_step(node, step)

check_association(node, association)

check_asset_variable(node, var)

## maltoolbox.language.compiler.distributions

### Distributions

Description: Validates TTC distribution definitions.

Important Methods

validate(distribution_name, params)

Distribution Types

Each provides:

validate(params)

Classes:

Bernoulli

Binomial

Exponential

Gamma

LogNormal

Pareto

TruncatedNormal

Uniform

Combination

## maltoolbox.model

### Overview

Represents an instance model built from a MAL language. Contains assets and their associations.

Key Classes

### Model

Description: Top-level container for assets and relationships.

Important Methods

__init__(name, lang_graph, mt_version)

add_asset(asset_type, name, asset_id, defenses, extras, allow_duplicate_names)

remove_asset(asset)

get_asset_by_id(asset_id)

get_asset_by_name(asset_name)

to_dict() — Serialize model.

save_to_file(filename)

load_from_file(filename, lang_graph)

### ModelAsset

Description: Instance of a MAL asset type.

Important Methods

__init__(name, asset_id, lg_asset, defenses, extras)

associations_with(b)

has_association_with(b, assoc_name)

validate_associated_assets(fieldname, assets_to_add)

add_associated_assets(fieldname, assets)

remove_associated_assets(fieldname, assets)

associated_assets()

id()

## maltoolbox.attackgraph.attackgraph

### Overview

Builds and manages attack graphs derived from a model and language.

### AttackGraph

Important Methods

__init__(lang_graph, model)

regenerate_graph() — Rebuild graph from model.

add_node(lg_attack_step, node_id, model_asset, ttc_dist, existence_status, full_name)

remove_node(node)

get_node_by_full_name(full_name)

save_to_file(filename)

load_from_file(filename, lang_graph, model)

## maltoolbox.attackgraph.node

### AttackGraphNode

Description: Node representing a concrete attack step instance.

Important Methods

__init__(node_id, lg_attack_step, model_asset, ttc_dist, existence_status, full_name)

to_dict() — Serialize node.

full_name() — Unique identifier.

info() — Human-readable summary.

## maltoolbox.patternfinder.attackgraph_patterns

### Overview

Pattern matching utilities for searching attack graphs.

### SearchPattern

Important Methods

__init__(conditions)

find_matches(graph) — Return matching subgraphs.

### SearchCondition

Important Methods

ANY(_)

can_match_again(num_matches)

must_match_again(num_matches)

## maltoolbox.file_utils

### Overview

Helpers for reading/writing structured files.

### Functions

save_dict_to_json_file(filename, serialized_object)

save_dict_to_yaml_file(filename, serialized_object)

load_dict_from_yaml_file(filename)

load_dict_from_json_file(filename)

save_dict_to_file(filename, dictionary)

## maltoolbox.exceptions

### Overview

Custom exception hierarchy.

### Key Exceptions

MalToolboxException

LanguageGraphException

LanguageGraphAssociationError

LanguageGraphStepExpressionError

AttackGraphException

AttackGraphStepExpressionError

ModelException

ModelAssociationException

DuplicateModelAssociationError

## maltoolbox.translators

### Overview

Conversion utilities between MAL Toolbox structures and external formats.

updater.py

Handles migration of stored models/graphs between MAL Toolbox versions.

networkx.py

Exports attack graphs into NetworkX graph structures for analysis and visualization.
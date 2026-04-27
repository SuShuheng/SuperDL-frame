# Blueprint Specification

This document defines the slot marker syntax and processing rules for superdl-frame blueprint files (.bp).

## Overview

Blueprints are template files (`.bp`) that contain Python source code with embedded slot markers. During the interactive scaffolding workflow, Claude reads these blueprints, collects user requirements, fills the slots, and writes the final Python files to the target project directory.

## Slot Types

### 1. Required Slot: `<<SLOT:name>>`

A slot that must be filled by user input. If Claude cannot determine the value, it must prompt the user before proceeding.

**Syntax:**
```
<<SLOT:name>>
```

**Example:**
```python
# <<SLOT:model_class_name>>
class <<SLOT:model_class_name>>(nn.Module):
```

**Behavior:** Claude must replace the entire line containing the marker with the filled value. If a slot appears multiple times, all occurrences are replaced consistently.

### 2. Optional Slot: `<<OPTIONAL_SLOT:name>>`

A slot that has a sensible default value. Claude fills it with user input if provided, otherwise uses the default.

**Syntax:**
```
<<OPTIONAL_SLOT:name>>default_value<</OPTIONAL_SLOT>>
```

**Example:**
```python
# <<OPTIONAL_SLOT:embedding_dim>>512<</OPTIONAL_SLOT>>
embedding_dim = <<OPTIONAL_SLOT:embedding_dim>>512<</OPTIONAL_SLOT>>
```

**Behavior:** The text between the opening and closing tags is the default. If the user provides a value, it replaces the default. The closing tag line and default text are stripped on output.

### 3. Conditional Slot: `<<CONDITIONAL_SLOT:name:module>>`

A slot that is only included if the specified module is active (selected by the user or auto-included via dependency resolution).

**Syntax:**
```
<<CONDITIONAL_SLOT:name:module>>
... content ...
<</CONDITIONAL_SLOT>>
```

**Example:**
```python
<<CONDITIONAL_SLOT:amp_imports:training_tricks>>
from torch.cuda.amp import autocast, GradScaler
<</CONDITIONAL_SLOT>>
```

**Behavior:** If `module` is in the active module set, the content between tags is included (with `name` slot filled). If `module` is not active, the entire block (including tag lines) is removed from output.

### 4. Repeat Slot: `<<REPEAT_SLOT:name:source>>`

A slot that is repeated once per item in the named source list. The source list is built from user input during the interactive workflow.

**Syntax:**
```
<<REPEAT_SLOT:name:source>>
... template line with {item} placeholders ...
<</REPEAT_SLOT>>
```

**Example:**
```python
<<REPEAT_SLOT:layer_definition:model_layers>>
self.{item.name} = nn.{item.type}({item.params})
<</REPEAT_SLOT>>
```

**Behavior:** The template block is expanded once per item in `source`. Each expansion has access to the item attributes via `{item.attr}` syntax. The opening and closing tag lines are stripped from output. Items are joined with a newline separator.

### Multi-Model REPEAT_SLOT Usage

In v0.2.0 multi-model projects, REPEAT_SLOT is used to generate per-model config blocks:

```
<<REPEAT_SLOT:model_config_block:model_config_source>>
  <<SLOT:model_name>>:
    model:
      name: <<SLOT:model_name>>
      # ... per-model config ...
<</REPEAT_SLOT:model_config_block:model_config_source>>
```

The `model_config_source` list is built during Phase 1 (Model Declaration & Analysis).
For each model in the source list, the entire block is expanded with that model's slot data.

**Two REPEAT_SLOT conventions:**
- **Python blueprint files** (`.py.bp`): Use `{item.attr}` syntax for per-item field access (e.g., `self.{item.name} = nn.{item.type}({item.params})`).
- **YAML config templates** (`.yaml.bp`): Use `<<SLOT:name>>` markers inside REPEAT_SLOT blocks. Each expansion resolves slot values from the corresponding model's slot data. This means `<<SLOT:model_name>>` resolves to `seg` in the first expansion, `cls_a` in the second, etc.

## Processing Rules

1. **Read Phase:** Claude reads all `.bp` files in the relevant blueprint directories based on the active module set.
2. **Collect Phase:** Claude interacts with the user to gather model architecture details, data preprocessing requirements, and module selections.
3. **Resolve Phase:** Claude resolves the active module set, including dependency resolution and conflict detection per the module registry.
4. **Fill Phase:** Claude fills all slot markers in order:
   - `CONDITIONAL_SLOT` blocks are included or excluded based on active modules.
   - `REPEAT_SLOT` blocks are expanded per source items.
   - `OPTIONAL_SLOT` values are set (user-provided or default).
   - `SLOT` values are set from user input.
5. **Strip Phase:** All slot marker lines (opening and closing tags) are removed from the output. Only the filled content remains.
6. **Write Phase:** Claude writes the processed files to the target project directory, removing the `.bp` extension.

## Naming Conventions

- Slot names use `lowercase_with_underscores`.
- Module names use `lowercase_with_underscores`.
- Blueprint filenames use the final output filename with `.bp` extension (e.g., `model.py.bp` -> `model.py`).
- Source names for `REPEAT_SLOT` use `lowercase_with_underscores`.

## Slot Registration Table

Every slot used in any blueprint must be listed in the slot registration table maintained alongside each blueprint file. The registration table entry format:

| Slot Name | Type | Module | Description | Default |
|-----------|------|--------|-------------|---------|
| model_class_name | SLOT | model_interface | Name of the main model class | (required) |
| embedding_dim | OPTIONAL_SLOT | model_interface | Dimension of the embedding layer | 512 |
| amp_imports | CONDITIONAL_SLOT | training_tricks | AMP import statements | N/A |
| layer_definition | REPEAT_SLOT | model_interface | Per-layer nn.Module definitions | N/A |

## Output Structure

After processing, the final project directory mirrors the blueprint directory structure:

```
<project_root>/
  src/
    model/
      model.py          <- from blueprints/model/model.py.bp
      interface.py      <- from blueprints/model/interface.py.bp
    data/
      dataset.py         <- from blueprints/data/dataset.py.bp
      preprocessing.py   <- from blueprints/data/preprocessing.py.bp
    training/
      trainer.py         <- from blueprints/training/trainer.py.bp
    prediction/
      predictor.py       <- from blueprints/prediction/predictor.py.bp
    cli/
      main.py            <- from blueprints/cli/main.py.bp
    config/
      config.py          <- from blueprints/config/config.py.bp
      yaml/
        model.yaml       <- from blueprints/config/yaml_templates/model.yaml.bp
        training.yaml    <- from blueprints/config/yaml_templates/training.yaml.bp
        data.yaml        <- from blueprints/config/yaml_templates/data.yaml.bp
    utils/
      seed.py            <- from blueprints/utils/seed.py.bp
  configs/
    base/
      model_config.yaml
      training_config.yaml
      data_config.yaml
  tests/
    test_model.py        <- from blueprints/testing/test_model.py.bp
  pyproject.toml         <- from blueprints/packaging/pyproject.toml.bp
```

# Module Registry

This document lists all modules available in superdl-frame, their dependencies, and conflict detection rules.

## Core Modules (Always Included)

These modules are always present in every generated project. They form the minimum viable scaffold.

### model_interface
- **Dependencies:** None
- **Description:** Defines the base model interface contract. All user-provided model architectures must conform to this interface. Provides `BaseModelInterface` with `forward()`, `get_loss()`, and `get_predictions()` method signatures.

### preprocessing
- **Dependencies:** `model_interface`
- **Description:** Data preprocessing pipeline. Handles image loading, transformation, and normalization. Adapts to the input format required by the model interface.

### config
- **Dependencies:** `model_interface`
- **Description:** Configuration management. Loads and validates YAML config files, provides typed access to model, training, and data parameters. Generates the standard 3 YAML configs (model, training, data).

### seeding
- **Dependencies:** None
- **Description:** Reproducibility utilities. Sets random seeds for `random`, `numpy`, `torch`, and `torch.cuda`. Ensures deterministic behavior when requested.

### dataset
- **Dependencies:** `preprocessing`, `config`
- **Description:** Dataset classes and data loading. Provides `BaseDataset` and `DataLoaderManager`. Handles batching, shuffling, and collation.

### rich_output
- **Dependencies:** `config`
- **Description:** Structured console output and progress display. Integrates `tqdm` progress bars and optional `rich` formatting for training logs.

### trainer_base
- **Dependencies:** `model_interface`, `dataset`, `config`, `rich_output`, `seeding`
- **Description:** Base training loop. Implements the epoch-level training cycle with loss computation, backpropagation, metric tracking, and validation. All specialized trainers extend this.

### predictor_base
- **Dependencies:** `model_interface`, `preprocessing`, `config`
- **Description:** Base prediction pipeline. Loads a trained model checkpoint, runs inference on new data, and outputs predictions with optional thresholding.

### cli_base
- **Dependencies:** `trainer_base`, `predictor_base`
- **Description:** CLI entry point using Typer. Provides `train` and `predict` subcommands with standard option parsing. The generated package exposes a single CLI entry point.

## Optional Modules (User Selects)

These modules are included only when the user explicitly selects them or when they are auto-included via dependency resolution or conflict detection.

### memory_preload
- **Dependencies:** `dataset`
- **Description:** Preloads entire dataset into RAM for faster training epochs. Provides `MemoryPreloader` class that caches preprocessed samples. Auto-sets `num_workers=0` when enabled.

### checkpoint_resume
- **Dependencies:** `trainer_base`
- **Description:** Checkpoint save/restore with full state (model, optimizer, scheduler, epoch, best metrics). Supports resume from `latest_model.pth` and best model selection by configurable metric.

### training_tricks
- **Dependencies:** `trainer_base`
- **Description:** Advanced training techniques:
  - **AMP** (Automatic Mixed Precision): Gradient scaling with `torch.cuda.amp`
  - **MixUp**: Sample mixing augmentation with configurable alpha
  - **HEM** (Hard Example Mining): Loss re-weighting for hard samples
  - **Freeze**: Staged layer freezing for transfer learning

### loss_toolbox
- **Dependencies:** `trainer_base`
- **Description:** Configurable loss function collection: BCE, Focal Loss, Label Smoothing BCE, class-weighted losses. Selected via config or CLI argument.

### optimizer_toolbox
- **Dependencies:** `trainer_base`
- **Description:** Extended optimizer and scheduler options beyond Adam/AdamW: SGD with momentum, cosine annealing, warmup schedulers, differential learning rates.

### augmentation
- **Dependencies:** `preprocessing`
- **Description:** Data augmentation pipeline with configurable transforms: random flip, rotation, color jitter, cutout, and medical-image-specific augmentations.

### tta
- **Dependencies:** `predictor_base`, `augmentation`
- **Description:** Test-Time Augmentation. Runs multiple augmented versions of each input through the model and aggregates predictions for improved robustness.

### batch_inference
- **Dependencies:** `predictor_base`
- **Description:** Batched inference for large-scale prediction. Processes samples in configurable batch sizes with progress tracking.

### postprocessing
- **Dependencies:** `predictor_base`
- **Description:** Post-processing of raw predictions: threshold optimization, calibration, ensemble aggregation, and output formatting.

### agent_workflow
- **Dependencies:** `cli_base`, `checkpoint_resume`
- **Description:** Automated Agent-driven training loop. Defines a Plan -> Train -> Evaluate -> Adjust cycle that the Claude Agent can execute autonomously. Includes state management for multi-step experiments.

### testing
- **Dependencies:** `cli_base`
- **Description:** Test suite generation. Produces unit tests for model, dataset, config loading, and CLI smoke tests using pytest.

### packaging
- **Dependencies:** `cli_base`
- **Description:** Python packaging scaffolding. Generates `pyproject.toml`, `__init__.py` hierarchy, and build configuration for PyPI publication.

## Conflict Detection Rules

The following rules are applied during module resolution before blueprint processing:

| Condition | Action | Severity |
|-----------|--------|----------|
| TTA selected without `augmentation` | Auto-include `augmentation` | Auto-resolve |
| Early stopping requested without `checkpoint_resume` | Warn user, auto-include `checkpoint_resume` | Warning + Auto-resolve |
| Agent workflow selected without `agent_state` | Auto-include `agent_state` submodule | Auto-resolve |
| Freeze (from `training_tricks`) selected without pretrained model path | Warn user that freeze requires a pretrained model path to be meaningful | Warning |
| AMP (from `training_tricks`) selected with `device=cpu` | Warn user that AMP requires CUDA device | Warning |

## Dependency Resolution Algorithm

1. Start with the core module set (always included).
2. Add all user-selected optional modules.
3. For each added module, recursively add its dependencies.
4. Apply conflict detection rules.
5. Re-resolve dependencies after any auto-inclusions.
6. Present the final module set to the user for confirmation before blueprint processing.

## v0.1.0 Scope

The v0.1.0 release supports:

- **Task types:** Single-label binary classification, and segmentation-to-classification (segmentation output processed into classification).
- **Agent workflow:** Included as an optional module.
- **Config files:** Standard 3 YAML configs (model_config.yaml, training_config.yaml, data_config.yaml).
- **CLI framework:** Typer-based with train/predict subcommands.
- **Testing:** pytest-based smoke tests and basic unit tests.
- **Packaging:** setuptools backend with pyproject.toml, PyPI-ready.

### v0.1.0 Module Availability Matrix

| Module | Core/Optional | Included by Default |
|--------|---------------|-------------------|
| model_interface | Core | Yes |
| preprocessing | Core | Yes |
| config | Core | Yes |
| seeding | Core | Yes |
| dataset | Core | Yes |
| rich_output | Core | Yes |
| trainer_base | Core | Yes |
| predictor_base | Core | Yes |
| cli_base | Core | Yes |
| memory_preload | Optional | No |
| checkpoint_resume | Optional | No |
| training_tricks | Optional | No |
| loss_toolbox | Optional | No |
| optimizer_toolbox | Optional | No |
| augmentation | Optional | No |
| tta | Optional | No |
| batch_inference | Optional | No |
| postprocessing | Optional | No |
| agent_workflow | Optional | No |
| testing | Optional | No |
| packaging | Optional | No |

## v0.2.0 Additions

### New Core Modules

#### pipeline
- **Dependencies:** `cli_base`, `checkpoint_resume`
- **Description:** Multi-model orchestration. Provides `DependencyGraph` for topological sort, `TrainPipeline` for ordered training, and `PredictPipeline` for ordered inference. Only generated for multi-model projects.
- **Blueprints:** `pipeline/dependency_graph.py.bp`, `pipeline/train_pipeline.py.bp`, `pipeline/predict_pipeline.py.bp`

#### cli_doctor
- **Dependencies:** `cli_base`
- **Description:** Environment check command. Validates Python, PyTorch, CUDA, dependencies, and project status. Detection items are user-configured during CLI design phase.

### New Optional Modules

#### cli_config
- **Dependencies:** `cli_base`
- **Description:** Config management commands: export template, validate, show effective config.

#### cli_exp_train
- **Dependencies:** `cli_base`
- **Description:** Training experiment management: list experiments, view summary, compare, clean. Depends on experiment folder structure defined in Phase 6.

#### cli_exp_pred
- **Dependencies:** `cli_base`
- **Description:** Inference result management: view summary, compare, export.

#### cli_ckpt
- **Dependencies:** `cli_base`
- **Description:** Checkpoint management: list, info (details), export best.

#### cli_data
- **Dependencies:** `cli_base`
- **Description:** Data management: check completeness, split info, statistics.

### v0.2.0 Module Availability Matrix

| Module | Core/Optional | Single-Model | Multi-Model |
|--------|---------------|-------------|-------------|
| pipeline | Core (multi-model only) | No | Yes |
| cli_doctor | Core | Yes | Yes |
| cli_config | Optional | Yes | Yes |
| cli_exp_train | Optional | Yes | Yes |
| cli_exp_pred | Optional | Yes | Yes |
| cli_ckpt | Optional | Yes | Yes |
| cli_data | Optional | Yes | Yes |

### v0.2.0 Conflict Detection Rules

| Condition | Action | Severity |
|-----------|--------|----------|
| `cli_exp_train` or `cli_exp_pred` selected without architecture review phase | Warn: experiment folder structure may not be defined | Warning |
| Multi-model with `memory_preload` | Warn: each model gets independent preloader | Info |
| `pipeline` module in single-model project | Skip: pipeline only generated for multi-model | Auto-resolve |

### Per-Model Optional Module Generation

When optional modules are selected in multi-model projects, they generate per-model files:

| Module | Per-Model Blueprint | Naming Pattern |
|--------|---------------------|----------------|
| `memory_preload` | `data/memory_preloader.py.bp` | `memory_preloader_{name}.py` |
| `augmentation` | `data/augmentation.py.bp` | `augmentation_{name}.py` |
| `postprocessing` | `prediction/postprocessing.py.bp` | `postprocessing_{name}.py` |

### v0.2.1 Standard CLI Commands (Core)

The following CLI commands are now standard core modules, included in every generated project:

| Command | Status | Description |
|---------|--------|-------------|
| `update` | Enhanced core | PyPI + GitHub dist-repo dual-path update, version check with 3-attempt fallback, changelog/migration display, UPDATE.md generation, Windows detached .bat support. Requires `packaging` pip package. |
| `doctor` | Enhanced core | Environment check with platform info, summary statistics, per-line Rich output. |
| `version` | Enhanced core | Version, project name, CLI name, PyTorch/CUDA info via typer.echo(). |
| `tool` | New core | Tool framework with `dataset-template` subcommand + REPEAT_SLOT for custom tools. |
| `helpme` | New core | Export HELP.md with version update history from update_log.csv. |

**New blueprint files:**
- `cli/update_cmd.py.bp`, `cli/version_check.py.bp`, `cli/update_log.py.bp`
- `cli/tool_cmd.py.bp`, `cli/helpme_cmd.py.bp`
- `tools/dataset_template.py.bp`
- `data/update_log.csv.bp`, `data/help_template.md.bp`

**Modified blueprint files:**
- `cli/main.py.bp` (register new commands, enhance version, rewrite run())
- `cli/utils.py.bp` (add Rich utility re-exports)
- `cli/doctor_impl.py.bp` (enhance output)

**Required pip package:** `packaging` (for PEP 440 version comparison in update command)

**Post-command auto-notification:** `main.py` run() function checks for updates after every CLI invocation, with 10-minute cache and `_SKIP_VERSION_HINT` flag to suppress after `update` command.

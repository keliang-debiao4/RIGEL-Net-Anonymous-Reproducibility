RIGEL-Net Anonymous Reproducibility Package
This repository contains the RIGEL-Net implementation, experiment configuration files, command-line entry points, documentation, tests, and reference records. It is organized for anonymous review.
Package contents
Path	Contents
src/rigel_net/	Python package for data loading, preprocessing, region definitions, the model, training, evaluation, calibration, statistical analysis, and reporting.
cli/	Command-line scripts for data preparation, package verification, the complete workflow, and individual evaluation workflows.
configs/	Main reproduction configuration, anatomical-region definitions, and experiment-specific settings.
docs/	Documentation of the expected data format, data access, reproduction protocol, anonymity checks, and reference-record index.
tests/	Unit tests for configuration, participant splits, regions, metrics, perturbations, and selective prediction.
reference_records/	CSV, JSON, log, and environment records organized by evaluation and analysis component.
pyproject.toml, requirements.txt, environment.yml	Package metadata and Python environment specifications.
CITATION.cff, LICENSE, MANIFEST.in, .gitignore	Citation metadata, code licence, source-distribution settings, and Git exclusions.


Source modules
File	Responsibility
model.py	RIGEL-Net architecture, including local landmark processing, reliability gating, cross-region interaction, and dual-timescale memory.
data.py, preprocessing.py, regions.py	Dataset interfaces, landmark sequence preparation, and anatomical-region definitions.
engine.py, pipeline.py, workflows.py	Training and evaluation logic and workflow coordination.
losses.py, metrics.py, statistics.py	Training objectives, evaluation measures, and statistical procedures.
calibration.py, selective.py	Probability calibration and selective prediction utilities.
baselines.py, perturbations.py, search.py	Comparison models, robustness perturbations, and parameter-search utilities.
config.py, reporting.py, utils.py	Configuration loading, output generation, and shared utilities.


Command-line scripts
File	Purpose
prepare_data.py	Prepare local data in the format expected by the package.
run_all.py	Coordinate the complete workflow.
run_nested_cv.py	Run the nested development workflow.
run_baselines.py	Run comparison-model workflows.
run_ablation.py	Run component-ablation workflows.
run_robustness.py	Run perturbation and robustness workflows.
run_external.py	Run the frozen cross-context evaluation workflow.
run_selective.py	Run selective-prediction analysis.
export_topology.py	Export model topology information.
verify_package.py	Check package structure and selected repository safeguards.


Configuration and documentation
- configs/reproduction.yaml contains the main data, model, training, evaluation, and runtime settings.
- configs/regions.yaml defines the anatomical-region configuration.
- configs/experiments/ contains configuration files for baselines, ablations, and robustness workflows.
- docs/DATA_CONTRACT.md specifies the prepared-array interface; docs/DATA_ACCESS.md documents source-data access considerations.
- docs/REPRODUCIBILITY.md describes the configured reproduction protocol; docs/ANONYMITY.md lists anonymity checks; docs/RESULT_INDEX.md maps reference-record files to analysis components.
Reference records
reference_records/ contains machine-readable files for internal folds, fold composition, comparison models, ablations, external evaluation, calibration, robustness, reliability placement, selective prediction, timing, participant summaries, uncertainty calculations, and record provenance. It also includes environment details and console and package-validation logs. These files are supplied as package reference records; a local run produces its own outputs from locally obtained source data.
Source data
ASC-EMOTION and DAiSEE are not included in this repository. The expected prepared-data structure is documented in docs/DATA_CONTRACT.md.

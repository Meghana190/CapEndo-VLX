# CapEndo-VLX — Notebook Review Package

This package contains metadata-cleaned copies of the two research notebooks and setup guidance.

## Included files
- `CapEndo_VLX_Main_Notebook_Reviewed.ipynb` — main research and experimental workflow.
- `CapEndo_VLX_Classwise_Validation_Reviewed.ipynb` — class-wise validation workflow.
- `requirements.txt` — Python packages used by the notebooks, with the Ultralytics version pinned.

## Kaggle setup
1. Create or open a Kaggle Notebook with a GPU accelerator.
2. Use **Add Input** to attach the datasets and checkpoints required by the section you intend to run.
3. Confirm the actual mounted paths under `/kaggle/input` before running any experiment. Dataset slugs and owner folders can differ between accounts.
4. Review the path variables and hard-coded paths in the relevant notebook cells. These notebooks retain the original experiment-specific paths; they have not been globally rewritten because different sections use different artifacts.
5. Run cells in order within the selected workflow. Files under `/kaggle/working` are temporary and may disappear when a session is reset.
6. Install any missing Python packages from `requirements.txt` if needed. Kaggle normally supplies PyTorch and CUDA; do not overwrite that installation without checking runtime compatibility.

## Common input assets referenced
Depending on the section, the notebooks refer to:
- SEE-AI grouped dataset (`capendo-vlx-see-ai-grouped-dataset`)
- Experiment 20 best checkpoint (`capendo-vlx-experiment20-best-checkpoint-dec2026`)
- Experiment 22 split manifests (`capendo-vlx-experiment22-split-manifests-dec2026`)
- Experiment 22 Seed 123 checkpoint (`capendo-exp22-seed123-checkpoint`)
- Sample capsule-endoscopy videos (`capendo-vlx-sample-videos`)
- HiResCAM validation results (`capendo-vlx-hirescam-validation-results-dec2026`)

Attach only the assets needed by the notebook section you are executing. Some cells also refer to outputs produced in earlier sessions; those outputs must be regenerated or supplied separately if absent.

## Reproducibility and scope
These copies preserve the original code-cell source and experiment settings. The edits in this review package are limited to:
- adding an introductory setup note to each notebook;
- removing transient execution metadata and saved outputs/execution counts;
- removing notebook/cell identifiers and Papermill execution records.

The code has **not** been refactored into a single portable configuration system, and the notebooks have **not** been run end-to-end in a fresh environment. Therefore, this package should be described as cleaned research notebooks with setup guidance, not as a fully tested reproduction package.

The study's held-out test split should remain untouched for model selection and validation. The reported development/validation workflow does not use that split.

## Software environment recorded in the notebooks
Python 3.13.16; PyTorch 2.11.0+cu130; Ultralytics 8.4.226; Kaggle Tesla T4 GPU. PyTorch/CUDA compatibility is environment-specific.

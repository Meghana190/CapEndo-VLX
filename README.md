# CapEndo-VLX

Research code accompanying the CapEndo-VLX study on multi-class lesion detection,
duplicate-aware evaluation, and selected-case HiResCAM explainability analysis
in small-bowel capsule endoscopy images.

## Notebooks

- `CapEndo_VLX_Main_Notebook_Clean.ipynb` — main research notebook containing
  the development and experimental workflow.
- `CapEndo_VLX_Classwise_Validation_Clean.ipynb` — class-wise validation workflow.

## Environment

The notebooks were developed in Kaggle. The recorded workflow uses Python,
PyTorch, and Ultralytics YOLO. The exact package versions and hardware should be
checked in the notebook before reproducing an experiment.

## Dataset and checkpoints

The notebooks refer to Kaggle input datasets and model checkpoints. These files
are not included in this repository. Configure the dataset and checkpoint paths
for your own environment before running the notebooks.

Do not upload the original dataset images, private data, or model checkpoints
unless redistribution is permitted by the relevant dataset and model terms.

## Reproducibility note

These are output-cleared copies of the supplied Kaggle notebooks. Code cells have
been preserved, while saved cell outputs and execution counts have been removed.
The notebooks have not yet been converted into a fully portable, sequential
reproduction package. Some cells depend on Kaggle-specific paths, previously
generated files, or experiment artifacts. Review and configure those dependencies
before public release or execution.

## Citation

If you use this code, please cite the associated CapEndo-VLX research paper
once its publication details are available.

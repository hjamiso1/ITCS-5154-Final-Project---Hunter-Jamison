# Glacial Aquifer BRT

This repository contains the organized project files for the Glacial Aquifer boosted regression tree replication work.

## Structure

- `final_glacial_aquifer_brt_python_code.ipynb`: final Python replication notebook.
- `documentation/`: slideshow, report, and reference paper.
- `original-data-release/`: original USGS release materials, including the R workflow, model objects, text tables, output rasters, metadata, and predictor rasters.
- `figures/`: generated notebook figures and probability-map exports.
- `archive/`: older exports, drafts, and scratch work kept for reference but separated from the main deliverables.

## Notes

- `original-data-release/Rasters/` is the largest part of the project at roughly 5.2 GB. It is kept locally but should not be pushed to a normal GitHub repository without Git LFS or separate external storage.
- `original-data-release/readme.txt` is the original USGS archive readme.
- If you run the original R workflow, use `original-data-release/` as the working directory.
- The notebook now writes generated figures into `figures/`.

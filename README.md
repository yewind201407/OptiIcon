# OptiIcon

Reproducibility package for the manuscript:

**Size-Specific Interface Icon Reconstruction Across Design Systems: A Benchmark and Evaluation**  
Zhongya Zhang and Bin Yang, School of Digital Technology & Innovation Design, Jiangnan University.

## Package download

Download the complete reproducibility package here:

[`07_Reproducibility_Package.zip`](https://github.com/yewind201407/OptiIcon/blob/main/07_Reproducibility_Package.zip)

## What is included

- Core data-curation, baseline, model, evaluation, and statistical-audit scripts.
- V5.2 G0–G7 experiment scripts, including the held-out VKCOM evaluation.
- G12–G16 reanalysis and figure-generation scripts.
- Derived benchmark metadata, benchmark composition tables, and projection audits.
- Frozen numerical result tables and G16 analysis outputs.
- Final figure PDFs.
- MIT license for code; CC BY 4.0 for derived metadata and result tables.
- `CITATION.cff` and SHA-256 checksums.

## What is intentionally not included

The package does not redistribute raw third-party SVG assets from Fluent UI System Icons, Heroicons, Material Icons, Octicons, or VKCOM/icons 3.85.0. Those assets remain under the licenses of their original repositories. The package also does not include every model checkpoint needed to retrain all arms.

## Provenance

The benchmark is constructed from the five public icon repositories listed above. The strict primary evaluation uses the development validation set (1,071 pairs) and strict external set (759 pairs); the sealed test set (1,005 pairs) was not evaluated in the reported study.

## Citation

If you use these scripts or derived benchmark metadata, please cite the accompanying article and the GitHub repository. No DOI has been created at the time of this upload.

## License

Code is released under the MIT License. Derived benchmark metadata and numerical result tables are released under CC BY 4.0. Third-party icon assets are not included and remain under their original repository licenses.

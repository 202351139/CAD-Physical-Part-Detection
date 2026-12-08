# CAD-Based Physical Part Presence Detection

## Project Overview

This project aims to identify whether individual components of a physical assembly are present or absent by using computer vision techniques and CAD-based segmentation information.

The system processes real-world images, CAD representations, segmentation masks, and JSON-based part mappings to perform component-level inspection.

## Problem Statement

To develop a working system that determines whether all parts listed in the CAD model are available in the corresponding real-world physical assembly.

The system aims to:
- Identify individual components.
- Highlight detected and potentially missing parts.
- Generate visual inspection results.
- Produce a component-wise detection report.

## Technologies Used

- Python
- OpenCV
- NumPy
- Matplotlib
- Pandas
- Google Colab

## Methodology

1. Dataset loading and preprocessing.
2. JSON-based component mapping.
3. CAD segmentation mask processing.
4. Image alignment using feature matching.
5. Real-image comparison.
6. Component presence verification.
7. Output visualization and report generation.

## Dataset

The dataset contains:
- Real assembly photographs.
- CAD/rendered assembly images.
- Component segmentation masks.
- JSON files containing part names and pixel mappings.
- Test images for evaluation.

## Outputs

The implementation generates:
- CAD segmentation visualization.
- Real-image comparison visualization.
- Part detection results.
- Component-wise CSV report.

## Execution

1. Open the Google Colab notebook.
2. Upload the provided dataset ZIP file.
3. Execute the notebook cells in order.
4. Review the generated visualizations and CSV reports.

## Limitations

Image alignment and appearance-based comparisons may be affected by lighting, camera angle, reflections, and occlusion. A changed image region is not necessarily proof of a missing component.

## Future Scope

- Deep learning-based component detection.
- More robust CAD-to-real image registration.
- Component position verification.
- Dimension verification.
- Automated assembly quality inspection.

## Author

Spandana Vanam

IIIT Vadodara

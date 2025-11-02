# DocLayout_inferencing
# Document Layout Analysis with DocLayout-YOLO

This repository contains a pipeline for analyzing document layouts using DocLayout-YOLO, detecting various document elements (text, figures, tables, formulas), and automatically extracting and masking figures with path annotations.

## Overview

This project uses the DocLayout-YOLO model trained on DocStructBench to:
- Detect document structure elements (titles, text, figures, tables, formulas, etc.)
- Extract figures from documents
- Mask detected figures and replace them with their file paths
- Generate annotated output images

## Features

- **Document Element Detection**: Identifies 10 different document elements:
  - Title
  - Plain text
  - Abandon
  - Figure
  - Figure caption
  - Table
  - Table caption
  - Table footnote
  - Isolated formula
  - Formula caption

- **Figure Extraction**: Automatically crops and saves detected figures
- **Smart Masking**: Replaces figures with white rectangles containing file paths
- **GPU Support**: Optimized for CUDA-enabled GPUs

## Requirements

```python
ultralytics==8.3.223
doclayout-yolo==0.0.4
opencv-python>=4.6.0
pillow>=7.1.2
torch>=2.0.1
torchvision>=0.15.2
numpy>=1.23.0
matplotlib>=3.3.0
scipy>=1.4.1
```

### Full Pipeline with Figure Extraction

The complete pipeline performs the following steps:

1. **Load and process the document image**
2. **Detect all document elements**
3. **Extract figures** and save them as separate files
4. **Mask figures** in the original document
5. **Add file paths** to masked regions
6. **Generate output files**


## Output Files

- **`result.jpg`** - Original image with bounding boxes around all detected elements
- **`figure_*.png`** - Individual extracted figures (one file per detected figure)
- **`annotated_and_masked_document_with_path.jpg`** - Document with figures replaced by their file paths


## Performance

- **Inference Speed**: ~100-115ms per image (on T4 GPU)
- **Preprocessing**: ~6-10ms
- **Postprocessing**: ~1-4ms
- **Total Processing Time**: ~110-130ms per image


## Examples

### Input
Sample document with text, figures, and formulas

### Output
- Annotated document showing all detected elements
- Extracted figures saved as separate image files
- Document with figures replaced by file paths

## Supported Document Elements

| Class ID | Element Type | Description |
|----------|--------------|-------------|
| 0 | Title | Document titles and headings |
| 1 | Plain text | Regular text paragraphs |
| 2 | Abandon | Elements to be ignored |
| 3 | Figure | Images, charts, diagrams |
| 4 | Figure caption | Captions for figures |
| 5 | Table | Data tables |
| 6 | Table caption | Captions for tables |
| 7 | Table footnote | Footnotes in tables |
| 8 | Isolate formula | Mathematical formulas |
| 9 | Formula caption | Captions for formulas |



## Acknowledgments

- DocLayout-YOLO model by [juliozhao](https://huggingface.co/juliozhao)
- Built on [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) framework
- Trained on DocStructBench dataset

## Contact

For questions or issues, please open an issue in this repository.

---

**Note**: Remember to download the model weights before running the pipeline. The model file is approximately 39MB.

# Skin Lesion Segmentation with Otsu Thresholding

Segmentation of skin lesions in dermoscopic images using classical image
processing in Python. Group academic project (4 members) for the
Biomedical Image Processing course.

## Pipeline
1. Hair removal (black-hat morphology and inpainting)
2. Filtering (Gaussian blur, median filter, contrast adjustment, sharpening)
3. Otsu thresholding (implemented with NumPy) and morphological cleanup
4. Feature extraction: asymmetry, perimeter, equivalent diameter
5. Evaluation against ground-truth masks

The notebook runs the pipeline both with and without hair removal.

## Results
Evaluated on 304 dermoscopic images:
- Pixel accuracy: 86.4%
- Mean IoU: 56.2%

## Limitations and Future Work
- A global threshold can fail on low-contrast or unevenly lit images.
- Adaptive thresholding is a proposed improvement.

## How to Run
Open the notebook in Google Colab and change the input, output, and mask
folder paths to your own. The dataset is not included.

## Dataset
304 dermoscopic skin lesion images and their ground-truth masks, provided
by the course lecturer. The dataset is not included in this repository.

## My Contribution
I worked on the hair removal step. The rest of the pipeline was developed
together as a group.

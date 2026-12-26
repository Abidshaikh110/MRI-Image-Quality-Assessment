# Image Quality Assessment for Cranial MRI

A final year team project (Group 06) that enhances brain MRI slices and estimates their quality with deep learning.

**This is a student project, not a medical or diagnostic tool.**

## My contribution

Feature extraction and the dashboard.

## How it works

1. Downloads public T1 MRI scans from [OpenNeuro ds000221](https://openneuro.org/datasets/ds000221) and splits them by subject
2. Trains a residual U-Net to enhance images
3. Trains QualityNet, a CNN that estimates PSNR/SSIM without a reference image
4. Labels images Good, Medium or Bad
5. Provides a web dashboard for uploading a scan and a PDF report of the result

## Tech stack

Python, PyTorch, scikit-learn, scikit-image, FastAPI, HTML, ReportLab, Google Colab

## Running it

1. Open `MRI_Quality_Assessment_FINAL_VERSION.ipynb` in Google Colab.
2. Select **Runtime > Change runtime type > T4 GPU**.
3. Run the steps in order. The notebook can use Google Drive to store files.

Supported uploads: PNG, JPG, BMP, TIFF, `.nii` and `.nii.gz`. For 3D NIfTI files, the middle axial slice is used.

## Limitations

Quality scores are model estimates. The system has not been clinically validated.

## Authors

Team project, Group 06. Repository maintained by Abid Ali · [@Abidshaikh110](https://github.com/Abidshaikh110)

# Smart Card Reader and Editor

This project uses **Computer Vision** techniques to automatically detect, crop, annotate, and visualize meaningful information (student name and student ID number) from a fixed-format student card image.

## Features
- **ROI (Region of Interest) Detection:** Automatically locates and crops the name and student ID areas.
- **Visual Annotation:** Draws bounding boxes and labels on the card for each ROI.
- **Presentation Image:** Combines the original card and cropped ROIs into a single side-by-side presentation.
- **Perspective Correction:** Straightens skewed card images using four corner coordinates.
- **Blurring:** Applies Mean, Gaussian, and Median blurring methods.
- **Thresholding:** Uses both fixed and adaptive thresholding to enhance text clarity.
- **Morphological Operations:** Erosion, Dilation, Opening, Closing, and Morphological Gradient (tested with multiple kernel sizes).
- **OCR (Bonus):** Recognizes text in ROIs using Tesseract.
- **Colab Camera Integration (Bonus):** Captures live photos via browser and applies ROI processing.

## Technologies Used
- Python
- OpenCV
- NumPy
- Matplotlib
- Tesseract OCR (`pytesseract`)
- Google Colab


## How to Run
To run this project in Google Colab:
1. Upload the notebook or `smart_card_reader.py` file to Colab.
2. Install the required libraries (`opencv-python`, `pytesseract`).
3. Upload the card image (`files.upload()`).
4. Run the code cells in order.
5. All outputs will be saved in the `Google Drive > MyDrive > hw` folder.

## Example Outputs
- Card image with annotated ROIs
- Side-by-side presentation image (card + ROIs)
- Blurring method comparisons
- Thresholding results
- Morphological operation results
- OCR-extracted text

## Author
**[Güliz Konca](https://www.linkedin.com/in/gulizkonca/)**  
Computer Vision & Machine Learning Enthusiast




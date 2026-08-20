# Image Segmentation Using Thresholding Techniques in OpenCV

## Aim

To segment an image using Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding techniques using Python and OpenCV.

The program performs the following operations:

- Global Thresholding
- Adaptive Thresholding
- Otsu's Thresholding

## Software Used

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib

## Algorithm

### Step 1:

Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:

Load the input image using OpenCV.

### Step 3:

Convert the input image into grayscale format.

### Step 4: Global Thresholding

- Select a fixed threshold value.
- Apply thresholding to separate foreground and background pixels.
- Display the thresholded image.

### Step 5: Adaptive Thresholding

- Compute threshold values for small regions of the image.
- Apply Adaptive Mean Thresholding.
- Apply Adaptive Gaussian Thresholding.
- Display the segmented images.

### Step 6: Otsu's Thresholding

- Automatically determine the optimal threshold value.
- Apply Otsu's thresholding technique.
- Display the segmented image.

### Step 7:

Compare the results obtained from Global, Adaptive, and Otsu's thresholding methods.

## Program

## Developed By

**Name:** VINISHRAJ R

**Register No:** 212223230243
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

image = cv2.imread('c:\\Users\\Neo\\Pictures\\messi.jpg')  # Replace with your image file path

if image is None:
    raise FileNotFoundError("messi.jpg not found. Keep the image in the same folder as the notebook.")

gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

_, global_thresholded = cv2.threshold(
    gray_image, 127, 255, cv2.THRESH_BINARY
)

adaptive_thresholded = cv2.adaptiveThreshold(
    gray_image,
    255,
    cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
    cv2.THRESH_BINARY,
    11,
    2
)

_, otsu_thresholded = cv2.threshold(
    gray_image,
    0,
    255,
    cv2.THRESH_BINARY + cv2.THRESH_OTSU
)

fig, axes = plt.subplots(
    2, 2,
    figsize=(12, 9),
    constrained_layout=True
)

axes[0, 0].imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
axes[0, 0].set_title("Original Image", fontsize=13)
axes[0, 0].axis("off")

axes[0, 1].imshow(global_thresholded, cmap="gray")
axes[0, 1].set_title("Global Thresholding", fontsize=13)
axes[0, 1].axis("off")

axes[1, 0].imshow(adaptive_thresholded, cmap="gray")
axes[1, 0].set_title("Adaptive Thresholding", fontsize=13)
axes[1, 0].axis("off")

axes[1, 1].imshow(otsu_thresholded, cmap="gray")
axes[1, 1].set_title("Otsu's Method", fontsize=13)
axes[1, 1].axis("off")

plt.show()
```

## Output
<img width="1211" height="892" alt="image" src="https://github.com/user-attachments/assets/9be4a8d7-3f5a-46b1-ae1f-8b470db8757c" />

## Result

Thus, image segmentation is successfully performed using **Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding** techniques in OpenCV. 

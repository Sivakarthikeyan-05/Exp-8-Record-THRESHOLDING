# Image Segmentation Using Thresholding Techniques in OpenCV

### Reg. No: 212225220098

### Name: Sivakarthikeyan V

## Aim

To segment an image using **Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding** techniques using Python and OpenCV.

The program performs the following operations:

* Global Thresholding
* Adaptive Gaussian Thresholding
* Otsu's Thresholding

## Software Used

* Anaconda – Python 3.7
* Jupyter Notebook / VS Code
* OpenCV (`cv2`)
* NumPy
* Matplotlib

## Algorithm

### Step 1:

Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:

Load the input image using OpenCV.

### Step 3:

Convert the input image into grayscale format.

### Step 4: Global Thresholding

* Select a fixed threshold value of `127`.
* Apply global thresholding to separate foreground and background pixels.
* Display the thresholded image.

### Step 5: Adaptive Thresholding

* Calculate threshold values for small regions of the image.
* Apply Adaptive Gaussian Thresholding.
* Display the segmented image.
* This method is suitable for images with uneven illumination.

### Step 6: Otsu's Thresholding

* Automatically determine the optimal threshold value.
* Apply Otsu's thresholding technique.
* Display the segmented image.

### Step 7:

Compare the results obtained from Global, Adaptive, and Otsu's thresholding methods.

## Program

```python
import os
os.environ["OPENBLAS_NUM_THREADS"] = "1"

import cv2
import numpy as np
import matplotlib.pyplot as plt

### Exp-8-Record-THRESHOLDING
### reg.no: 212225220098
### name: Sivakarthikeyan V

# Step 2: Read the image and convert to grayscale
image = cv2.imread('Photo.jpg')
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Original Image
plt.subplot(2, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')

# Step 3: Global Thresholding
_, global_thresholded = cv2.threshold(
    gray_image, 127, 255, cv2.THRESH_BINARY
)

# Step 4: Adaptive Gaussian Thresholding
adaptive_thresholded = cv2.adaptiveThreshold(
    gray_image,
    255,
    cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
    cv2.THRESH_BINARY,
    11,
    2
)

# Step 5: Otsu's Thresholding
_, otsu_thresholded = cv2.threshold(
    gray_image,
    0,
    255,
    cv2.THRESH_BINARY + cv2.THRESH_OTSU
)

# Global Thresholding
plt.subplot(2, 2, 2)
plt.imshow(global_thresholded, cmap='gray')
plt.title("Global Thresholding")
plt.axis('off')

# Adaptive Thresholding
plt.subplot(2, 2, 3)
plt.imshow(adaptive_thresholded, cmap='gray')
plt.title("Adaptive Thresholding")
plt.axis('off')

# Otsu's Method
plt.subplot(2, 2, 4)
plt.imshow(otsu_thresholded, cmap='gray')
plt.title("Otsu's Method")
plt.axis('off')

# Display all results
plt.tight_layout()
plt.show()
```

## Output

### Original Image

The original input image is displayed and used as the reference image for comparison.

**Output:**

<img width="137" height="189" alt="image" src="https://github.com/user-attachments/assets/56e6de1a-870c-4f97-bd0c-5847ede8e3da" />


### Global Thresholding

A fixed threshold value of `127` is used to classify pixels into foreground and background regions.

**Output:**

<img width="166" height="222" alt="image" src="https://github.com/user-attachments/assets/da813aeb-5592-4089-a6ef-aa831baf2b87" />


### Adaptive Thresholding

Adaptive Gaussian Thresholding calculates different threshold values for different regions of the image. It is useful for images with uneven illumination.

**Output:**

<img width="189" height="230" alt="image" src="https://github.com/user-attachments/assets/da8aca00-b144-4898-9fe5-227cb5832d16" />


### Otsu's Thresholding

Otsu's method automatically calculates the optimal threshold value and performs image segmentation.

**Output:**

<img width="166" height="218" alt="image" src="https://github.com/user-attachments/assets/c735cdd9-42b9-48ba-9ca4-012e2d5bc306" />


## Comparison

| Method                | Threshold Selection      | Advantage                           |
| --------------------- | ------------------------ | ----------------------------------- |
| Global Thresholding   | Fixed value              | Simple and fast                     |
| Adaptive Thresholding | Local regions            | Works well with uneven illumination |
| Otsu's Thresholding   | Automatically calculated | Effective for bimodal images        |

## Result

Thus, image segmentation is successfully performed using **Global Thresholding, Adaptive Gaussian Thresholding, and Otsu's Thresholding techniques** using Python and OpenCV.

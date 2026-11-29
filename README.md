# EXP-8: IMAGE THRESHOLDING

## Student Details

**Name:** SARFARAZ I

**Register Number:** 212225230252

## Aim

To perform image thresholding using OpenCV and Python for segmenting an image using Global Thresholding, Adaptive Thresholding, and Otsu's Method.

## Software Required

- Anaconda - Python 3.7
- OpenCV
- NumPy
- Matplotlib

## Algorithm

1. Import all the necessary modules for the program.
2. Read an image using the `cv2.imread()` function and convert it into grayscale using `cv2.cvtColor()`.
3. Apply Global Thresholding using `cv2.threshold()` with a threshold value of 127.
4. Apply Adaptive Thresholding using `cv2.adaptiveThreshold()` with the Gaussian adaptive method.
5. Apply Otsu's Thresholding using `cv2.threshold()` with `cv2.THRESH_OTSU` to determine the optimal threshold value automatically.
6. Display the original image along with the Global Thresholding, Adaptive Thresholding, and Otsu's Method results using Matplotlib.

## Python Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Read the image
image = cv2.imread('me.jpeg')

# Check whether the image is loaded successfully
if image is None:
    print("Error: Image not found. Check the image path.")
    exit()

# Step 2: Convert the image to grayscale
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Step 3: Global Thresholding
_, global_thresholded = cv2.threshold(
    gray_image,
    127,
    255,
    cv2.THRESH_BINARY
)

# Step 4: Adaptive Thresholding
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

# Step 6: Display the results
plt.figure(figsize=(12, 8))

# Original Image
plt.subplot(2, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')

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

plt.tight_layout()
plt.show()
```

## Output

### 1. Input Image
<img width="325" height="475" alt="Screenshot 2026-11-29 222536" src="https://github.com/user-attachments/assets/f8c58b07-e763-4f5a-aef5-b733c34015a3" />

### 2. Global Thresholding
<img width="460" height="552" alt="image" src="https://github.com/user-attachments/assets/8d6a7886-b6df-4bd2-b7a2-787758a38d66" />

### 3. Adaptive Thresholding
<img width="532" height="593" alt="Screenshot 2026-11-29 222549" src="https://github.com/user-attachments/assets/bac8841a-b5e6-4461-a9d4-1a9ef849cf70" />

### 4. Otsu's Method
<img width="352" height="554" alt="Screenshot 2026-11-29 222555" src="https://github.com/user-attachments/assets/907f39f3-95b5-4ffa-b955-8b421cd4e0c0" />

## Result

Thus, the image thresholding experiment was successfully performed using OpenCV and Python. The image was segmented using Global Thresholding, Adaptive Thresholding, and Otsu's Method, and the results were displayed successfully.

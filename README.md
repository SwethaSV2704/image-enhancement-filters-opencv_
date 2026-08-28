# image-enhancement-filters-opencv
## Image Smoothing and Sharpening Using OpenCV
## Aim
To write a Python program using OpenCV to apply different smoothing filters (Averaging, Weighted Averaging, Gaussian, Median) and sharpening filters (Laplacian Kernel and Laplacian Operator) for image enhancement, and display each result separately along with the original image for comparison.

## The program performs the following operations:
- Read and display an input image
- Apply Averaging filter
- Apply Weighted Averaging filter
- Apply Gaussian filter
- Apply Median filter
- Apply Laplacian sharpening using kernel
- Apply Laplacian operator
- Display all outputs for comparison
## Software Used
- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib
- Algorithm
### Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:
Read the input image (e.g., image.jpg).

### Step 3:
Convert the image from BGR to RGB format for display.

### Step 4:
Apply Averaging Filter using cv2.blur().

### Step 5:
Apply Weighted Averaging Filter using a custom kernel with cv2.filter2D().

### Step 6:
Apply Gaussian Filter using cv2.GaussianBlur().

### Step 7:
Apply Median Filter using cv2.medianBlur().

### Step 8:
Apply Laplacian Sharpening using Kernel with cv2.filter2D().

### Step 9:
Convert image to grayscale and apply Laplacian Operator using cv2.Laplacian().

### Step 10:
Display all filtered images using a grid layout for comparison.

### program
```
import cv2
import matplotlib.pyplot as plt
import numpy as np

image1 = cv2.imread('red.png')
if image1 is None:
    raise FileNotFoundError("red.jpg was not found. Place red.jpg in the same folder as this notebook.")

image2 = cv2.cvtColor(image1, cv2.COLOR_BGR2RGB)
kernel = np.ones((5, 5), np.float32) / 25
image3 = cv2.filter2D(image2, -1, kernel)

plt.figure(figsize=(8, 8))
plt.subplot(1, 2, 1)
plt.imshow(image2)
plt.title('Original Image')
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(image3)
plt.title('Averaging Filter Image')
plt.axis('off')
plt.show()

# In[2]: Using Weighted Averaging Filter

kernel1 = np.array([[1, 2, 1],
                    [2, 4, 2],
                    [1, 2, 1]], dtype=np.float32) / 16

weighted_image = cv2.filter2D(image2, -1, kernel1)

plt.figure(figsize=(8, 8))
plt.subplot(1, 2, 1)
plt.imshow(image2)
plt.title('Original Image')
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(weighted_image)
plt.title('Weighted Average Filter Image')
plt.axis('off')
plt.show()

# In[3]: Using Gaussian Filter

gaussian_blur = cv2.GaussianBlur(image2, (5, 5), 0)

plt.figure(figsize=(8, 8))
plt.subplot(1, 2, 1)
plt.imshow(image2)
plt.title('Original Image')
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(gaussian_blur)
plt.title('Gaussian Blur')
plt.axis('off')
plt.show()

# In[4]: Using Median Filter

median = cv2.medianBlur(image2, 5)

plt.figure(figsize=(8, 8))
plt.subplot(1, 2, 1)
plt.imshow(image2)
plt.title('Original Image')
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(median)
plt.title('Median Filter Image')
plt.axis('off')
plt.show()

# In[5]: Using Laplacian Kernel

kernel2 = np.array([[0, -1, 0],
                    [-1, 5, -1],
                    [0, -1, 0]], dtype=np.float32)

sharpened_image = cv2.filter2D(image2, -1, kernel2)

plt.figure(figsize=(8, 8))
plt.subplot(1, 2, 1)
plt.imshow(image2)
plt.title('Original Image')
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(sharpened_image)
plt.title('Sharpened Image - Laplacian Kernel')
plt.axis('off')
plt.show()

# In[6]: Using Laplacian Operator

gray = cv2.cvtColor(image1, cv2.COLOR_BGR2GRAY)
laplacian = cv2.Laplacian(gray, cv2.CV_64F)
laplacian_abs = cv2.convertScaleAbs(laplacian)

plt.figure(figsize=(8, 8))
plt.subplot(1, 2, 1)
plt.imshow(image2)
plt.title('Original Image')
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(laplacian_abs, cmap='gray')
plt.title('Laplacian Operator')
plt.axis('off')
plt.show()


```

## Developed By
## Name: SWETHA S V
## Register No: 212224230285
## Output
### Smoothing Filters
- Averaging filter produces blurred image
- Weighted averaging provides smoother result with less distortion
- Gaussian filter preserves edges better while reducing noise
- Median filter removes salt-and-pepper noise effectively
### Sharpening Filters
- Laplacian kernel enhances edges and fine details
- Laplacian operator detects edges clearly in grayscale

<img width="717" height="251" alt="image" src="https://github.com/user-attachments/assets/df0a5bdd-1ada-401e-a352-71d7bf06a04f" />

<img width="738" height="245" alt="image" src="https://github.com/user-attachments/assets/fe3f7d2c-0899-49ff-9912-b169ff75183a" />

<img width="705" height="253" alt="image" src="https://github.com/user-attachments/assets/dfcf7661-e8bd-4391-ab09-a406048e8d98" />

<img width="723" height="255" alt="image" src="https://github.com/user-attachments/assets/880c8854-7bbd-4887-a61c-dec9e18eefc6" />

<img width="723" height="250" alt="image" src="https://github.com/user-attachments/assets/e2032fc7-e658-45a5-a7fa-2b25970c8d5d" />

<img width="707" height="260" alt="image" src="https://github.com/user-attachments/assets/be7c4c77-0cd6-42c5-b0ed-736adf5076fb" />


## Result
Thus, smoothing filters and sharpening filters are successfully implemented using OpenCV.

The smoothing filters reduce noise and improve image quality, while sharpening filters enhance edges and details for better feature extraction.

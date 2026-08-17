# EXPERIMENT – 6

# Edge Detection Using OpenCV

---

## Aim

To perform edge detection using Sobel, Prewitt, Roberts, Laplacian, and Canny edge detection techniques using OpenCV.

---

## Objective

To study and compare different edge detection techniques for identifying object boundaries and extracting important features from digital images.

---

## Software Used

- Python 3.7+
- Jupyter Notebook
- OpenCV (cv2)
- NumPy
- Matplotlib

---

## Edge Detection Techniques Used

- Sobel Edge Detector
- Prewitt Edge Detector
- Roberts Edge Detector
- Laplacian Edge Detector
- Canny Edge Detector

---

## Algorithm

### Step 1
Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2
Read the input image using `cv2.imread()`.

### Step 3
Convert the image into grayscale using `cv2.cvtColor()`.

### Step 4
Apply the Sobel operator to detect horizontal and vertical edges.

### Step 5
Apply the Prewitt operator using horizontal and vertical convolution kernels.

### Step 6
Apply the Roberts operator using diagonal convolution kernels.

### Step 7
Apply the Laplacian operator to detect edges based on second-order derivatives.

### Step 8
Apply the Canny edge detector using `cv2.Canny()`.

### Step 9
Display the original image and all edge-detected images for comparison.

---

# Program

### NAME
**THARUN DP**

### REG. NO.
**212225240172**

---

## Import Required Libraries

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

---

## Step 1 – Read the Input Image

```python
image = cv2.imread("myimage.jpeg")
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
```

### Output

<img width="864" height="1536" alt="myimg" src="https://github.com/user-attachments/assets/89d5decd-7f43-4f60-8b63-048580f50ab4" />



---

## Step 2 – Sobel Edge Detection

```python
sobelx = cv2.Sobel(gray, cv2.CV_64F, 1, 0, ksize=3)
sobely = cv2.Sobel(gray, cv2.CV_64F, 0, 1, ksize=3)

sobel = cv2.magnitude(sobelx, sobely)

plt.imshow(sobel, cmap="gray")
plt.title("Sobel Edge Detection")
plt.axis("off")
```

### Output

<img width="227" height="409" alt="image" src="https://github.com/user-attachments/assets/1ead8978-2c48-4088-8974-83f52c92cee6" />


---

## Step 3 – Prewitt Edge Detection

```python
kernelx = np.array([[1,1,1],
                    [0,0,0],
                    [-1,-1,-1]])

kernely = np.array([[-1,0,1],
                    [-1,0,1],
                    [-1,0,1]])

prewittx = cv2.filter2D(gray, -1, kernelx)
prewitty = cv2.filter2D(gray, -1, kernely)

prewitt = cv2.add(prewittx, prewitty)

plt.imshow(prewitt, cmap="gray")
plt.title("Prewitt Edge Detection")
plt.axis("off")
```

### Output

<img width="227" height="409" alt="image" src="https://github.com/user-attachments/assets/dbdf845a-ef20-4e10-a58a-9b2cf2c83201" />



---

## Step 4 – Roberts Edge Detection

```python
kernelx = np.array([[1,0],
                    [0,-1]])

kernely = np.array([[0,1],
                    [-1,0]])

robertsx = cv2.filter2D(gray, -1, kernelx)
robertsy = cv2.filter2D(gray, -1, kernely)

roberts = cv2.add(robertsx, robertsy)

plt.imshow(roberts, cmap="gray")
plt.title("Roberts Edge Detection")
plt.axis("off")
```
<img width="227" height="409" alt="image" src="https://github.com/user-attachments/assets/f9d0dd36-8930-4176-b82e-13fcf64a656e" />




---

## Step 5 – Laplacian Edge Detection

```python
laplacian = cv2.Laplacian(gray, cv2.CV_64F)

plt.imshow(laplacian, cmap="gray")
plt.title("Laplacian Edge Detection")
plt.axis("off")
```

### Output


<img width="233" height="409" alt="image" src="https://github.com/user-attachments/assets/b4ffdcf5-5496-4f02-b865-60a9ecb898ed" />



---

## Step 6 – Canny Edge Detection

```python
canny = cv2.Canny(gray, 100, 200)

plt.imshow(canny, cmap="gray")
plt.title("Canny Edge Detection")
plt.axis("off")
```

### Output

<img width="227" height="409" alt="image" src="https://github.com/user-attachments/assets/ac70ac16-22f5-45c5-930d-952717053b26" />



---

## Comparison of Edge Detection Techniques

| Edge Detector | Description |
|---------------|-------------|
| Sobel | Detects horizontal and vertical gradients effectively. |
| Prewitt | Simple gradient-based operator suitable for basic edge detection. |
| Roberts | Uses diagonal gradients and is highly sensitive to noise. |
| Laplacian | Detects edges using second-order derivatives and highlights rapid intensity changes. |
| Canny | Produces thin, accurate, and noise-free edges using multi-stage processing. |

---

## Applications

- Object Detection
- Face Recognition
- Medical Image Analysis
- Computer Vision
- Image Segmentation
- Pattern Recognition
- Autonomous Vehicles
- Robotics
- Industrial Inspection
- Feature Extraction

---

## Result

Thus, edge detection was successfully implemented using Sobel, Prewitt, Roberts, Laplacian, and Canny edge detection techniques in OpenCV. The outputs demonstrate the effectiveness of each method in detecting image boundaries and extracting useful features for image processing and computer vision applications.

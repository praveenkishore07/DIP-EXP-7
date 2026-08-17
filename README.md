#  Lane Detection

##  Aim

To implement a basic lane detection pipeline using OpenCV by completing missing code segments at specified locations.

---

## Learning Objective

* Understand each stage of image processing
* Learn how to build a complete computer vision pipeline
* Practice writing code in guided sections

**Important Instruction:**
👉 Write code **ONLY in places marked as `# Your Code Here`**
👉 Do NOT modify any other part of the code

---

##  Software Used

* Anaconda – Python 3.7
* Jupyter Notebook / VS Code
* OpenCV (cv2)
* NumPy
* Matplotlib

---

##  Algorithm & Explanation

---

###  Step 1: Import Libraries

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

---

###  Step 2: Read the Image

```python
# Read the image using OpenCV

image = cv2.imread('myimage.png')  

```

---

###  Step 3: Convert to Grayscale

```python
# Convert to grayscale.

gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

```

---

###  Step 4: Display Images

```python
plt.figure(figsize=(10,5))

### INPUT IMAGE 
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert image to RGB for displaying
plt.title("Input Image")
plt.axis('off')

### GRAYSCALE IMAGE

plt.imshow(gray_image, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')

```

---

###  Step 5: Thresholding

```python
# Apply thresholding

threshold = 

edges = cv2.Canny(gray_image, 50, 150)

```

---

###  Step 6: Region of Interest (ROI)

```python
# ROI masking already provided
# (Do not modify)
```

---

### Step 7: Edge Detection (Canny)

```python
# Perform Edge Detection

plt.imshow(edges, cmap='gray')
plt.title("Canny Edge Detector")
plt.axis('off')

```

---

---

###  Step 8: Hough Transform

```python
# Detect lines using Hough Transform

for line in lines:
    x1, y1, x2, y2 = line  
    cv2.line(image, (x1, y1), (x2, y2), (0, 255, 0), 2)  
```

---

### Step 9: Lane Detection Logic

```python
# Already implemented
# (Do not modify)
```

---

##  Expected Output

* Original image
<img width="493" height="508" alt="image" src="https://github.com/user-attachments/assets/5503756c-f20c-4b07-9b57-c6f97ede002d" />


* Grayscale image
<img width="506" height="508" alt="image" src="https://github.com/user-attachments/assets/59758c61-8fdd-4fa6-99ec-107c52cfdbe1" />


* Edge detected image
<img width="501" height="511" alt="image" src="https://github.com/user-attachments/assets/a15ef5bf-e4a9-40a3-aa47-9288c3849b72" />


* Final lane detection output
<img width="502" height="518" alt="image" src="https://github.com/user-attachments/assets/098f0689-e903-483b-ae24-89fa642f26b5" />


---

##  Instructions

* Fill ONLY in `# Your Code Here` sections
* Do NOT change existing code
* Run step-by-step
* Verify outputs

---

## Result

Thus, the lane detection pipeline is successfully implemented by completing the missing code sections. The system detects and highlights lane lines effectively.

---

##  Developed By

* **Name:** A PRAVEEN KISHORE
* **Register No:** 212225220074

# Canny Edge Detection using OpenCV
# FRANKLIN F
# Reg.No: 212224240041

## Aim
To perform edge detection on a grayscale image using the Canny Edge Detection algorithm in OpenCV.

## Technologies Used
- Python
- OpenCV
- Matplotlib

## Libraries Required

```bash
pip install opencv-python matplotlib
```

## Procedure
1. Import the OpenCV and Matplotlib libraries.
2. Read the input image in grayscale format.
3. Apply Gaussian Blur to remove noise from the image.
4. Apply the Canny Edge Detection algorithm with threshold values 50 and 150.
5. Display the original grayscale image and detected edges using Matplotlib.

## Program

```python
import cv2
import matplotlib.pyplot as plt

# Read grayscale image
img = cv2.imread('input_image.jpg', cv2.IMREAD_GRAYSCALE)

# Apply Gaussian Blur
blurred = cv2.GaussianBlur(img, (5, 5), 0)

# Apply Canny Edge Detection
edges = cv2.Canny(blurred, 50, 150)

# Display images
plt.figure(figsize=(10, 5))

plt.subplot(121)
plt.imshow(img, cmap='gray')
plt.title('Original Image')
plt.axis('off')

plt.subplot(122)
plt.imshow(edges, cmap='gray')
plt.title('Detected Edges')
plt.axis('off')

plt.show()
```

## Output
<img width="922" height="517" alt="image" src="https://github.com/user-attachments/assets/b359c301-c0ca-4864-81c8-a7f89cdf29a2" />



## Result

Thus, edge detection was successfully performed on the grayscale image using the Canny Edge Detection algorithm.


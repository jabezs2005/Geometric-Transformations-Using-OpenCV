Geometric Transformations Using OpenCV

---

## Aim

To write a Python program using OpenCV to perform various geometric transformations on an image.

The program performs the following operations:

- Image Translation  
- Image Scaling (Resizing)  
- Image Shearing  
- Image Reflection (Flipping)  
- Image Rotation  

---

##  Software Used

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (`cv2`)  
- NumPy  
- Matplotlib  

---

##  Algorithm

### Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:
Read the input image in color mode.

### Step 3: Image Translation
- Create a translation matrix to shift the image  
- Move the image 50 pixels to the right and 80 pixels down  
- Apply transformation using `cv2.warpAffine()`  
- Display original and translated images  

### Step 4: Image Scaling
- Resize the image to 0.5× (downscale)  
- Resize the image to 2× (upscale)  
- Use `cv2.resize()`  
- Display original, downscaled, and upscaled images  

### Step 5: Image Shearing
- Create transformation matrices for:
  - Horizontal shearing  
  - Vertical shearing  
- Apply transformations using `cv2.warpAffine()`  
- Display original and sheared images  

### Step 6: Image Reflection
- Perform flipping using `cv2.flip()`:
  - Horizontal reflection  
  - Vertical reflection  
  - Both axes  
- Display all reflected images  

### Step 7: Image Rotation
- Create rotation matrices for:
  - 45° rotation  
  - 90° rotation  
- Use `cv2.getRotationMatrix2D()` and `cv2.warpAffine()`  
- Display original and rotated images  

---
 ```
##  Program

### Developed By:
**Name:** Jabez S
### Register No: 212223040070
____________________________  

import cv2
import numpy as np
import matplotlib.pyplot as plt

print("OpenCV Version:", cv2.__version__)
print("NumPy Version:", np.__version__)
print("All libraries imported successfully!")

import cv2
import numpy as np
import matplotlib.pyplot as plt

# Read the input image
img = cv2.imread('input.jpg')

# Check whether image is loaded
if img is None:
    print("Error: Image not found!")
else:
    print("Image loaded successfully!")

# Get image dimensions
height, width, channels = img.shape

print("Image Width:", width)
print("Image Height:", height)
print("Image Channels:", channels)

# Convert BGR to RGB
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

# Display original image
plt.figure(figsize=(6, 5))
plt.imshow(img_rgb)
plt.title("Original Image")
plt.axis('off')
plt.show()

# Get image dimensions
height, width = img.shape[:2]

# Create translation matrix
translation_matrix = np.float32([
    [1, 0, 50],
    [0, 1, 80]
])

# Apply translation
translated = cv2.warpAffine(
    img,
    translation_matrix,
    (width, height)
)

# Display original and translated images
plt.figure(figsize=(12, 5))

plt.subplot(1, 2, 1)
plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(cv2.cvtColor(translated, cv2.COLOR_BGR2RGB))
plt.title("Translated Image")
plt.axis('off')

plt.tight_layout()
plt.show()


# Downscale image by 0.5
downscaled = cv2.resize(
    img,
    None,
    fx=0.5,
    fy=0.5,
    interpolation=cv2.INTER_AREA
)

# Upscale image by 2
upscaled = cv2.resize(
    img,
    None,
    fx=2,
    fy=2,
    interpolation=cv2.INTER_LINEAR
)

# Display all three images
plt.figure(figsize=(15, 5))

plt.subplot(1, 3, 1)
plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 3, 2)
plt.imshow(cv2.cvtColor(downscaled, cv2.COLOR_BGR2RGB))
plt.title("Downscaled Image (0.5x)")
plt.axis('off')

plt.subplot(1, 3, 3)
plt.imshow(cv2.cvtColor(upscaled, cv2.COLOR_BGR2RGB))
plt.title("Upscaled Image (2x)")
plt.axis('off')

plt.tight_layout()
plt.show()

# Get image dimensions
height, width = img.shape[:2]

# Horizontal shearing matrix
horizontal_matrix = np.float32([
    [1, 0.3, 0],
    [0, 1, 0]
])

# Apply horizontal shearing
horizontal_shear = cv2.warpAffine(
    img,
    horizontal_matrix,
    (width, height)
)

plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(cv2.cvtColor(horizontal_shear, cv2.COLOR_BGR2RGB))
plt.title("Horizontal Shearing")
plt.axis('off')

plt.tight_layout()
plt.show()


# Vertical shearing matrix
vertical_matrix = np.float32([
    [1, 0, 0],
    [0.3, 1, 0]
])

# Apply vertical shearing
vertical_shear = cv2.warpAffine(
    img,
    vertical_matrix,
    (width, height)
)

plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(cv2.cvtColor(vertical_shear, cv2.COLOR_BGR2RGB))
plt.title("Vertical Shearing")
plt.axis('off')

plt.tight_layout()
plt.show()

# Horizontal reflection
horizontal_flip = cv2.flip(img, 1)

# Vertical reflection
vertical_flip = cv2.flip(img, 0)

# Both axes reflection
both_flip = cv2.flip(img, -1)

# Display all images
plt.figure(figsize=(12, 8))

plt.subplot(2, 2, 1)
plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')

plt.subplot(2, 2, 2)
plt.imshow(cv2.cvtColor(horizontal_flip, cv2.COLOR_BGR2RGB))
plt.title("Horizontal Reflection")
plt.axis('off')

plt.subplot(2, 2, 3)
plt.imshow(cv2.cvtColor(vertical_flip, cv2.COLOR_BGR2RGB))
plt.title("Vertical Reflection")
plt.axis('off')

plt.subplot(2, 2, 4)
plt.imshow(cv2.cvtColor(both_flip, cv2.COLOR_BGR2RGB))
plt.title("Both Axes Reflection")
plt.axis('off')

plt.tight_layout()
plt.show()

# Get image dimensions
height, width = img.shape[:2]

# Find image center
center = (width // 2, height // 2)

# Create rotation matrix for 45 degrees
rotation_matrix_45 = cv2.getRotationMatrix2D(
    center,
    45,
    1.0
)

# Calculate expanded output dimensions
cos = abs(rotation_matrix_45[0, 0])
sin = abs(rotation_matrix_45[0, 1])

new_width = int((height * sin) + (width * cos))
new_height = int((height * cos) + (width * sin))

# Adjust translation
rotation_matrix_45[0, 2] += (new_width / 2) - center[0]
rotation_matrix_45[1, 2] += (new_height / 2) - center[1]

# Apply rotation
rotated_45 = cv2.warpAffine(
    img,
    rotation_matrix_45,
    (new_width, new_height)
)

# Display rotated image
plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(cv2.cvtColor(rotated_45, cv2.COLOR_BGR2RGB))
plt.title("Rotated Image (45 Degrees)")
plt.axis('off')

plt.tight_layout()
plt.show()

# Get image dimensions
height, width = img.shape[:2]

# Find image center
center = (width // 2, height // 2)

# Create rotation matrix for 45 degrees
rotation_matrix_45 = cv2.getRotationMatrix2D(
    center,
    45,
    1.0
)

# Calculate expanded output dimensions
cos = abs(rotation_matrix_45[0, 0])
sin = abs(rotation_matrix_45[0, 1])

new_width = int((height * sin) + (width * cos))
new_height = int((height * cos) + (width * sin))

# Adjust translation
rotation_matrix_45[0, 2] += (new_width / 2) - center[0]
rotation_matrix_45[1, 2] += (new_height / 2) - center[1]

# Apply rotation
rotated_45 = cv2.warpAffine(
    img,
    rotation_matrix_45,
    (new_width, new_height)
)

# Display rotated image
plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(cv2.cvtColor(rotated_45, cv2.COLOR_BGR2RGB))
plt.title("Rotated Image (45 Degrees)")
plt.axis('off')

plt.tight_layout()
plt.show()

# Create rotation matrix for 90 degrees
rotation_matrix_90 = cv2.getRotationMatrix2D(
    center,
    90,
    1.0
)

# Calculate expanded dimensions
cos = abs(rotation_matrix_90[0, 0])
sin = abs(rotation_matrix_90[0, 1])

new_width = int((height * sin) + (width * cos))
new_height = int((height * cos) + (width * sin))

# Adjust translation
rotation_matrix_90[0, 2] += (new_width / 2) - center[0]
rotation_matrix_90[1, 2] += (new_height / 2) - center[1]

# Apply rotation
rotated_90 = cv2.warpAffine(
    img,
    rotation_matrix_90,
    (new_width, new_height)
)

# Display rotated image
plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(cv2.cvtColor(rotated_90, cv2.COLOR_BGR2RGB))
plt.title("Rotated Image (90 Degrees)")
plt.axis('off')

plt.tight_layout()
plt.show()

# Save translation
cv2.imwrite("translated.jpg", translated)

# Save scaling
cv2.imwrite("downscaled.jpg", downscaled)
cv2.imwrite("upscaled.jpg", upscaled)

# Save shearing
cv2.imwrite("horizontal_shear.jpg", horizontal_shear)
cv2.imwrite("vertical_shear.jpg", vertical_shear)

# Save reflections
cv2.imwrite("horizontal_flip.jpg", horizontal_flip)
cv2.imwrite("vertical_flip.jpg", vertical_flip)
cv2.imwrite("both_flip.jpg", both_flip)

# Save rotation
cv2.imwrite("rotated_45.jpg", rotated_45)
cv2.imwrite("rotated_90.jpg", rotated_90)

print("All transformed images saved successfully!")





```

---

##  Output

### Image Translation
- Original image is displayed  
- Translated image (shifted right and down) is displayed  
<img width="1911" height="1069" alt="input" src="https://github.com/user-attachments/assets/ef55a2d6-3904-4703-8d90-12c4fbfa5c8b" />
<img width="1911" height="1069" alt="translated" src="https://github.com/user-attachments/assets/68a02fee-2549-4d48-8422-3043dc28c182" />

### Image Scaling
- Original image is displayed  
- Downscaled image (0.5×) is displayed  
- Upscaled image (2×) is displayed  
<img width="3822" height="2138" alt="upscaled" src="https://github.com/user-attachments/assets/a624accc-9439-48e8-959c-f458c418a5f6" />
<img width="956" height="534" alt="downscaled" src="https://github.com/user-attachments/assets/7f881dcf-48fb-4a38-b5be-31a57ac69e2a" />


### Image Shearing
- Original image is displayed  
- Horizontally sheared image is displayed  
- Vertically sheared image is displayed  
<img width="1911" height="1069" alt="horizontal_shear" src="https://github.com/user-attachments/assets/cb113345-e342-4678-b7b7-53e14337b64f" />


### Image Reflection
- Original image is displayed  
- Horizontally flipped image is displayed  
- Vertically flipped image is displayed  
- Both-axis flipped image is displayed  
<img width="1911" height="1069" alt="horizontal_flip" src="https://github.com/user-attachments/assets/6d614e89-2c03-43b3-96dd-5b773992444f" />
<img width="1911" height="1069" alt="vertical_flip" src="https://github.com/user-attachments/assets/b85b8797-0a20-4bca-9cdf-d1af7a767633" />
<img width="1911" height="1069" alt="both_flip" src="https://github.com/user-attachments/assets/7cdafb4d-a170-4300-b188-6e65356d32af" />


### Image Rotation
- Original image is displayed  
- 45° rotated image is displayed  
- 90° rotated image is displayed  
<img width="2107" height="2107" alt="rotated_45" src="https://github.com/user-attachments/assets/991d3635-b1da-4eed-a75e-6db428fef07c" />
<img width="1069" height="1911" alt="rotated_90" src="https://github.com/user-attachments/assets/60cf8085-5017-469e-adf6-1f0e997eace9" />

---

##  Result

Thus, various geometric transformations such as translation, scaling, shearing, reflection, and rotation are successfully performed using OpenCV. These transformations demonstrate how images can be spatially manipulated for different computer vision applications.

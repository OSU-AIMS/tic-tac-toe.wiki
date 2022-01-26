Based on Github issue: [Creating a Heatmap to detect a blue square · Issue #10 · OSU-AIMS/tic-tac-toe (github.com) ](https://github.com/OSU-AIMS/tic-tac-toe/issues/10)

## Note for use: 
* MatchTemplate works well for objects whose size, orientation, and camera focal length does not change. 
* MatchTemplate extremely sensitive to rotation, viewing angle, and scale
* Function is extremely sensitive to rotation, viewing angle, and scale
* Input image must match the template image. So if input image is RGB while template image is Grayscale, matchTemplate() won't work

## Important Documents: 
* MatchTemplate Docs: https://docs.opencv.org/4.2.0/de/da9/tutorial_template_matching.html
* These docs show the parameters for MatchTemplate()
* From what I can gather, it looks like the methods have a varying degree of sensitivity and both method 4 & 5 work in the straight and angled orientations
* The Max & Min loc returned by the function are the top right & bottom left corners of the bounding box respectively --> use these to get the center of the bounding box and get orientation of the entire board

I used MatchTemplate by using an image as the kernel. But I was not able to use an array as a kernel. 

***

From imread() docs: In the case of color images, the decoded images will have the channels stored in B G R order.
By default the number of pixels must be less than 2^30. Limit can be set using system variable OPENCV_IO_MAX_IMAGE_PIXELS

#### Process for using matchTemplate() with a STATIC image:
* Read image using cv2.imread()
* take image into matchtemplate() function
* then matchtemplate() outputs the heatmap
Code:
```
# Read Image into script
image = cv2.imread("tic_tac_toe_images/twistCorrectedColoredSquares_Color.tiff")

# Creating Kernels from cropped images
kernel_b = cv2.imread('tic_tac_toe_images/blue_square_crop.tiff')    # blue square detection
kernel_r = cv2.imread('tic_tac_toe_images/red_square_crop.tiff')      # red square detection
kernel_g = cv2.imread('tic_tac_toe_images/green_square_crop.tiff') # green square detection

# MatchTemplate()
res_B = cv2.matchTemplate(image=image,templ=kernel_b,method=5)
cv2.imwrite('res_match_template_B.tiff',res_B)
min_val_B, max_val_B, min_loc_B, max_loc_B = cv2.minMaxLoc(res_B)
print('min_loc_B')
print(min_loc_B)
print('max_loc_B')
print(max_loc_B)

# Drawing Bounding Box around detected shape
# determine the starting and ending (x, y)-coordinates of the bounding box
# From: https://www.pyimagesearch.com/2021/03/22/opencv-template-matching-cv2-matchtemplate/
(startX_B, startY_B) = max_loc_B
endX_B = startX_B + kernel_b.shape[1]
endY_B = startY_B + kernel_b.shape[0]

# draw the bounding box on the image (same process for green & red boxes)
b_box_image = cv2.rectangle(image, (startX_B, startY_B), (endX_B, endY_B), (255, 0, 0), 4) # BGR for openCV
# show the output image
# cv2.imshow("Output based on matchTemplate", b_box_image)
cv2.imwrite('res_match_template_Blue_BoundingBox.tiff', b_box_image)
```
#### Process for using matchTemplate() with a camera feed using OpenCV: 
* (To be added later)


#### Process of using MatchTemplate() with camera feed usings ROS:
* (To be added later)

# Making Template Matching More Robust: 
* Template matching is sensitive to changes in lighting, scale, rotation, etc which isn’t ideal for object detection in dynamic environments
* Various methods to making Template Matching more robust to fluctuations in the environments

## SIFT: 
* Scale Invariant Feature Transform - Feature Detection in Computer Vision
* Locates Key Points of the image to be used as features for image during model training → Key Points aren’t affected by size/orientation of image
Major advantages of SIFT are
* Locality: features are local, so robust to occlusion and clutter (no prior segmentation)
* Distinctiveness: individual features can be matched to a large database of objects
* Quantity: many features can be generated for even small objects
* Efficiency: close to real-time performance
* Extensibility: can easily be extended to a wide range of different feature types, with each adding robustness

### References for SIFT:
* https://www.analyticsvidhya.com/blog/2019/10/detailed-guide-powerful-sift-technique-image-matching-python/
* https://medium.com/data-breach/introduction-to-sift-scale-invariant-feature-transform-65d7f3a72d40

## SURF:

### References for SURF:

## FREAK:

### References for FREAK:


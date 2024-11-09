# Introduction 

Computer Vision is a vast field that is very new and yet relies on princples that have existed for centuries in the likes of linear algebra, mathematics, and physics phenomena with optics and light refraction. It utilizes principles from signal processing, optics. I will dive deep into the basic computational imaging methods that we use to cleverly process images with classical techniques all the way to modern techniques such as Machine Learning, Feature Extraction, etc.

This is very important for real world situations such as cameras that only capture low quality images, poor lighting, blurred images, or trying to look at the image through a different perspective such as synthetic rotation so we can see nuances that were never visible before in the image.

# Signal Processing Theories 

To fully understand signal processing, it is a way of grabbing an input signal of information and using transformative methods on it to receive a desired output signal. One key process in computational imaging is called convolution where we take a function and then convolve with another function to spread it out. For example, convolution is like taking a drop of ink in water and dispersing its characters to the initial function which is the water.


The convolution equation that is held is the following where a function f is shifted by a function g where their overlapping values are multiplied and the results are summed over a period of time. This is essential for filtering and signal analysis especially in image processing.

![image](https://github.com/user-attachments/assets/740c610b-0ea6-429c-a417-509c60c1e1a6)

This is extremely powerful if we use deconvolution to grab a blurry input image and perform a deconvolution operation to minimize the blur in pixels. Here is one example where signal processing is used to perform such an operation on the image. In the example below, this is a an image with blurred features and it is essentially through a de-convolved process to grab specific features albeit not being complete.

![](https://imagej.net/media/imaging/deconvoluted-data.png)


# Linear Algebra
Linear algebra is a major building block in Computer Vision for image processing and detection systems or manipulations of the image. Images in Computer Visions are typically represented as matrices where each pixel is correspondent to an element in the 2D grid system. For grayscale it holds single intensity value and colored images have each pixel contain red green and blue values (RGB). Two important matrices we use are called Prewitt and Sobel filters where it helps get edges of an image for object detection. Linear Algebra helps combat noice by averaging the values through matrix operations and localization accuracy. Below I will talk about the Sobel Filter in particular and its application. It is a filter with weights typically in a 3x3 dimensional matrix. First we convert it into homogenous coordinates and then transform the matrix. This is very useful in the sense that it detects areas of high spatial frequency to emphasize changes in x and y direction. 

![image](https://github.com/user-attachments/assets/8a0557c7-8edd-4490-bfe2-c6ff0267fa4a)


![image](https://github.com/user-attachments/assets/161e3a8e-1d19-41ae-a895-a29436ac9d11)

The Sobel Filters detects edges with the matrices applied using a convolution as mentioned in the signal processing section. When these matrices are applied each pixel value is replaced by a weighted sum of the surrounding pixels in the filter. By combining outputs of both vertical and horizontal oriented filters, the gradient magnitude identifies the edges within the image which is essential for computer vision in object detection.

# Corner Detection utilizing Multivariable Calculus

Corner detection is an essential purpose in Computer Vision where it identifies points in an image where edges intersect. This utilizes gradients which are partial derivatives to channel and identify local intensity in multiple directions. This use of partial derivatives captures changes in pixel intensity in both the horizontal and vertical direction. When the gradient of an image is computed with these derivatives, it reveals the intensity or brightness in the pixels of the image which is very useful for feature extraction in an image and finding out where an image can be easily identifiable. One such popular principle that is used is called the Harris Corner Dectector where it uses a scoring function deriving from gradient and curvatures with first and second derivative to result in eigenvalues of the matrix. This improves reliability of feature matching and understanding the scene of the image.


What occurs below is that there is a window function with an applied Taylor expansion and I_x and I_y are the image derivatives in the x and y directions. Then a score is created where it is determined if the window contains a corner or not. When the magnitude of the eigenvalues reach the top right of Harris Corner Diagram below, that means a corner is detected and it is likely a suitable window opportunity for clear object detection.

![image](https://github.com/user-attachments/assets/c7c76736-aca3-466d-9b14-a4d65d5b41b4)

![image](https://github.com/user-attachments/assets/5b295872-dfd2-435c-b230-6d6393cf9f0e)

![](https://docs.opencv.org/4.x/harris_region.jpg)


Continuing on corner detection which is fundamental in CV applications, the equation R has M being the second moment matrix derived from the image x and y coordinate gradients that capture intensity in x and y direction. The determinant of the Matrix measures overall change and trace represents the sum of changes along the axis. The probabilistic approach here is the scoring function where it tracks two metrics with a tunable parameter k that balances the sensitivity between edge and corner detection. This is essential for the detected features to be robust and reliable.

# Conclusion 

In summary, Computer Vision is a dynamic and rapidly evolving field to this day that bridges mathematics principles and signal processing methods with modern techniques such as Machine Learning to be able to extract features. Leveraging concepts such as convolution, matrix transformations, gradients from calculus, can help enhance image quality, edge detection and identifying corners in images. Techniques such as Sobel filters and Harris Corner Detection blend several mathematical tools to allow for precise object recognition and scene reconstruction. As computational power and more clever methods are discovered, the potential for Computer Vision is vast and evolving.


## Works Cited 

https://docs.opencv.org/4.x/dc/d0d/tutorial_py_features_harris.html

https://imagej.net/imaging/deconvolution

https://distill.pub/2016/deconv-checkerboard/

https://towardsdatascience.com/magic-of-the-sobel-operator-bbbcb15af20d



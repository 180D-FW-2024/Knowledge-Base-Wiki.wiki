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



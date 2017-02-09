1. [Introduction]()  
1. [OpenCV](https://github.com/PruebasVisilab/limon/wiki#opencv) 
   1. [OpenCV Examples](https://github.com/PruebasVisilab/limon/wiki#opencv-examples)   
   1. [OpticalFlowLK](https://github.com/PruebasVisilab/limon/wiki#opticalflowlk)  

1. [libccv](https://github.com/PruebasVisilab/limon/wiki#libccv)   
   1. [libccv Examples](https://github.com/PruebasVisilab/limon/wiki#libccv-examples)  

1. [Quirc](https://github.com/PruebasVisilab/limon/wiki#quirc)   
   1. [Quirc Example](https://github.com/PruebasVisilab/limon/wiki#quirc-examples)

# OpenCV  

OpenCV is a widely-used computer vision library with thousands of functions. OpenCV 1.0 has been ported to the EoT board. Additionally, functionality has been adder so that later OpenCV versions can be executed in an external server.  
 
OpenCV is a computer vision library designed for computational efficiency and with a strong focus on real-time applications. Although OpenCV 1.0 has been ported to the EoT board, it is also important to have the possibility of running newer releases. To achieve this goal, an external server running an API to use OpenCV 2.4.3 is used. With this approach, it is actually possible to run any OpenCV version.  
  
[Read more](https://github.com/PruebasVisilab/limon/wiki/OpenCV)  

## OpenCV Examples  

This application runs several examples using the OpenCV library.  
 
[![ScreenShot](https://github.com/PruebasVisilab/limon/blob/master/img/canny.png)](https://www.flickr.com/photos/132007111@N03/25154115683/in/album-72157663571622754/)  

[Read more](https://github.com/PruebasVisilab/limon/wiki/OpenCV-Examples)  

## OpticalFlowLK  

Optical flow is the pattern of apparent motion on objects in a visual scene caused by the relative motion between an observer and a scene. The objective in this example is the application of Lucas-Kanade's method in the optical flow pattern.  
  
[![lk_op_flow_optimized](https://github.com/PruebasVisilab/limon/blob/master/img/lk_optical_flow_optimized.png)](https://www.flickr.com/photos/132007111@N03/25812548386/in/album-72157663571622754/)  

[Read more](https://github.com/PruebasVisilab/limon/wiki/Optical-flow)

# libccv  

libccv is a minimalist open-source computer vision library for embedded devices. It has been ported to the EoT board with some limitations.  
  
[Read more](https://github.com/PruebasVisilab/limon/wiki/libccv)  

## libccv Examples  

This application runs several examples using the libccv library. Some of them compare the obtained results vs expected result, giving an assertion if the values are different. In others, the user needs to check the results saved in the SD card.  

[Read more](https://github.com/PruebasVisilab/limon/wiki/libccv-Examples)  

# Quirc  

QR codes are a type of high-density matrix barcodes. Quirc is a library for extracting and decoding them from images. It is fast enough to be used with realtime video: extracting and decoding from VGA frame takes about 50 ms on a modern x86 core.   

[Read more](https://github.com/PruebasVisilab/limon/wiki/Quirc)  

## Quirc Examples  

This application runs several examples using the Quirc library. For each test, the output will be the number of QR codes detected and their content. If an error occurs, the output will display its type.

[![quirc](https://github.com/PruebasVisilab/limon/blob/master/img/quirc.png)](https://www.flickr.com/photos/132007111@N03/25187556153/in/album-72157663571622754/)

[Read more](https://github.com/PruebasVisilab/limon/wiki/Quirc-Examples)  

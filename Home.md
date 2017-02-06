  
<p align="center">
  <img src="https://github.com/PruebasVisilab/limon/blob/master/img/eotlogo.png" alt="LogoEoT" />
</p>  
  
1. [What is OpenCV?](https://github.com/PruebasVisilab/limon/wiki#what-is-opencv) 
   1. [OpenCV Examples](https://github.com/PruebasVisilab/limon/wiki#opencv-examples)   
   1. [OpticalFlowLK](https://github.com/PruebasVisilab/limon/wiki#opticalflowlk)  
 
1. [What is libccv?](https://github.com/PruebasVisilab/limon/wiki#what-is-libccv)   
   1. [libccv Examples](https://github.com/PruebasVisilab/limon/wiki#libccv-examples)  
  
1. [What is Quirc?](https://github.com/PruebasVisilab/limon/wiki#what-is-quirc)   
   1. [Quirc Example](https://github.com/PruebasVisilab/limon/wiki#quirc-examples) 
   
# What is OpenCV?  
  
OpenCV is a computer vision library designed for computational efficiency and with a strong focus on real-time applications. Although OpenCV 1.0 has been ported to the EoT board, it is also important to have the possibility of running newer releases. To achieve this goal, an external server running an API to use OpenCV 2.4.3 is used. With this approach, it is actually possible to run any OpenCV version.  
  
![opencvCloud](https://github.com/PruebasVisilab/limon/blob/master/img/openCVcloud.png)

[Read more](https://github.com/PruebasVisilab/limon/wiki/OpenCV)  
  
## OpenCV Examples  
  
This application runs several examples using the OpenCV library. In most cases, the user needs to check the results saved in the SD card. Assertions check some common execution errors.
  
The contents of the testFiles folder (OpenCVTests) must be copied to the SD card (/mnt/sdcard/) resulting in mnt/sdcard/OpenCVTests. Demo video:  
  
[![ScreenShot](https://github.com/PruebasVisilab/limon/blob/master/img/canny.png)](https://www.flickr.com/photos/132007111@N03/25154115683/in/album-72157663571622754/)  
  
[Read more](https://github.com/PruebasVisilab/limon/wiki/OpenCV-Examples)  
  
## OpticalFlowLK  
  
Optical flow is the pattern of apparent motion of image objects between two consecutive frames caused by the movement of object or camera. It is 2D vector field where each vector is a displacement vector showing the movement of points from the first frame to the second. The objective in this task is to obtain the functionality of Lucas-Kanade point tracking. 
 
<p align="center">
  <img src="https://github.com/PruebasVisilab/limon/blob/master/img/opticalFlow.png" alt="opticalFlow" />
</p>
   
[![lk_op_flow_optimized](https://github.com/PruebasVisilab/limon/blob/master/img/lk_optical_flow_optimized.png)](https://www.flickr.com/photos/132007111@N03/25812548386/in/album-72157663571622754/)  

[Read more](https://github.com/PruebasVisilab/limon/wiki/Optical-flow)
  
# What is libccv?  
  
libccv is a minimalist open-source computer vision library for embedded devices developed by Liu Liu. It is meant to be easy to deploy and has a simple and well-organized code structure.  
  
Detailed information of all the functionalities of the library can be found [here](http://libccv.org/).  
  
[Read more](https://github.com/PruebasVisilab/limon/wiki/libccv)  
  
## libccv Examples  
  
This application runs several examples using the libccv library. Some of them compare the obtained results vs expected result, giving an assertion if the values are different. In others, the user needs to check the results saved in the SD card.  
  
[Read more](https://github.com/PruebasVisilab/limon/wiki/libccv-Examples)  
  
# What is Quirc?  
  
QR codes are a type of high-density matrix barcodes. Quirc is a library for extracting and decoding them from images. It is fast enough to be used with realtime video: extracting and decoding from VGA frame takes about 50 ms on a modern x86 core.   
  
[Read more](https://github.com/PruebasVisilab/limon/wiki/Quirc)  
  
## Quirc Examples  
  
This application runs several examples using the Quirc library. For each test, the output will be the number of QR codes detected and their content. If an error occurs, the output will display its type.
  
[![quirc](https://github.com/PruebasVisilab/limon/blob/master/img/quirc.png)](https://www.flickr.com/photos/132007111@N03/25187556153/in/album-72157663571622754/) 
  
[Read more](https://github.com/PruebasVisilab/limon/wiki/Quirc-Examples)  
  
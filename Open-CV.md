1. Introduction  
  
1. OpenCV in the cloud  
  
   1. Pythoanywhere configuration 
   1. Creating your own server  
  
  
# Introduction  
  
OpenCV is a computer vision library released under a BSD license and hence it is free for both academic and commercial use. It has C++, C, Python and Java interfaces and supports Windows, Linux, Mac OS, iOS and Android. OpenCV was designed for computational efficiency and with a strong focus on real-time applications.  
  
The goals of the OpenCV project were described as:  
  
1. Advance vision research by providing not only open but also optimized code for basic vision infrastructure. No more reinventing the wheel.  
  
1. Disseminate vision knowledge by providing a common infrastructure that developers could build on, so that code would be more readily readable and transferable.  
  
1. Advance vision-based commercial applications by making portable, performance-optimized code available for free-with a license that did not require to be open or free themselves.  
  
Detailed information of all the functionalities of the library can be found in [link (http://www.cs.indiana.edu/cgi-pub/oleykin/website/OpenCVHelp/).  
  
# OpenCV in the cloud  
  
Although OpenCV 1.0 has been ported to the EoT board, it is also important to have the possibility of running newer releases. To achieve this goal, an external server running an API to use OpenCV 2.4.3 is used. With this approach, it is actually possible to run any OpenCV version.  
  
Concretely, a free [Pythonanywhere](www.pythonanywhere.com) server has been used. This is a free service which provides a server with web2py and OpenCV 2.4.3 in which it is possible to program any computer vision capabilities.  
  
## Pythonanywhere configuration  
  
In order to configure the Pythonanywhere server, the following steps should be followed:  
   
1. Register for a free account in PythonAnywhere.com  
1. Once you have registered and logged in, go to the **Web** tab, and **Add a new web app**  
  
![pe1](https://github.com/PruebasVisilab/limon/blob/master/img/pythonanywhere1.jpg)  
  
1. Select web2py as your python framework.  
  
![pe2](https://github.com/PruebasVisilab/limon/blob/master/img/pythonanywhere2.jpg)  
  
1. Select an admin password for web2py. Note that this is a web2py admin password, and it is different from your PythonAnywhere.com password.  
1. Open a new tab, and go to web2py admin interface located at: https://username.pythonanywhere.com/admin/default/index  
  
![pe3](https://github.com/PruebasVisilab/limon/blob/master/img/pythonanywhere3.jpg)  
  
1. You should see your application folder under the **Files** tab on PythonAnywhere when you go down the directory structure home/**username**/web2py/**appname**  
1. **To add OpenCV code to the web2py open** the following code: home/**username**/web2py/applications/**appname**/controllers/default.py and add new functions there. For testing, the following functions which use OpenCV to obtain the dimensions of the image have been developed. The program can receive a URL with the image and an image embedded in the HTTP request:

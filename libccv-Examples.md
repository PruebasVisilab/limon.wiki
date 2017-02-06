1. [Introduction]()  
1. [List of examples]()  
1. [Expected output]()  
  
# Introduction  
  
This application runs several examples using the libccv library. Some of them compare the obtained results vs expected result, giving an assertion if the values are different. In others, the user needs to check the results saved in the SD card.  
  
The contents of the testFiles folder (data and samples) must be copied to the SD card (/mnt/sdcard/).  
  
# List of examples  
  
1. Canny edge detector.  
   1. Files required:     
      - samples/blackbox.png  
      - data/blackbox.canny.bin  
   1. Output:   
      - File: samples/test1.png (1 if border has been detected, 0 if not)  
1. Pedestrian cascade detector using Integral Channel Features.  
   1. Files required:   
      - samples/pedestrian.icf   
      - samples/pedestrian2.png  
   1. Output:  
      - Text: Number of pedestrians detected. For each detection, classification confidence and x, y, width and height of the rectangle.  
1. Matrix addition operation.  
1. Sobel operations.  
   1. Files required:  
      - samples/chessbox.bmp  
      - data/chessbox.sobel.x.bin  
      - data/chessbox.sobel.y.bin  
      - data/chessbox.sobel.u.bin  
      - data/chessbox.sobel.v.bin  
      - data/chessbox.sobel.x.3.bin  
      - data/chessbox.sobel.y.3.bin  
      - data/chessbox.sobel.x.5.bin  
   1. Output:     
      - samples/test4.png (partial derivative on y within 5x5 window)  
1. Otsu threshold calculation.  
1. Image contrast modification.  
   1. Files required:   
      - samples/nature.bmp  
      - data/nature.contrast.0.5.bin  
      - data/nature.contrast.1.5.bin  
    1. Output:   
       - samples/test6_1.png (reducing contrast to 0.5)  
       - samples/test6_2.png (increasing contrast 1.5 times)  
1. Perspective transform on a picture.  
   1. Files required:     
      - sampls/chessbox.bmp  
      - data/chessbox.perspective.transform.bin  
   1. Output:   
      - samples/test7.png (picture rotated along y-axis for 30º)  
1. Histogram of gradients calculation.  
   1. Files required:   
      - samples/nature.bmp  
   1. Output:     
      - samples/test8.png (values obtained)  
1. Scale Invariant Feature Transform.  
   1. Files required:  
      - samples/book.png  
   1. Output:   
      - Text: List of keypoints matching.  
1. CBLAS matrix multiplication.  
1. Convolutional network of 11x11 on 225x225 with uniform weights.  
1. Convolutional network of 5x5 on 27x27 with non-uniform weights.  
1. Convolutional network of 5x5x4 on 27x27x8 partitioned by 2.  
1. Stroke Width Transform (text detection).    
   1. Files required:   
      - samples/text-detect.png  
   1. Output:   
      - Text: Number of texts detected. For each detection, x, y, width and height of the rectangle.  
1. Brightness Binary Feature (face cascade detection).  
   1. Files required:   
      - samples/face (folder with cascade.txt and stage-0.txt to stage-15.txt files)  
      - samples/suit.png  
   1. Output:   
      - Text: Number of faces detected. For each detection, classification confidence and x, y, width and height of the rectangle.  
  

  

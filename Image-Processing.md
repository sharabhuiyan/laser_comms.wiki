# Server Code (python): 
Created an images database using `sqlite` that stores the name of the image, its pixel values, and the time it was downloaded. We convert image pixels into rgb565 format so that it can be easily process on the ESP32 side when we are pushing images to our tft screen. 

In our request handler, that handles our interactions with our embedded systems we take into account if we are dealing with a new image request or a specific part of image data. 
 
# Arduino Code:

Determines if we are looking for a new image from the server or if we are attempting to currently upload an image. In the case where we are uploading an image, we send continuous requests to our server to send us pixel data in chunks so that we can upload the received part of the image onto the ESP32.
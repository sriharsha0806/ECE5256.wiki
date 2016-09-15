Welcome to the ECE5256 wiki!
NOTE: Human eye perceives color and luminance differently than the sensor on our smart phone or digital camera
When twice the number of photons hit the sensor of digital camera, it receives twice the signal(a linear relationship) where as our human eyes work in nonlinear fashion. We perceive the amount of light as only a fraction brighter. 
In order to account for this we can apply gamma correction, a translation between the sensitivity of our eyes and sensors of a camera.

scale the intensities of pixel to the range [0,1.0], apply the transform amd then scale the image back to the range [0,255]

The images of nuclear whole body scan, used to detect disease such as bone infection and tumors. Our objective is to enhance this image by sharpening it and bringing out more of skeletal detail. The narrow dynamic range of pixel intensity levels and high noise content make this image difficult to enhance.



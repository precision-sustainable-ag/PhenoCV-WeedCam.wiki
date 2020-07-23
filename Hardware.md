We will start by describing the hardware we should use, as researchers to monitor weeds in the field and to know if our experiments on sustainable/organic agriculture and the use of cover crops have a positive effect on non-emergence of weeds and the effect of these on cash crops.

In this first phase, the idea is that the field team can go into the field with the camera and take information from the transects, determine the type of weeds that have emerged, and determined the height and area above the ground of the weeds.

![](https://github.com/precision-sustainable-ag/OAK-D-Weed-Cam/blob/master/Hardware/bip_picture_idea.png)

https://www.crowdsupply.com/luxonis/megaai

https://github.com/luxonis/depthai-hardware


We had to change the reference of the camera we were going to use, as the OAK-D (BW1098OBC) was out of stock. Basically, we will use the same elements, but not integrated into a single board. This new version of the camera (BW1098FFC) has three FFC ports and has the advantage of changing the stereo module baseline to get shorter minimum depth distances.

[Here the new camera (BW1098FFC) link.](https://docs.luxonis.com/products/bw1098ffc/)

![We need to use DepthAI on our existing host (RPi). Since the AI/vision processing is done on the Myriad X, a typical desktop could handle tens of DepthAIs plugged in (the effective limit is how many USB ports the host can handle)](https://docs.luxonis.com/images/products/depthai-edition-usb.jpg) ![4K, 60Hz video camera with 12 MP stills and 4056 x 3040-pixel resolution.](https://docs.luxonis.com/images/products/color-camera.jpg) ![Depth + AI are needed, we need to use a modular, high-frame-rate, excellent-depth-quality cameras which can be separated to set up the stereo baseline.](https://docs.luxonis.com/images/products/stereo-cameras.jpg)

We need to use DepthAI on our existing host (RPi). Since the AI/vision processing is done on the Myriad X, a typical desktop could handle tens of DepthAIs plugged in (the effective limit is how many USB ports the host can handle). 4K, 60Hz video camera with 12 MP stills and 4056 x 3040-pixel resolution. Depth + AI are needed, we need to use a modular, high-frame-rate, excellent-depth-quality cameras which can be separated to set up the stereo baseline.

[Connecting video cameras via FFC ports](https://www.youtube.com/watch?v=KQlFvodQ3nM)

**Minimum Depth Distance Calculation**



**CAD desighn**
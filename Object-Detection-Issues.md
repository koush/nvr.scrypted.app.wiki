If your Scrypted NVR is having issues with Object Detection, do the following:

## 1. Verify Motion Sensor

You can check if motion events are being reported from the camera in the Events tab.

<img width="808" alt="image" src="https://user-images.githubusercontent.com/73924/230681469-783cd4e2-9a20-4b47-aba1-c2d6e92e20d8.png">

## 2. Verify Object Detector

Navigate to the appropriate Detector (CoreML on Mac, TensorFlow Lite on Linux, etc), and save/drag this test image into to the detector:

<img width="360" alt="image" src="https://user-images.githubusercontent.com/73924/230690188-7a25983a-0630-44e9-9e2d-b4ac150f1524.jpg">

The results should look similar to this:

<img width="360" alt="image" src="https://user-images.githubusercontent.com/73924/230690065-2623baa0-69c1-481a-901b-9ce4213b2ce3.png">


If your Scrypted NVR is having issues with Object Detection, perform the following tests to determine where it is broken. Then let koush know results on Discord's #nvr channel.

## 0. Rerun Installer

If this is a local (not Docker) installation, rerun the install script.

## 1. Verify Motion Sensor

You can check if motion events are being reported from the camera in the Events tab.

<img width="808" alt="image" src="https://user-images.githubusercontent.com/73924/230681469-783cd4e2-9a20-4b47-aba1-c2d6e92e20d8.png">

## 2. Verify Object Detector

### Image

Navigate to the appropriate Detector (`CoreML` on Mac, `OpenVINO` on Linux or Windows, etc), and save/drag this test image into to the detector:

<img width="360" alt="image" src="https://user-images.githubusercontent.com/73924/230690188-7a25983a-0630-44e9-9e2d-b4ac150f1524.jpg">

The results should look similar to this:

<img width="360" alt="image" src="https://user-images.githubusercontent.com/73924/230690065-2623baa0-69c1-481a-901b-9ce4213b2ce3.png">

### Video

Navigate to a camera within the Management Console that has a person or car within view. Deselect `Scrypted NVR Object Detection` (if it is selected). Select CoreML/OpenVINO/TensorFlow, whatever was installed automatically. 

<img width="360" alt="image" src="https://user-images.githubusercontent.com/73924/230690707-2226bd09-dc74-4cb9-be66-14ae7de411c2.png">

Click Analyze.

<img width="360" alt="image" src="https://user-images.githubusercontent.com/73924/230690743-4278f538-abbd-4e79-a85a-ffdd08a0eaf9.png">

Verify the video detection highlights the car or person with a red box.

<img width="360" alt="image" src="https://user-images.githubusercontent.com/73924/230690855-4cec5488-8318-4bb0-96ad-4f8d4a7d619c.png">


## 3. Verify Scrypted NVR Object Detection

1. Deselect the detector (CoreML/OpenVINO/TensorFlow).
2. Select `Scrypted NVR Object Detection` (which was selected prior to the test).

This step is like the previous step, except the image and video detection tests are performed on the `Scrypted NVR Object Detection`. The NVR Object Detection will only show the red detection boxes when an object is actively moving in view.

<img width="360" alt="image" src="https://user-images.githubusercontent.com/73924/231005720-21f5f85d-268c-41a4-97dc-fc92a1578c9d.png">

After this step, `Scrypted NVR Object Detection` should once again be enabled on the camera.

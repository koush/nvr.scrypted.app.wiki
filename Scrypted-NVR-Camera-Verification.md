## 1. Verify Motion Sensor

1. Trigger motion on the camera by waving in front of it.
2. Navigate to a camera within the Management Console.
3. Check if motion events are being reported from the camera in the Events tab.

The camera must have a functional motion sensor, otherwise the smart detections will not be triggered.

<img width="808" alt="image" src="https://user-images.githubusercontent.com/73924/230681469-783cd4e2-9a20-4b47-aba1-c2d6e92e20d8.png">

## 3. Verify Object Detection

1. Navigate to the camera within the Management Console.
2. Select the `Object Detection` Settings pill.
2. Click Analyze.

<img width="360" alt="image" src="https://user-images.githubusercontent.com/73924/230690743-4278f538-abbd-4e79-a85a-ffdd08a0eaf9.png">

3. Open the camera stream in the Management Console.
4. Verify the video detection highlights cars and person with a red box.

<img width="360" alt="image" src="https://user-images.githubusercontent.com/73924/230690855-4cec5488-8318-4bb0-96ad-4f8d4a7d619c.png">

5. If there is nothing in view of the camera to detect, click the `Console` button and verify nothing is detected in the logs.

<img width="360" alt="20230409_194808_Firefox@2x" src="https://user-images.githubusercontent.com/73924/231005448-805cd9f2-41d2-4c68-a546-653f64d616e8.png">


# Troubleshooting

If the previous steps failed, there are [troubleshooting steps](https://github.com/koush/nvr.scrypted.app/wiki/Object-Detection-Troubleshooting) to diagnose the issue.

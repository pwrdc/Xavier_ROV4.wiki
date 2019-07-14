As Yolo is one of the key components in the ROV project, it has several Manual Tests provided in the package.


## General testing of Yolo Neural Network
The general test is located at tests/manual/test_yolo_model.py. To start it you need to cd into the project root folder (XAVIER_ROV4), and then execute this command:
```console
[robocik@jetson Xavier_ROV4]$ python3 -m tests.manual.test_yolo_model
```
You can also visualize output to check if there are any problems eg. with coordinates
```console
[robocik@jetson Xavier_ROV4]$ python3 -m tests.manual.test_yolo_model --visualize
```
You should see something like this:
![](https://github.com/DominikWasiolka/Xavier_ROV4/raw/Documentation/docs/images/yolo_test_image.png)
**!!! IMPORTANT !!!**

When you are visualizing output, you should press any key to close a window. Pressing "x" in the right corner of the window will close it, but the application will still be running in the background stealing you GPU resources. It's a known problem in OpenCV. If you pressed x by accident, you need to forcefully kill the app in console, e.g. by 
```console
[robocik@jetson Xavier_ROV4]$ killall -9 python3
```
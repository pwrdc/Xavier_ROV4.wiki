Xavier_ROV4/tasks/torpedoes/locator/cv_solution/cpp_code/

Code is used to find lever coordinates. It was created with usage of OpenCV 4.1 library. It is based on Probabilistic Hough Lines algorithm which finds lines on a lever contour on thresholded image (both functions included in additional library - ImageProcessing).

Program adds all the found lines' middle points coordinates (x and y) and finds it average, so the outcome is center of the lever coordinates.

getLeverCoordinates returns map X:x_coordinates, Y:y_coordinates

map<string, double> HolderDetector::getLeverCoordinates(Mat frame)
{
 
    Mat clonedFrame = frame.clone();
    vector<cv::Vec4i>lines = findLinesParameters(clonedFrame);
    
    double x = 0, y = 0;
    int counter = 0;
    
    for (auto line : lines)
    {
        y += abs(line[1] + line[3])/2;
        x += abs(line[0] + line[2])/2;
        counter++;
    }
    x /= counter;
    y /= counter;

    map<string, double> coordinates;
    
    coordinates["x"] = x;
    coordinates["y"] = y;
    
    return coordinates;
}
Xavier_ROV4/tasks/casket/locator/cv_solution/cpp_code/

Code is used to find the center lever's line coordinates. It was created with usage of OpenCV 4.1 library. It is based on Probabilistic Hough Lines algorithm which finds lines on a lever contour on thresholded image (both functions included in additional library - ImageProcessing).

Program counts average coordinates of all found lines' parameters and calculates x(1,2) and y(1,2) which stands for extreme coordinates of line.

getLeverCoordinates returns map X1:x1_coordinates, X2:x2_coordinates, Y1:y1_coordinates, Y2:y2_coordinates

map<string, double> VampireLeverDetector::getLeverCoordinates(Mat frame)
{
	Mat clonedFrame = frame.clone();

    vector<cv::Vec4i>lines = findLinesParameters(clonedFrame);

	for (size_t i = 0; i < lines.size(); i++)
	{
		Vec4i l = lines[i];
		line(image, Point(l[0], l[1]), Point(l[2], l[3]), Scalar(0, 0, 255), 3, CV_AA);
	}

	imshow("iamge", image);
	waitKey(0);
    
    double x1 = 0, y1 = 0, x2 = 0, y2 = 0;
    int counter = 0;
    
    for (auto line : lines)
    {
		x1 += line[0];
		y1 += line[1];
		x2 += line[2];
		y2 += line[3];
		counter++;
	};

	x1 /= counter;
	y1 /= counter;
	x2 /= counter;
	y2 /= counter;

	normalizeCoordinates(x1, y1, frame);
	normalizeCoordinates(x2, y2, frame);

    map<string, double> coordinates;
    
    coordinates["x1"] = x1;
    coordinates["y1"] = y1;
	coordinates["x2"] = x2;
	coordinates["y2"] = y2;

    return coordinates;
}
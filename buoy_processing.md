Maintainers: [Naishadh Parmar](https://github.com/naishadhparmar)

## Package `vision_layer/buoy_processing`

The vision layer consists of a package `buoy_processing`. `buoy_processing` consists of `buoy_processing` node and a corresponding `buoy_processing.launch` launch file. 

`buoy_processing` node takes it input from the topic `/hardware_layer/hardware_camera/camera/image_raw`. This input is of type [`sensor_msgs/Image`](http://docs.ros.org/api/sensor_msgs/html/msg/Image.html). This image cannot be used by OpenCV for processing purposes. So `[cv_bridge](http://wiki.ros.org/cv_bridge)` is used to convert this image to [`cv::Mat`](https://docs.opencv.org/2.4/modules/core/doc/basic_structures.html) type. This can now be used by OpenCV for processing. 

The image obtained as `cv::Mat` is thresholded using lower threshold BGR values and upper threshold BGR values passed to `buoy_processing` node as params. Contours are applied to this image. The contour with the largest area is selected. The center of this contour is calculated using moments. That gives the `x` and `y` values of the buoy. For the `z` value of the buoy, the following formula is used:
```
z = (known_width * focal_length) / apparent_width
```
`known_width` and `focal_length` are passed as parameters to the node. The `x`, `y` and `z` values of the node are published on the topic `/vision_layer/buoy_processing/buoy_coordinates` as a [`geometry_msgs::PointStamped`](http://docs.ros.org/api/geometry_msgs/html/msg/PointStamped.html).
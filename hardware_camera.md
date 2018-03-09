Maintainers: [Naishadh Parmar](https://github.com/naishadhparmar)

## Package `hardware_layer/hardware_camera`

The hardware layer consists of a package `hardware_camera` which consists of a launch file `camera.launch`. This launch file launches a `usb_cam_node` node named `camera` from package `usb_cam` and remaps the image feed to `/hardware_layer/hardware_camera/camera/image_raw`.

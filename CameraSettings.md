Camera settings are used by several layers of the Robot Vision API to create accurate estimates for target locations.

## Creating a CameraSettings object
- **inverted**: Determines whether the camera is upside down or not. If your camera is upright, you can set this to false.
- **fov**: The field of view of your camera in degrees, use the camera's documentation to determine these values. Here is the [WPILib documentation](https://wpilib.screenstepslive.com/s/currentCS/m/vision/l/288986-calibration) on calibration your camera.
- **resolution**: This is the resolution of your camera's image in pixels. You can set the resolution of your camera in Java using `camera.setResolution(width, height)`

```Java
CameraSettings cameraSettings = new CameraSettings(inverted, fov, resolution);
```
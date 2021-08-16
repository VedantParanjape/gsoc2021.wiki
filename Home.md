# Libcamera 
This is Google Summer of Code 2021 project under Libcamera aimed at achieving:
1. Add support to Libcamera's gstreamer element to support multistreaming.
2. Add unit test to test gstreamer element functionality in Libcamera.

## Project Details

* Name: Vedant Paranjape
* Mentors: Paul Elder, Nicolas Dufresne
* Organization: Libcamera
* Code: https://git.linuxtv.org/libcamera.git/
* Project Page: https://summerofcode.withgoogle.com/projects/#6332672818806784
* Progress log: https://ve0x10.in/gsoc2021/
* Midway Blog: https://ve0x10.in/blog/2021/07/19/gsoc-libcamera.html

## Brief overview

The GStreamer libcamera element allows libcamera to be used in GStreamer pipelines. Libcamera supports simultaneous streaming, for example having lower quality one stream for preview, while another higher quality one is used for recording. This project extends support for the GStreamer libcamera element to support this multistreaming.

## Usage

Multistream is supported on devices with IPU enabled camera pipeline and Raspberry Pi. This will only work on those devices.
1. Install libcamera and gstreamer using this guide: https://libcamera.org/getting-started.html
2. Run the following command on the terminal 
    ```
    gst-launch-1.0 libcamerasrc name=src src.src ! queue ! videoconvert ! autovideosink src.src_0 ! queue ! videoconvert ! autovideosink
    ```

### If it runs rightly you should see such two windows with camera output as follows:

![](https://ve0x10.in/blog/assets/gsoc-log-1/multistream-pass.png)

## Examples

This functionality can be tested using code, the example codes are [here](https://github.com/VedantParanjape/gstreamer-libcamerasrc-examples)
1. [Single Stream](https://github.com/VedantParanjape/gstreamer-libcamerasrc-examples/blob/master/singlestream.c) 
2. [Multi Stream](https://github.com/VedantParanjape/gstreamer-libcamerasrc-examples/blob/master/multistream.c)
3. [Using Device Provider](https://github.com/VedantParanjape/gstreamer-libcamerasrc-examples/blob/master/device-provider.c)

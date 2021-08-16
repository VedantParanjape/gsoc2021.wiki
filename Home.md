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

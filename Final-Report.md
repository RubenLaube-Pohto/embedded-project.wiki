# Overview of the Project

## The Project Plan

See [Start Report](start-report).

## Implementation of the Project Plan

Video stream is sent from a RaspberryPi to the backend server where it is processed by object recognition algorithms. Then a user can view the stream and additional user interface through a browser.

Technologies used:

| Component | Tech | Notes |
| :---: | :---: | :--- |
| RaspberryPi | Python, ffmpeg, IBM Bluemix IoT, Node-RED, OpenCV | Streaming service |
| Backend server | ffmpeg, nodejs, OpenCV, IBM Bluemix, Watson, etc. | Stream processing, Http server |
| Client | angular, IBM Bluemix | Browser client for user |

### RaspberryPi

The RaspberryPi will initially capture video and monitor for movement. If movement is detected, a message is sent to the backend from which message travels to the frontend client app. Then the user can choose to view the stream.

### Backend

Backend handles the messages between RaspberryPi(s) and frontend. Backend is responsible for visual recognition.

### Frontend Client

Client provides a user interface for the user.

## Test your product according to your test protocol

Testing will mostly be done manually in order to confirm that the main features are working as intended.

At this point a RaspberryPi was able to send video over the internet to a server on DigitalOcean. Then it was possible to view the stream with a simple ffmpeg client.

### Server Setup for Testing

```shell
sudo apt install ffmpeg
ffserver
# Open [address]/stat.html
```

Default configuration file: `/etc/ffserver.conf`. See `example-ffserver.config` in source code for further info.

## Problems

Video seemed to lag a lot and the time between image capture and display on browser increased linearly for the duration of the stream. Most likely it's an issue with our streaming settings and the capabilities of the server used.

Original idea was to stream video from multiple devices but this could lead to performance issues. Because the available resources are not that high, the design was changed to have still images locally on devices and then have the video stream on demand.

## Future Plans

IBM's Bluemix could be used for providing the backend and frontend servers. Also the Visual Recognition service could be something to look into.

## Summary

As an end result a user can view a video stream sent by a RaspberryPi over the internet. The stream will be processed in order to provide the user with an UI displaying the moving objects in a scene inside distinct UI components.

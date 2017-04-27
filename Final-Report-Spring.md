# Overview of the Project

## The Project Plan

See [Start Report](start-report).

## Evolvement of the Project Plan

Initially the plan was to have RaspberryPi send a video feed to the cloud that could then be processed with object recognition algorithms. This had to be abandoned because of the high resource requirements. We did not have the bandwidth or the computational power available for a free project on Bluemix.

The plan was changed to have RasperryPi capture images when triggered and then process those on the cloud. There would also be a user interface for browsing the images and relevant visual recognition data. Image capture could be triggered from a Telegram client or from the web UI.

## Implementation of the Project Plan

Image capture could be triggered from a smart phone with Telegram and a custom bot. The capture event went to Bluemix where a running Node-RED instance was listening. It then passed the event through IBM IoT Platform, which then delivered the command to the RaspberryPi we wanted. The image was taken and uploaded to Cloudant DB which was also on Bluemix. The RaspberryPi then sent a capture complete event through IoT Platform back to Node-RED which sent the image to the Telegram client.

A frontend application was also made for browsing images captured by the selected RaspberryPi. The frontend app used a protected backend api for getting the relevant data. The backend was able to connected to the IoT Platform and Cloudant DB. Both frontend and backend were also hosted on Bluemix.

### Technologies Used

Everything was run on IBM Bluemix except the RaspberryPi ofcourse.

| Component | Tech | Notes |
| :---: | :---: | :--- |
| RaspberryPi | Node-RED with plugins for IBM Iot Platform and Cloudant | Image  capture |
| Node-RED Backend | Node-RED with plugins for IBM Iot Platform, Cloudant and Telegram | Event broker; Handle messaging between components |
| Frontend Client | Angular | Browser client for user |
| Backend | NodeJS, Passport.js, JWT, Cloudant, IoT Platform | Browser client backend |
| Smart Phone | Telegram | Telegram app with custom bot |

### RaspberryPi

The RaspberryPi captured images when triggered and sent them to Cloudant.

### Node-RED Backend

Node_RED ackend handled the messages between RaspberryPi(s) and Telegram.

### Frontend Client

Client provided a user interface for the user.

### Backend

Backend handled requests from the frontend and was used for getting data back to the frontend.

## Test your product according to your test protocol

Testing was done manually in order to confirm that the main features are working as intended.

It was possible the trigger the image capture from Telegram and then have the captured image returned to the Telegram client. Also browsing the images in Cloudant was possible through the frontend app.

## Problems

Node-RED crashing.

## Further Development

No further development is planned. If development was to be done, it would be cool to implement the Watson Visual Recognition module into the app as planned. Then the user could view this information alongside the image on the frontend app.

## Summary

As an end result a user can trigger image capturing remotely and view captured images in any browser.

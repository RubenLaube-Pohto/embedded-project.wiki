# Chosen project work

Computer vision project with RaspberryPi.

The camera of a RaspberryPi is used to capture image data which is then streamed to a web server. On the web server the video stream is processed with an object recognition algorithm. The processed stream and an UI will be available as a web service over the Internet.

The service should scale with the addition of other RaspberryPis by displaying them on the UI as made available.

# Design schedule

Hardware will be ready by December 2016. Programming will be done during the next spring.

# Type up a block diagram of the project

![block diagram](block-diagram.png)

# Test for design (design the test method)

- Camera works and is able to capture image data
- Server is up and running

# Hardware needed

Components used:
- 1 + n RaspberryPi 2 with camera
- a server computer, possibly on DigitalOcean

# Calculate the cost of the project

RaspberryPis are provided by the school. The server can be run with GitHub Student Pack. No other costs for the project.

# Evaluate the bottle necks of the project

- Server processing capacity. Low end server can't process all the data fast enough and a more powerful one costs more.
- Network connectivity issues. Stream needs a reliable connection to the server.
- Technical knowledge of the team members.

# Stream-based Analysis Ecosystem

## Introduction

This self-hosted solution provides a way to gather data from sensors and stream it in real time to a time-series database. This solution was projected for remote data gathering for scientific studies, for which it can be extended to add new sensors in a matter of minutes

## Functionalities

* Support for computer-native sensors, both periodic (facial orientation) and aperiodic (keyboard typing)
* Support for sensors on external devices that can communicate via MQTT (HRV via smartwatch)
* Ability to add new sensors statically easily
* Desktop app (via PyQT6) for sensor control
* Stream-based pipeline using Kafka and Mosquitto

### Planned features

* Ability to register new sensors dynamically via MQTT
* Ability to see gathered data
* Server-side dashboard for aggregate data visualization
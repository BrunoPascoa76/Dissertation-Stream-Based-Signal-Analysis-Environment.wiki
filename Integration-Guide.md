## Data ingestion

To ensure the system's flexibility, I have adopted an open integration model using MQTT, in which 3rd-party systems or sensors can send collected data directly to the server, without relying on the primary client application.

### MQTT Topic Structure
Measurements must be sent to the topic sensors/<sensor_name> in JSON format with QoS 1.

### Measurement format:
Measurement data must follow the following schema:
```json
{
   "timestamp": int,
   "uuid": string,
   "measurement_name": value
}
```
Field descriptions:
* timestamp: the timestamp where the value was gathered, in epoch ms
* uuid: a string identifier unique to each user (uuid4 is recommended)
* measurement_name: one or more key-value pairs representing the gathered data (any field besides timestamp and uuid will be considered a measurement)
   * Due to influxdb-specific requirements, only integers, floats, booleans, and strings are accepted, and the type must remain consistent within the same measurement

### System Health Monitoring

To facilitate system monitoring and ensure end-to-end connectivity, the central MQTT broker auto-publishes a heartbeat message to a dedicated topic.
* Topic: healthcheck
* Interval: Every 30 seconds
* Usage: External clients can subscribe to this topic to verify that the broker is online and reachable. If a heartbeat is missed, clients should initiate local buffering of sensor data until connectivity is restored.
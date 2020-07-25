### General info
The irrigator is similar to a [generic sensor](https://github.com/iotprojectMPEG/mainproject/wiki/Sensors). The main difference is the presence of an MQTT subscriber.

### MQTT subscriber
* It waits for MQTT message from the [irrigation strategy](https://github.com/iotprojectMPEG/mainproject/wiki/Irrigation-Strategy).
* When the message is received, it publishes an MQTT message containing the duration of irrigation, which is then collected by the ThingSpeak adaptor and published on ThingSpeak.
* It _virtually_ starts the irrigation (**irrigate()** function).

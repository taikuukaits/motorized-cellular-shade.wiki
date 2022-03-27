Some things I had to keep in mind when implementing this.

* MQTT Explorer is amazing for debugging this, shows you all the messages sent on the broker.
  * One note here though, it shows the 'retain' flag only after you connect. Sending a message with retain does not show the retain flag right away in explorer. You must disconnect and reconnect to see the flag. This is important if you are trying to debug retain.  
* Payload sizes were too large, had to increase the default PubSubClient buffer. 
  * The publish method returns a success boolean, added a wrapper method to print to serial if this is false which is how I eventually realized this was the problem. 
  * The max message size includes the header so technically even if you are below the buffer size your message might still be too large. I'm not sure if there is a way to detect it. At least for now large messages will print an error to serial. 
* Discovery message was retained despite not setting the retain flag on publish. 
  * This one was 'interesting', basically my buffer was a character so the example I was using which passed length, was being automatically cast to the retain flag. I was accidentally calling [this](https://github.com/knolleary/pubsubclient/blob/2d228f2f862a95846c65a8518c79f48dfc8f188c/src/PubSubClient.cpp#L440) method but I thought I was calling [this](https://github.com/knolleary/pubsubclient/blob/2d228f2f862a95846c65a8518c79f48dfc8f188c/src/PubSubClient.cpp#L444) method instead. That is a bug with the example code I used as a reference.

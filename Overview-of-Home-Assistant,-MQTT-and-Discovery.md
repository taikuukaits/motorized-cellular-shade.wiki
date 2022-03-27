# Forward

This page exists because I had difficulty understanding Home Assistant and the MQTT add-on. I think this confusion stems from two things. First I think there is some language turmoil where things are being renamed but not have not been fully migrated. Second I think the language currently being used is not always consistent. 

An example to pick on for turmoil is 'components' have been renamed to 'integrations', the glossary says 'integrations used to be known as components' yet every core integration still lives under 'homeassistant/components/' and the developer docs will still say things like 'components are also able to' where I think they mean 'integration'. 

An example for inconsistent language is the glossary defines an entity as 'representation of a single control or data point' and a device as 'a named collection of entities' but then in the developer docs will say things like 'a fan entity is a device'. I would argue here they use 'device' in an inconsistent manner. 

Home Assistant is obviously a complicated project with a lot of moving parts so I completely understand. It's also fair to say a deep understanding is not needed to effectively use Home Assistant. That being said, I am hoping this can help shed some light on how Home Assistant, MQTT and Discovery work. 

# Home Assistant Terms

* An entity is a single atomic thing that can be observed or controlled. A temperature sensor is an entity.
* A device is a collection of entities or any logical unit of entities. A single entity can be a device or an entity may be part of multiple devices. A thermostat with a temperature and humidity sensor is a single device with two entities. 
* An entity has a state, this could be 'off' and 'on' for a light. 
* Integration broadly refers to an add-on which adds entity integrations or service integrations or platforms. 
* An entity integration represents a type of entity - it is the entity subclass - so a light, a sensor, a button are all types of entities or entity integrations. Note that in the docs a 'light' is a 'light integration'. 
* A platform implements the behavior of the entity. So a 'light entity' with the hue platform is turned on and off by calling the hue api. A 'light entity' doesn't necessarily mean anything, at least until some platform drives the light's behavior. 
* A platform typically implements it's own entity integration, so the Hue Platform has a HueLight that extends Light. 
* An entity service is a way to control your entities. The hue platform can add a service that works on all hue light entity integrations. This service can be called. For example anything can turn a light on by calling the 'light.turn_on' service. The hue platform implements the light.turn_on by calling the hue API.
* An add-on is a collection of integrations and/or platforms. 

### An aside on component

As per the glossary, component was renamed to integration. It is not clear if component still is important on the developer side, there are still things like the 'component checklist' in the dev docs. A component seems like it is equivalent to an 'entity integration'. It's not clear to me why Component was dropped, it seems like it may have been confusingly applied so while it may have made sense to drop it, I think it needed a clearer new name. 

# MQTT overview

With some basics defined for Home Assistant I think we know enough to start talking about MQTT. MQTT is a messaging protocol, I don't want to go too deep  but essentially you as an MQTT client can subscribe to receive messages and can publish or send messages. All messages are sent and received on a 'topic'. The topic lets particular MQTT clients receive only messages they care about. 

For example if all clients listen to the topic 'greetings' and a client publishes the message 'hello' to the 'greetings' topic, all clients would receive that message. If I publish a message to the 'goodbye' topic but no client has subscribed, no client receives that message - even if they were subscribed to the 'greetings' topic. 

The MQTT server that handles the sending and receiving of messages is called the broker. Typically you let the MQTT add-on host the broker for you, but if you wanted multiple Home Assistant instances but only one MQTT instance, you could host the broker externally and connect each Home Assistant to it instead.

## How the UI works

If you are like me you may now be wondering how the UI works. When you click on say a button in the UI it calls the service. So in the case of a setting the cover position it calls the 'cover.set_cover_position' service. When rendering the entity the card can access the state of the entity. Home Assistant provides a way to get the state 'state = hass.states[entityId]' and say the position can be accessed 'state.attributes.current_position'. 

_I am not sure how Home Assistant chooses the default card for an entity when the dashboard is driven by Home Assistant. There also doesn't appear to be a cover card, but still looking into that at the time of writing._ 

# MQTT add-on

The MQTT add-on listens to messages from an MQTT broker and does the appropriate Home Assistant thing for each message. For example when the MQTT integration receives a message on the 'discovery topic' it can automatically create the appropriate entity in home assistant. For example when Home Assistant says to turn a light on and that light uses the MQTT platform, a message is published on that light's state topic.

The MQTT add-on has it's own definition of 'component' but they translate to entity integration - in this case these are the MQTT integration entities you can create using the MQTT discovery topic. The MQTT discovery topic is simply a topic with a specific name. When it gets messages on this topic it knows you are creating an entity or a device and does the work in Home Assistant. If the entity already exists it updates it. For example when you send a discovery message with component 'cover' the actual entity that is created on Home Assistant is an MqttCover that extends MqttEntity and CoverEntity.

When Home Assistant wants to change the state of an entity, say open the cover, it would call the entity's service 'cover.open_cover' which is actually delegated to the MQTT platform (because the entity is of the MQTTCover type). In this case, the MQTT 'open_cover' entity service would publish a message to the cover's command topic. When the cover has finished moving it publishes to it's state topic. The MQTT platform would receive the message and update the entities state in Home Assistant. 

_One thing I am not sure about is how the service call is sent to the platform. If I specify 'light.on', how/why is that sent to the MQTT platform and is it exclusive? Or is it sent to both the light integration and the mqtt integration. Do that matter? It seems like the standard 'light.on' is a no-op, so my assumption is it is sent to both._

# MQTT Discovery

This has all been a long winded build up to explain how MQTT discovery works. 

## Discovery Topic 

The MQTT add-on discovery topic takes this form:
`<discovery_prefix>/<component>/[<node_id>/]<object_id>/config`

* The discovery prefix is the topic the MQTT add-on uses for entity and device creation. 
* The component is which integration entity the MQTT add-on will create. 
* The node_id is typically used as the device name.
* The object_id is typically used as the entity id (kind of). 

The add-on drives the discovery prefix. You may want to change it if you need to distinguish home assistant instances but otherwise it is usually left as 'homeassistant'. For example say you had two Home Assistant instances and only one MQTT broker serving both. One Home Assistant would use the discovery prefix 'homeassistant1' and the other 'homeassistant2'. This would let each MQTT device choose which Home Assistant it is being discovered on. 

If you are writing a script that is deployed once, the node_id and object_id are much less important. In the case of a script like this one, where we are deploying the 'same' script to multiple devices, we actually care about the node_id and object_id. Specifically we don't want one device to be accidentally receiving the messages meant for another device. Similarly we want the device to appear properly in home assistant with the proper entity relationships. 

In the case of each device having multiple entities, the node_id will be matched to the device_id and the object_id will be the name of the particular entity. So for a device id of 'kitchen-blinds' with a number entity named 'max-steps', we would use 'homeassistant/number/kitchen-blinds/max-steps/config'. The issue here is that let's say we named this "Max Steps". The problem is the entity id comes from the name and in this case the name would not be unique. We can override that by setting 'object_id'. An appropriate object_id I think would be 'kitchen-blinds-max-steps'. 

### The Discovery payload

Now that we know the topic we will be sending too, we can start to construct our payload. The payload differs depending on what type of 'MQTT component' you are creating. What I want to briefly focus on is the 'state_topic' and the 'command_topic'. These are how your MQTT device will communicate with home assistant. The state topic is how you SEND your information and the command topic is how you RECEIVE your information. Both of these are again highly dependent on the 'component' you are creating. For example a sensor would not have a command topic. The payload expected on the state topic depends on the component, a button state topic for example expects a default payload of 'PRESS'. 

### Device and Device Id

All of the entities for the same device should include the device id. This is covered in more detail in the particular MQTT component you are using. But basically you just need to provide a device identifier in the 'config' (discovery) payload. In the case of this script, all the components will share the same device id.

### Availability

MQTT supports a feature called 'last will and testament' and the Arduino PubSubClient also supports last will. After the device boots, send "online" to the availability topic (with retain). As your last will message you send "offline" to the availability topic (with retain). Retain simply means that when someone subscribes to the topic they will receive the last message sent. This is a feature of MQTT. We use retain here so that the current availability is always well available for Home Assistant. If it subscribes while the device is offline, the MQTT broker will still deliver the last offline message because it was retained. 

### An aside on 'device_class' 

This is another case of confusing language. In this case 'device_class' is a subtype of entity and it seems like it's mostly used in the UI. Not all entities have a device class. For example a 'switch' can have a device class of 'outlet' or 'switch' which changes which icon you see in the UI. It is an optional field in most cases. Unconfirmed but it seems to mostly be about what icon is shown. 

# Wrapping Up

That sums up what I think you need to know - or what I wished I think I needed to understand to write my scripts. Everything else is picking the MQTT component and constructing your payloads to that specific component.
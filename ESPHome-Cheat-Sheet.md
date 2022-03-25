This is to help remember or understand some of the terms used by Home Assistant or ESPHome.

# Definitions
* component: The ESPHome name for a thing. A stepper, a cover, a switch, a button.
* cover: The Home Assistant device for things like shades, blinds and garage doors. 
  * https://www.home-assistant.io/integrations/cover/
* platform: Is essentially the implementation. So you specify 'stepper' lets say and the platform is one of the drivers say 'A5944' or 'ULN2020'
* template or lambda: Refers to a component where the behavior is defined with an anonymous function (lambda). 
  * https://esphome.io/components/sensor/template.html
* 'platform: homeassistant': Let's you read a numerical value out of home assistant.
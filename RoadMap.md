# 1.0.0 
End of 2019


## Main Projects

* Ticlo Core
* Ticlo UI
  * use ticlo model to drive react component
* Ticlo Editor
  * edit browser side ticlo directly ( logic ticlo or ticlo UI), via popup html window
    * load ticlo src from ticlo server
    * load ticlo src from browser storage
    * load ticlo src from gist (TBD)
  * edit server side ticlo
* Ticlo Server (on HAPI)
  * server side ticlo
  * service to save load Ticlo UI projects
    * publish static Ticlo UI projects to dist folder (.js .html .css), .ticlo files are wrapped in js.

## Block Functions

### Core 
* math, string, logic operators
* raw js
* loop(dglux repeater) 
* custom ticlo class (dglux symbol)
* custom js class

### Utils
* http loader
* timer
* scheduler
* timeline (like flashplayer)

### Smart Control
* PID controller
* on/off switch with value feedback

### RaspberryPI sensehat

### Termux
* Androids sensors
* sms
* tts


## Service Functions
Services have a global config job, and the block function use in other jobs will share the same config

### Storage
* simple file store
* mongodb

### Alarm

### Oauth
  * twitter, facebook, google, github, etc

### Voice Control
* google home, alexa, homekit

### HAPI server feature
* Custom Rest API Handler
* Predefined Handler
  * github webhook
  * value point with read/write api

### i18n
* translate block


### IOT protocols
* MQTT
* Bacnet (TBD)
* Modbus (TBD)
* Niagara DGApi (TBD)
* Nest (TBD)
* Philips Hue
* Wemo

## Website
* Tutorial
  * if possible, made with Ticlo UI
* Block docs for designer
* API docs for ticlo package developer

## Demos

### some fun demo at launch
* public restroom iot demo with door sensor, door lock sensor, light switch, fan switch
* lego robot
* raspberrypi sensehat

## i18n
* i18n for docs and tutorial
  * for built in component
  * for 3rd party package
* i18n for ticlo UI project (i18n service)


# 2.0.0
End of 2020

## Scaling
* scale worker job with other ticlo instances

## better debugging (TBD)
* easy chrome debugging
* easy nodejs-chrome debugging
* ticlo call stack

### Chrome Extension (TBD)



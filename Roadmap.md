# Firmware roadmap

## General features
* [x] Make 'em light up
* [ ] Use EEPROM for non-volatile config
* [ ] Fading (color) transitions
* [ ] Watchdog(s)

## EEPROM configuration
* [x] Implement eeprom driver
* [x] Implement config read/write functions
* [ ] Use eeprom configuration
* [ ] Update eeprom configuration

## Networking
### WiFi
* [x] WiFi connectivity
* [ ] WiFi provisioning
* [ ] Handle WiFi disconnects
* [ ] DNS support
* [ ] mDNS support?

### MQTT
* [x] Connect to MQTT broker
* [x] Subscribe to topics
* [x] Publish messages
* [ ] Publish state on startup
* [ ] Finish all topics
* [ ] MQTT provisioning (broker + prefix)
* [ ] Handle MQTT disconnects
* [ ] TLS
* [ ] Authentication

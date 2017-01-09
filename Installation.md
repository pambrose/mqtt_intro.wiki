## Installation 

### OSX

To install mosquitto:
```bash
$ brew install mosquitto
```

To add mosquitto to launchd:
```bash
$ brew services start mosquitto
```
  
If you don't want to run mosquitto as a background service:
```bash
$ /usr/local/sbin/mosquitto -c /usr/local/etc/mosquitto/mosquitto.conf
```

### Docker

To run mosquitto as a docker service:
```bash
$ docker run -ti -p 1883:1883 -p 9001:9001 toke/mosquitto
```

Image details are [here](https://github.com/toke/docker-mosquitto)

### Raspberry Pi

```bash
$ sudo apt-get install mosquitto
$ sudo apt-get install mosquitto-clients
```

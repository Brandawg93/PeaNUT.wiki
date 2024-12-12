I had to do some googling and spend a good 30 minutes messing with the configuration to get it working, so I think providing better defaults users can just take, copy, paste and get everything working is a good idea. Especially for when you are running it on a dedicated Raspberry Pi Zero or similar to monitor your UPS. 

SSH into your device and decide where you want the docker-compose.yml and configuration.yml files to live. Personally I am partial to the ```/home/<user>/peanut``` path, which is what I'll be using. 

## What you must do:
- Replace ```<user>``` in the docker-compose.yml with your own. For example, the default ubuntu user is "ubuntu". 
- create a "peanut" directory (folder) in the /home/<user> directory.
- create a docker-compose.yml and a settings.yml in the peanut directory.


## docker-compose.yml
```yml
services:
  nut-upsd:
    image: instantlinux/nut-upsd
    container_name: nut-upsd
    devices:
      - /dev/bus/usb # Give container access to USB devices
    ports:
      - "3493:3493"  # Expose port 3493 to allow access from other devices (for example, I use it to add the UPS to Home Assistant for persistant data tracking, instead of using Influx DB and Grafana)
    environment:
      - API_USER=upsmon #default user, change if desired
      - API_PASSWORD=supersecretpassword1234 # your password, change to your own
      - DRIVER=usbhid-ups  # Default driver, change if needed
      - NAME=rightdesk # name of the ups, and is now required by the nut-upsd container if I understand correctly. 
      - DESCRIPTION=Andrei's Right Desk # description of the UPS, I usually put where it is located here.
      - SERVER=master #default, script priority
    restart: unless-stopped

  peanut:
    image: brandawg93/peanut:latest
    container_name: peanut
    volumes:
      - /home/<user>/peanut:/config
    ports:
      - 8080:8080
    environment:
      - WEB_PORT=8080
    restart: unless-stopped
```

## settings.yml
- HOST: docker automatically links containers that are in the same docker-compose file into a single network, but you need to access them by name instead of localhost or ip. Hence, the HOST is nut-upsd, and not localhost as in the default example. 
- PASSWORD: change it to the password in the docker compose. 

```yml
NUT_SERVERS:
  - HOST: nut-upsd 
    PORT: 3493
    USERNAME: upsmon
    PASSWORD: supersecretpassword1234
INFLUX_HOST: ''
INFLUX_TOKEN: ''
INFLUX_ORG: ''
INFLUX_BUCKET: ''
INFLUX_INTERVAL: 10
```

Given these settings, the whole system should start up without any more configuration required on your end. 
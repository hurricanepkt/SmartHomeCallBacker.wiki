# Simple HomeAssistant starting

### 1. Create an automation 
_you should use a better webhook_id than 'webhooktester'_

```yaml
alias: WebhookTester
description: ""
trigger:
  - platform: webhook
    webhook_id: webhooktester
condition: []
action:
  - service: "{{ trigger.json.service }}"
    data: {}
    target:
      entity_id: "{{ trigger.json.entity_id }}"
mode: single
```

### 2. Make sure it works with curl
_replace 'homeassistant_url' and 'entity_id_of_a_light' with correct values from your setup_
```bash
curl -X POST http://<<homeassistant_url>>:8123/api/webhook/webhooktester  -H 'Content-Type: application/json'  -d '{"service":"light.toggle","entity_id":"<<entity_id_of_a_light>>"}'
```

### 3. Get SmartHomeCallBacker working on docker

```yaml
version: '3.4'
services:
    SmartHomeCallBacker:
        container_name: SmartHomeCallBacker
        image: markgreenway/smarthomecallbacker:latest
        restart: always
        ports: 
            - 8083:80
        environment: 
            CustomString : "EnvironmentVariablesSetCorrectly"
            MaxFailures : 15,
            CleanupAggressiveness : "None"
            ServiceFrequency: 5
            DataBaseType:  FileSystem
        volumes:
            - /AppData/SmartHomeCallBacker:/Data
```

### 4.  Go to the swagger page and give it a try
_Using settings from above it is  http://<<docker_server_ip>>:8083/swagger/index.html_

Post to the callbacks url.

In order to pass form or Json Data you need need to base64 encode it You can use a tool such as [DevToys](https://devtoys.app/) if you dont have one. 
<img width="1124" alt="image" src="https://user-images.githubusercontent.com/161399/235313959-9b7886ac-128d-4323-a408-027aba7cd096.png">

### Optional: Make Rest Sensor for Callbacks

You can get more info : [https://www.home-assistant.io/integrations/sensor.rest/](https://www.home-assistant.io/integrations/sensor.rest/)

```yaml

- platform: rest
  resource: http://<<docker_server_ip>>:8083/callbacks/homeassistant
  name: Callbacks
  value_template: "{{ value_json.count }}"
  json_attributes:
    - incompleteCallbacks
```
<img width="699" alt="image" src="https://user-images.githubusercontent.com/161399/235315186-62eb7e1f-52fb-43ad-a81c-95127172beba.png">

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
            CleanupAggressiveness : "AllComplete"
            ServiceFrequency: 5
            DataBaseType:  FileSystem
        volumes:
            - /AppData/SmartHomeCallBacker:/Data
```

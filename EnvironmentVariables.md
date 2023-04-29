---
layout: page
title: "Environment Variables"
description: "What envrionment variables"
date: 2023-04-29 17:00
sidebar: true
comments: false
sharing: true
footer: true
---





Looking from the Getting Started Guide

```yaml
# Example docker-compose environment variables
environment: 
    CustomString : "EnvironmentVariablesSetCorrectly"
    MaxFailures : 15,
    CleanupAggressiveness : "None"
    ServiceFrequency: 5
    DataBaseType:  FileSystem
```


Configuration variables:

- **CustomString** (*Optional*): Used to verify the Environment Settings are correctly setup.  
- **MaxFailures** (*Optional*):  How many failed callbacks before it fails (**Default : 10**)
- **CleanupAggressiveness** (*Optional*): Which callbacks to delete .
    - AllComplete &rarr; completed and error callbacks - **Default**
    - SuccessOnly &rarr; successfully completed only
    - None &rarr; Leave everything 
- **ServiceFrequency** (*Optional*):  Seconds between checking for callbacks to call (**Default : 5**)
- **DataBaseType** (*Optional*): What database engine to use
    - FileSystem &rarr;  writes human readable Json to /Data/json
    - SqlLiteInMemory &rarr; uses an in memory SQL lite db (very transient, clears when re-launching)
    - SqlLite &rarr; writes to file system /Data/sqlite/callbacks.db - **Default**
<p class='note warning'>
More Configuration to follow
</p>
# Paths

```yaml
paths:
  /callbacks:
    get:
      tags:
        - CallbackHandlers
      summary: Dump the Database to Json
      description: For debugging purposes only
      requestBody:
        content: {}
      responses:
        200:
          description: OK
    post:
      tags:
        - CallbackHandlers
      summary: Create a Callback
      description: Post a CallbackCreate_Dto and the service will call it.
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CallbackCreate_Dto'
        required: true
      responses:
        200:
          description: OK
  /callbacks/homeassistant:
    get:
      tags:
        - CallbackHandlers
      summary: Home Assistant Friendly count and info on active callbacks
      description: Gives Count and then array of callbacks
      requestBody:
        content: {}
      responses:
        200:
          description: OK
  /callbacks/{id}:
    delete:
      tags:
        - CallbackHandlers
      summary: Delete a callback by id
      description: Primarily for preventing a callback from occurring.
      parameters:
        - name: id
          in: path
          required: true
          style: simple
          schema:
            type: string
      requestBody:
        content: {}
      responses:
        200:
          description: OK
```

# Schemas

## CallbackCreate_Dto

_Used at POST /callbacks_ 
```yaml
CallbackCreate_Dto:
    required:
    - url
    type: object
    properties:
    url:
        minLength: 1
        type: string
        description: The URL to call when time expires
        example: http://<<homeassistant_url>>:8123/api/webhook/webhooktester
    secondsFromNow:
        type: integer
        description: How many seconds into the future should the service call the URL
        format: int32
        nullable: true
        example: 55
    timeof:
        type: string
        description: When to call the URL.
        nullable: true
        example: 2023-05-2T17:14:05.0743026+00:00
        deprecated: true
    method:
        type: string
        description: Http Method to call the URL
        nullable: true
        example: POST
    json:
        type: string
        description: Json Data to post to URL (Base 64 Encoded)
        nullable: true
        example: eyJzZXJ2aWNlIjoibGlnaHQudG9nZ2xlIiwiZW50aXR5X2lkIjoibGlnaHQuZWRpc29uIn0=
    form:
        type: string
        description: Form Data to post to URL (Base 64 Encoded) overriden by json
        nullable: true
        example: ''
    additionalProperties: false
```



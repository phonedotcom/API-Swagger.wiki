## In Paths  

Added:  

<pre>
"/ping": {
  "get": {
    "tags": [
      "default"
    ],
    "summary": "The default API command",
    "description": "The default API command",
    "operationId": "ping",
    "consumes": [
      "application/json"
    ],
    "produces": [
      "application/json"
    ],
    "responses": {
      "200": {
        "description": "OK",
        "schema": {
          "$ref": "#/definitions/PingResponse"
        }
      },
      "404": {
        "$ref": "#/responses/response404"
      }
    },
    "security": [
      {
        "apiKey": []
      }
    ]
  }
}
</pre>

## In Definitions  

Added:  

<pre>
"PingResponse": {
  "description": "The ping response object.",
  "type": "object",
  "properties": {
    "datetime": {
      "type": "string"
    },
    "remote_ip": {
      "type": "string"
    },
    "timestamp": {
      "type": "integer"
    },
    "user_agent": {
      "type": "string"
    }
  }
}
</pre>

<hr>

In "FilterListAvailableNumbers":  
Changed `npa` type from `integer` to `string`  

In "FilterListPhoneNumbersRegions":  
Changed `npa` type from `integer` to `string`  
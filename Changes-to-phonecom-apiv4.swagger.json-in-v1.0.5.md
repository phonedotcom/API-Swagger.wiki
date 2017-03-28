Changes

## In paths

Added  
<pre>
"/accounts/{account_id}/media/files": {
  "post": {
    "security": [
      {
        "apiKey": []
      }
    ],
    "tags": [
      "media"
    ],
    "summary": "Add a media object to your account that can be used as a greeting or hold music. Users may create a media by using the built-in Text-to-speech (TTS) facility or upload a file of their choice. (Note: The maximum size for media files or JSON objects included with a POST or PUT request is 10 MB)",
    "description": "See Account Media for more info on the properties.",
    "operationId": "create-account-media-files",
    "consumes": [
      "multipart/form-data"
    ],
    "produces": [
      "application/json"
    ],
    "parameters": [
      {
        "$ref": "#/parameters/accountIdParam"
      },
      {
        "name": "json",
        "in": "formData",
        "description": "Media extra parameters",
        "required": false,
        "type": "string"
      },
      {
        "name": "file",
        "in": "formData",
        "description": "Media file",
        "required": false,
        "type": "file"
      }
    ],
    "responses": {
      "201": {
        "description": "Created",
        "schema": {
          "$ref": "#/definitions/MediaFull"
        }
      },
      "401": {
        "$ref": "#/responses/response401"
      },
      "403": {
        "$ref": "#/responses/response403"
      },
      "422": {
        "$ref": "#/responses/response422"
      }
    }
  }
}
</pre>

<hr>

In `/accounts/{account_id}/media > post`  
Before `"operationId": "create-account-media"`  
After `"operationId": "create-account-media-tts"`  
And **moved** `post` in `/accounts/{account_id}/media/tts`

<hr>

Before `"/accounts/{account_id}/media/{recording_id}"`  
After `"/accounts/{account_id}/media/{media_id}"`

In `/accounts/{account_id}/media/{media_id} > get`  
Before  
<pre>
{
	"name": "recording_id",
	"in": "path",
	"description": "Recording ID",
	"required": true,
	"type": "integer"
}
</pre>
After  
<pre>
{
	"$ref": "#/parameters/mediaIdParam"
}
</pre>

<hr>

Added **Replace** and **Delete** Media  
<pre>
<b>"put"</b>: {
  "security": [
    {
      "apiKey": []
    }
  ],
  "tags": [
    "media"
  ],
  "summary": "Update a media object to your account. Note: The maximum size for media files or JSON objects included with a POST or PUT request is 10 MB.",
  "description": "See Account Media for more info on the properties.",
  "operationId": "replace-account-media-tts",
  "consumes": [
    "application/json"
  ],
  "produces": [
    "application/json"
  ],
  "parameters": [
    {
      "$ref": "#/parameters/accountIdParam"
    },
    {
      "$ref": "#/parameters/mediaIdParam"
    },
    {
      "name": "data",
      "in": "body",
      "description": "Media data",
      "required": false,
      "schema": {
        "$ref": "#/definitions/CreateMediaParams"
      }
    }
  ],
  "responses": {
    "201": {
      "description": "Replaced",
      "schema": {
        "$ref": "#/definitions/MediaFull"
      }
    },
    "401": {
      "$ref": "#/responses/response401"
    },
    "403": {
      "$ref": "#/responses/response403"
    },
    "404": {
      "$ref": "#/responses/response404"
    },
    "422": {
      "$ref": "#/responses/response422"
    }
  }
},
<b>"delete"</b>: {
  "security": [
    {
      "apiKey": []
    }
  ],
  "tags": [
    "media"
  ],
  "summary": "Delete an individual media record",
  "description": "See Account Media for more info on the properties.",
  "operationId": "delete-account-media",
  "consumes": [
    "application/json"
  ],
  "produces": [
    "application/json"
  ],
  "parameters": [
    {
      "$ref": "#/parameters/accountIdParam"
    },
    {
      "$ref": "#/parameters/mediaIdParam"
    }
  ],
  "responses": {
    "200": {
      "description": "OK",
      "schema": {
        "$ref": "#/definitions/DeleteMedia"
      }
    },
    "401": {
      "$ref": "#/responses/response401"
    },
    "403": {
      "$ref": "#/responses/response403"
    },
    "404": {
      "$ref": "#/responses/response404"
    },
    "409": {
      "$ref": "#/responses/response409"
    }
  }
}
</pre>

<hr>

In `/accounts/{account_id}/menus/{menu_id} > put`  
Before `"description": "This service replaces the details of an individual Menu."`  
After `"description": "See Account Menus for more info on the properties."`  

In `/accounts/{account_id}/menus/{menu_id} > delete`  
Before `"description": "This service shows the details of an individual menu."`  
After `"description": "See Account Menus for more info on the properties."`  

<hr>

## In parameters
Added `mediaIdParam"  
<pre>
"mediaIdParam": {
  "name": "media_id",
  "in": "path",
  "description": "Media ID",
  "required": true,
  "type": "integer"
}
</pre>

<hr>

## In definitions

In `ListPhoneNumbers`  

Before  
<pre>
"items": {
  "description": "Array of Contact Phone Number Objects. See below for details.",
  "type": "array",
  "items": {
    "$ref": "#/definitions/<b>PhoneNumberContact</b>"
  }
}
</pre>

After  
<pre>
"items": {
  "description": "Array of Contact Phone Number Objects. See below for details.",
  "type": "array",
  "items": {
    "$ref": "#/definitions/<b>PhoneNumberFull</b>"
  }
}
</pre>

<hr>

Added  
<pre>
"DeleteMedia": {
  "type": "object",
  "properties": {
    "success": {
      "type": "boolean"
    }
  }
}
</pre>
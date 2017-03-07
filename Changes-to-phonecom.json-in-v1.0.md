Changes:

# In Paths

## List Accounts

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListAccounts<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListAccounts"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  }
}
</pre>


## List Applications

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListApplications<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListApplications"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>


## Get call logs (List method)

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListCallLogs<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListCallLogs"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*Before* `"description": "Fetch a list of call logs associated with your account."`  
*After* `"description": "See Call Logs for more detail."`

## Get call log

*Before*  
Existed  
*After*  
Removed

## List Devices

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListDevices<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListDevices
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

## List Express Service Codes

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListExpressServiceCodes<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListExpressServiceCodes"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

## List Extensions

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListExtensions<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListExtensions"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

## List Caller Ids

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListCallerIds<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListCallerIds"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

## List Contacts

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListContacts<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListContacts"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

## Replace Contact

Replace Contact is placed under this path:  
`"/accounts/{account_id}/extensions/{extension_id}/contacts/{contact_id}"`  
Previously it was under this:  
`"/accounts/{account_id}/extensions/{extension_id}/contacts"`

This parameter is added:  
```
{
  "$ref": "#/parameters/contactIdParam"
}
```

## List Groups

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListGroups<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListGroups"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

## Replace Group

The create group params are added  
```
{
  "name": "data",
  "in": "body",
  "description": "Group name",
  "required": true,
  "schema": {
    "$ref": "#/definitions/CreateGroupParams"
  }
}
```

## List Media

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListMedia<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListMedia"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

## List Menus

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListMenus<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListMenus"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

## List Phone Numbers

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListPhoneNumbers<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListPhoneNumbers"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

`ListPhoneNumbersSummary` Removed  

## List Queues

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListQueues<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListQueues"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

## List Routes

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListRoutes<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListRoutes"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

## List Schedules

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListSchedules<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListSchedules"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

## List Sms

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListSms<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListSms"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

## Get Sms
Sms id type changed from `integer` to `string`

## List Subaccounts

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListAccounts<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListAccounts"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

## List Trunks

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListTrunks<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}

</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListTrunks"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

## List Available Phone Numbers

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListAvailableNumbers<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "429": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListAvailableNumbers"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "429": {
    "$ref": "#/responses/response403"
  }
}
</pre>

This parameter is removed:  
```
{
  "$ref": "#/parameters/filterIsTollFree"
}
```

## List Available Phone Number Regions

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListPhoneNumbersRegions<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "429": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListPhoneNumbersRegions"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "429": {
    "$ref": "#/responses/response403"
  }
}
</pre>

# In Parameters

Removed:  
```
"callLogIdParam": {
  "name": "callLog_id",
  "in": "path",
  "description": "Call Log ID",
  "required": true,
  "type": "integer"
}
```

# In Definitions

*Before*
<pre>
"CreateDeviceParams": {
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "description": "Device Name"
    },
    "lines": {
      "type": "array",
      "items": {
        <b>"$ref": "#/definitions/Line"</b>
      },
      "description": "List of line objects"
    }
  }
}
</pre>

*After*
<pre>
"CreateDeviceParams": {
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "description": "Device Name"
    },
    "lines": {
      "type": "array",
      "items": {
        <b>"type": "object"</b>
      }
      "description": "List of line objects"
    }
  }
}</pre>

<hr>

In "CreateSmsParams"  
Added:  
```
"extension_id": {
  "type": "integer",
  "description": "ID of Extension where the sms is saved"
}
```

<hr>

In "CreateSubaccountParams"  
Changed description of `username` property:  
*Before* `"description": "Sub account user name"`  
*After* `"description": "Sub account password"`  

<hr>

In "CreateTrunkParams"  
Removed:  
```
"required": [
  "name",
  "url"
]
```

Property `url` changed to `uri`

<hr>

Changed `ListAccountsFull` to `ListAccounts`  
`ListAccountsSummary` Removed  
Changed `ListApplicationsFull` to `ListApplications`  
`ListApplicationsSummary` Removed  
Changed `ListCallLogsFull` to `ListCallLogs`  
`ListCallLogsSummary` Removed  

<hr>

*Before*  

<pre>
<b>"ListDevicesFull"</b>: {
  "type": "object",
  "properties": {
    "filters": {
      "$ref": "#/definitions/FilterIdNameArray"
    },
    "sort": {
      "$ref": "#/definitions/SortIdName"
    },
    "total": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    },
    "limit": {
      "type": "integer"
    },
    <b>"items": {
      "$ref": "#/definitions/DevicesFull"
    }</b>
  }
}</pre>

*After*  

<pre>
<b>"ListDevices"</b>: {
  "type": "object",
  "properties": {
    "filters": {
      "$ref": "#/definitions/FilterIdNameArray"
    },
    "sort": {
      "$ref": "#/definitions/SortIdName"
    },
    "total": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    },
    "limit": {
      "type": "integer"
    },
    <b>"items": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/DeviceFull"
      }
    }</b>
  }
}</pre>

<hr>

`ListDevicesSummary` Removed  
`DevicesFull` Removed  
`DevicesSummary` Removed  

<hr>

*Before* 
  
<pre>
<b>"ListExpressServiceCodesFull"</b>: {
  "type": "object",
  "properties": {
    "filters": {
      "$ref": "#/definitions/FilterIdArray"
    },
    <b>"sort": {
      "$ref": "#/definitions/SortIdArray"
    }</b>,
    "total": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    },
    "limit": {
      "type": "integer"
    },
    <b>"items": {
      "$ref": "#/definitions/ExpressServiceCodesFull"
    }</b>
  }
}</pre>

*After*  

<pre>
<b>"ListExpressServiceCodes"</b>: {
  "type": "object",
  "properties": {
    "filters": {
      "$ref": "#/definitions/FilterIdArray"
    },
    <b>"sort": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/SortId"
      }
    }</b>,
    "total": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    },
    "limit": {
      "type": "integer"
    },
    <b>"items": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/ExpressServiceCodeFull"
      }
    }</b>
  }
}</pre>

<hr>

`ExpressServiceCodesFull` Removed  
`ListExpressServiceCodesSummary` Removed  
`ExpressServiceCodesSummary` Removed  
`ListExtensionsFull` to `ListExtensions`  
`ListExtensionsSummary` Removed  
`ListCallerIdsFull` to `ListCallerIds`  
`ListCallerIdsSummary` Removed  
`ListContactsFull` to `ListContacts`  
`ListContactsSummary` Removed  

<hr>

*Before*  
<pre>
<b>"ListGroupsFull"</b>: {
  "properties": {
    "filters": {
      "$ref": "#/definitions/FilterIdNameArray"
    },
    "sort": {
      "$ref": "#/definitions/SortIdName"
    },
    "total": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    },
    "limit": {
      "type": "integer"
    },
    <b>"items": {
      "$ref": "#/definitions/GroupsFull"
    }</b>
  }
}</pre>

*After*

<pre>
<b>"ListGroups"</b>: {
  "properties": {
    "filters": {
      "$ref": "#/definitions/FilterIdNameArray"
    },
    "sort": {
      "$ref": "#/definitions/SortIdName"
    },
    "total": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    },
    "limit": {
      "type": "integer"
    },
    <b>"items": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/GroupFull"
      }
    }</b>
  }
}</pre>

<hr>

`GroupsFull` Removed  
`ListGroupsSummary` Removed  
`GroupsSummary` Removed

</hr>

*Before*  
<pre>
<b>"ListMediaFull"</b>: {
  "type": "object",
  "properties": {
    "filters": {
      "$ref": "#/definitions/FilterIdNameArray"
    },
    "sort": {
      "$ref": "#/definitions/SortIdName"
    },
    "total": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    },
    "limit": {
      "type": "integer"
    },
    <b>"items": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/MediaFull"
      }
    }</b>
  }
}</pre>

*After*  

<pre>
<b>"ListMedia"</b>: {
  "type": "object",
  "properties": {
    "filters": {
      "$ref": "#/definitions/FilterIdNameArray"
    },
    "sort": {
      "$ref": "#/definitions/SortIdName"
    },
    "total": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    },
    "limit": {
      "type": "integer"
    },
    <b>"items": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/MediaSummary"
      }
    }</b>
  }
}</pre>

<hr>

`ListMediaSummary` Removed

<hr>

*Before*  
<pre>
<b>"ListMenusFull"</b>: {
  "type": "object",
  "properties": {
    "filters": {
      "$ref": "#/definitions/FilterIdNameArray"
    },
    "sort": {
      "$ref": "#/definitions/SortIdName"
    },
    "total": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    },
    "limit": {
      "type": "integer"
    },
    <b>"items": {
      "$ref": "#/definitions/MenusFull"
    }</b>
  }
}</pre>

*After*  

<pre>
<b>"ListMenus"</b>: {
  "type": "object",
  "properties": {
    "filters": {
      "$ref": "#/definitions/FilterIdNameArray"
    },
    "sort": {
      "$ref": "#/definitions/SortIdName"
    },
    "total": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    },
    "limit": {
      "type": "integer"
    },
    <b>"items": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/MenuFull"
      }
    }</b>
  }
}</pre>

<hr>

`ListMenusSummary` Removed  
`MenusFull` Removed  
`MenusSummary` Removed

<hr>

*Before*  
<pre>
<b>"ListPhoneNumbersFull"</b>: {
  "type": "object",
  "properties": {
    "filters": {
      "$ref": "#/definitions/FilterIdNamePhoneNumberArray"
    },
    "sort": {
      "$ref": "#/definitions/SortIdNamePhoneNumber"
    },
    "total": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    },
    "limit": {
      "type": "integer"
    },
    <b>"items": {
      "$ref": "#/definitions/PhoneNumbersFull"
    }</b>
  }
}</pre>

*After*  

<pre>
<b>"ListPhoneNumbers"</b>: {
  "type": "object",
  "properties": {
    "filters": {
      "$ref": "#/definitions/FilterIdNamePhoneNumberArray"
    },
    "sort": {
      "$ref": "#/definitions/SortIdNamePhoneNumber"
    },
    "total": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    },
    "limit": {
      "type": "integer"
    },
    <b>"items": {
      "description": "Array of Contact Phone Number Objects. See below for details.",
      "type": "array",
      "items": {
        "$ref": "#/definitions/PhoneNumberContact"
      }
    }</b>
  }
}</pre>

<hr>

`PhoneNumbersFull` Removed  
`PhoneNumbersSummary` Removed

<hr>

*Before*  
<pre>
<b>"ListQueuesFull"</b>: {
  "type": "object",
  "properties": {
    "filters": {
      "$ref": "#/definitions/FilterIdNameArray"
    },
    "sort": {
      "$ref": "#/definitions/SortIdName"
    },
    "total": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    },
    "limit": {
      "type": "integer"
    },
    <b>"items": {
      "$ref": "#/definitions/Queues"
    }</b>
  }
}</pre>

*After*  

<pre>
<b>"ListQueues"</b>: {
  "type": "object",
  "properties": {
    "filters": {
      "$ref": "#/definitions/FilterIdNameArray"
    },
    "sort": {
      "$ref": "#/definitions/SortIdName"
    },
    "total": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    },
    "limit": {
      "type": "integer"
    },
    <b>"items": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/QueueFull"
      }
    }</b>
  }
}</pre>

<hr>

`Queues` Removed  
`ListQueuesSummary` Removed  
`QueuesSummary` Removed

<hr>

*Before*  
<pre>
<b>"ListRoutesFull"</b>: {
  "type": "object",
  "properties": {
    "filters": {
      "$ref": "#/definitions/FilterIdNameArray"
    },
    "sort": {
      "$ref": "#/definitions/SortIdName"
    },
    "total": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    },
    "limit": {
      "type": "integer"
    },
    <b>"items": {
      "$ref": "#/definitions/RoutesFull"
    }</b>
  }
}</pre>

*After*  

<pre>
<b>"ListRoutes"</b>: {
  "type": "object",
  "properties": {
    "filters": {
      "$ref": "#/definitions/FilterIdNameArray"
    },
    "sort": {
      "$ref": "#/definitions/SortIdName"
    },
    "total": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    },
    "limit": {
      "type": "integer"
    },
    <b>"items": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/RouteFull"
      }
    }</b>
  }
}</pre>

<hr>

`RoutesFull` Removed  
`ListRoutesSummary` Removed  
`RoutesSummary` Removed  
`ListSchedulesFull` to `ListSchedules`  
`ListSchedulesSummary` Removed  
`ListSmsFull` to `ListSms`  
`ListSmsSummary` Removed  
`ListTrunksFull` to `ListTrunks`  
`ListTrunksSummary` Removed

<hr>

*Before*  
<pre>
<b>"ListAvailableNumbersFull"</b>: {
  "type": "object",
  "properties": {
    "filters": {
      "$ref": "#/definitions/FilterListAvailableNumbers"
    },
    "sort": {
      "$ref": "#/definitions/SortListAvailableNumbers"
    },
    "total": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    },
    "limit": {
      "type": "integer"
    },
    <b>"items": {
      "$ref": "#/definitions/AvailableNumbersFull"
    }</b>
  }
}</pre>

*After*  

<pre>
<b>"ListAvailableNumbers"</b>: {
  "type": "object",
  "properties": {
    "filters": {
      "$ref": "#/definitions/FilterListAvailableNumbers"
    },
    "sort": {
      "$ref": "#/definitions/SortListAvailableNumbers"
    },
    "total": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    },
    "limit": {
      "type": "integer"
    },
    <b>"items": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/AvailableNumbersFull"
      }
    }</b>
  }
}</pre>

<hr>

`ListAvailableNumbersSummary` Removed  
`AvailableNumbersSummary` Removed

<hr>

*Before*  
<pre>"AvailableNumbersFull": {
  "type": "array",
  "items": {
    "$ref": "#/definitions/AvailableNumberFull"
  }
}</pre>

*After*  

<pre>
"AvailableNumbersFull": {
  "description": "The Full Available Phone Number Object includes the properties in the Summary Object, along with the following:",
  "type": "object",
  "properties": {
    "phone_number": {
      "type": "string",
      "description": "Phone number, in E.164 format"
    },
    "formatted": {
      "type": "string",
      "description": "Human-readable formatted version of the phone number"
    },
    "price": {
      "type": "integer",
      "description": "The one-time initial price for this number, in USD. Some numbers show REQUEST_QUOTE here. Please contact our sales department if you are interested in these numbers."
    },
    "is_toll_free": {
      "type": "boolean",
      "description": "Whether the number is toll-free"
    },
    "country_code": {
      "type": "string",
      "description": "The international dialing prefix for this number. For US and Canadian numbers, for example, this will be \"1\"."
    },
    "npa": {
      "type": "string",
      "description": "Area code (a.k.a. NPA). Included for North American numbers only."
    },
    "nxx": {
      "type": "string",
      "description": "Second 3 digits (a.k.a. NXX). Included for North American numbers only."
    },
    "xxxx": {
      "type": "string",
      "description": "Last 4 digits (a.k.a. XXXX). Included for North American numbers only."
    },
    "city": {
      "type": "string",
      "description": "City with which this number is associated, if known. Otherwise NULL."
    },
    "province": {
      "type": "string",
      "description": "State or Province with which this number is associated, if known. Postal Code. Otherwise NULL."
    },
    "country": {
      "type": "string",
      "description": "Country with which this number is associated, if known. Otherwise NULL."
    }
  }
}</pre>

<hr>

*Before*  
<pre>
<b>"ListPhoneNumbersRegionsFull"</b>: {
  "type": "object",
  "properties": {
    "group_by": {
      "$ref": "#/definitions/GroupByListPhoneNumbersRegions"
    },
    "filters": {
      "$ref": "#/definitions/FilterListPhoneNumbersRegions"
    },
    "sort": {
      "$ref": "#/definitions/SortListPhoneNumbersRegions"
    },
    "total": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    },
    "limit": {
      "type": "integer"
    },
    <b>"items": {
      "$ref": "#/definitions/PhoneNumbersRegionsFull"
    }</b>
  }
}</pre>

*After*  

<pre>
<b>"ListPhoneNumbersRegions"</b>: {
  "type": "object",
  "properties": {
    "group_by": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "filters": {
      "$ref": "#/definitions/FilterListPhoneNumbersRegions"
    },
    "sort": {
      "$ref": "#/definitions/SortListPhoneNumbersRegions"
    },
    "total": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    },
    "limit": {
      "type": "integer"
    },
    <b>"items": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/PhoneNumbersRegionFull"
      }
    }</b>
  }
}</pre>

<hr>

`CallLogSummary` Removed  
`PhoneNumbersRegionsFull` Removed  
`ExpressServiceCodeSummary` Removed

<hr>

In "ExtensionSummary"  
*Before* `"description": "The Full Extension Object has the same properties as the Extension Summary Object, along with the following:"`  
*After* `"description": "The Extension Summary Object is used to briefly represent an extension. It can be seen in several places throughout this API. Here are the properties:"`  

Removed:  
```
"required": [
  "id",
  "name",
  "extension"
],
```

<hr>

*Before*  
In "ContactFull":  

```
"emails": {
  "$ref": "#/definitions/Emails"
}
```

*After*  

```
"emails": {
  "description": "Array of Contact Email Objects. See below for details.",
  "type": "array",
  "items": {
    "$ref": "#/definitions/Email"
  }
}
```

*Before*  

```
"phone_numbers": {
  "type": "array",
  "items": {
    "$ref": "#/definitions/PhoneNumberContact"
  }
}
```

*After*  

```
"phone_numbers": {
  "description": "Array of Contact Phone Number Objects. See below for details.",
  "type": "array",
  "items": {
    "$ref": "#/definitions/PhoneNumberContact"
  }
}
```

*Before*  

```
"addresses": {
  "$ref": "#/definitions/Addresses"
}
```

*After*  

```
"addresses": {
  "description": "Array of Contact Address Objects. See below for details.",
  "type": "array",
  "items": {
    "$ref": "#/definitions/AddressListContacts"
  }
}
```

<hr>

`Emails` Removed

<hr>

In "MenuFull":

*Before*  
```
"options": {
  "$ref": "#/definitions/OptionsListMenus"
}
```

*After*  

```
"options": {
  "description": "Array of menu option objects. See below for details.",
  "type": "array",
  "items": {
    "$ref": "#/definitions/Option"
  }
}
```

<hr>

`OptionsListMenus` Removed  
`PhoneNumberSummary` Removed

<hr>

In "QueueFull":  

*Before*  
```
"members": {
  "$ref": "#/definitions/Members"
}
```

*After*  

```
"members": {
  "description": "Array of Member Objects. Non-virtual account extensions or phone numbers. See below for details.",
  "type": "array",
  "items": {
    "$ref": "#/definitions/Member"
  }
}
```

<hr>

`Members` Removed

<hr>

In "SmsFull":

*Before* `"description": "The Full SMS Object includes all of the properties in the SMS Summary Object, along with several more."`  
*After* `"description": "The Full SMS Object is identical to the SMS Summary Object. See above for details."`

<hr>

`SmsSummary` Removed

<hr>

Removed:  
```
"AvailableNumbersFull": {
  "type": "array",
  "items": {
    "$ref": "#/definitions/AvailableNumberFull"
  }
}
```  
Changed `AvailableNumberFull` to `AvailableNumbersFull`

<hr>

`AvailableNumberSummary` Removed

<hr>

In "PhoneNumbersRegionFull":  
`npa` changed type from `string` to `integer`  
`nxx` changed type from `string` to `integer`

<hr>

`GroupByListPhoneNumbersRegions` Removed  
`SortIdArray` Removed

<hr>

In "FilterListAvailableNumbers":  

*Before*  
```
"npa": {
  "type": "array",
  "items": {
    "type": "integer"
  }
}
```

*After*  

```
"npa": {
  "type": "integer"
}
```

<hr>

In "FilterListPhoneNumbersRegions":  

*Before*  
```
"npa": {
  "type": "array",
  "items": {
    "type": "integer"
  }
}
```

*After*  

```
"npa": {
  "type": "integer"
}
```
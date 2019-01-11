## Language and time encoding  

When using special characters or spaces in URLs, they must be url encoded. The default encoding is UTF-8. Date and time formats are defined by ISO8601. The only exception is that JWT time formats are in NumericDate as defined in the JWT standard.  

## Request format  

The request format and parameters are specified for each API, and conform to the HTTP and REST standards. The parameter order in the request is not significant. The Authorization field in the HTTP header should contain the OAuth2 token. The OAuth2 token is expected to follow the JWT standard.  

## Response format  

JSON (application/json)  

## Error handling  

The API system uses standard HTTP error codes for reporting errors that occurred while calling the API.  

| Status  |No   |Message   |
|---|---|---|
|200   |OK   |GET or POST successful   |
|400   |BAD REQUEST   |Format is not valid   |
|401   |UNAUTHORIZED   |You do not have access to this information   |
|403   |FORBIDDEN   |Some or all of the data you requested is unavailable   |

## Usage limitations

Energy performance data can be massive in storage size. This documentation aims to account for the speed of the system as a whole by limiting the resource response of a data requests to about 8 kB. For more information see specific API calls.  
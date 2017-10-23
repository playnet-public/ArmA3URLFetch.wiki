With the new version 0.8 there is a completely new system. Now ArmA3URLFetch uses parameters of the [`callExtension`](https://community.bistudio.com/wiki/callExtension#Alternative_Syntax) command.
At version 0.8 there exists 3 parameters:
* `#url` which is the url of the request
* `#method` which is the request method (like GET, POST, e.g.) and
* `#jsonToArray` which is converts an JSON result (of for example from an API) to an ArmA 3 array. This array can be parsed by `parseSimpleArray` and can further be selected by the function `a3uf_json_fnc_get` (more in the wiki).<br>
For more information visit [Parameters](https://github.com/TheMysteriousVincent/ArmA3URLFetch/wiki/Parameters)

## Requests in general
There are two types of requests in ArmA3URLFetch available.<br>
First of all there is the normal request, which is basically just a simple url request.<br>

And there is the client request, which is an extended version of the normal request. With the client request it is possible to set HTTP headers and default client settings.

You can realize this two request types within two ways, either by manually writing a script or by using our predefined SQF functions.

In the following examples, we list examples of both ways.

## Normal request
### For easy use
A simple request can be accomplished by calling our simple request function `a3uf_common_fnc_request`.
```sqf
private _response = [
    <string/url>, //the url of an request
    <string/method>, //the HTTP method; most of the time it is "GET"
    <array/params>, //(optional) parameters of the url request
    <bool/decodeJson> //(optional) should a json response converted?
] call a3uf_common_fnc_request;
```

### Manual use
But you can also do a manual request. But before creating a manual request, please read the following [page](https://github.com/TheMysteriousVincent/ArmA3URLFetch/wiki/Commands).
```sqf
private _res = "arma3urlfetch" callExtension [
    "SENDRQ",
    [
        "#url=<string/url>",
        "#method=<string/method>"
    ]
];
//_res = [<string/requestid>, <int/statusCode>, <int/errorCode>];

_res = "arma3urlfetch" callExtension [
    "GETRQ",
    [
        "<int/requestid>"
    ]
];
//_res = [<string/urlResponse>, <int/statusCode>, <int/errorCode>];

waitUntil
{
    uiSleep 0.1;
    _res = "arma3urlfetch" callExtension [
        "GETRQ",
        [
            "<int/requestid>"
        ]
    ];

    ((_res select 1) != 602);
};

_res;
//_res = [<string/urlResponse>, <int/statusCode>, <int/errorCode>];
```
This might be a way of using this extension for a simple request.

## Client Request
### For easy use
Simply call the following command to add a user:
```sqf
private _cliendid = [
    <string/url>,
    <string/method>,
    <array/parameters>,
    <bool/decodeJson>
] call a3uf_common_fnc_addClient;
```
You now should have a clientid.<br>
You can optionally set the parameters again or the headers:

#### Parameters
```sqf
[
    <int/clientid>,
    <array/parameters>
] call a3uf_common_fnc_setClientParameters;
```
#### Headers
```sqf
[
    <int/clientid>,
    <array/headers>
] call a3uf_common_fnc_setClientHeaders;
```

After you've done this, you can continue using a simple client request:
```sqf
private _response = [
    <int/clientid>
] call a3uf_common_fnc_clientRequest;
```
Done!

### Manual use

The first step you have to do is to create a new client (please read [this page](https://github.com/TheMysteriousVincent/ArmA3URLFetch/wiki/Commands)) first, to know which parameters you can use.
```sqf
private _res = "arma3urlfetch" callExtension [
    "ADDCLI",
    [
        "#url=<string/url>",
        "#method=<string/method>"
    ]
];
//_res = [<string/clientid>, <int/statusCode>, <int/errorCode>];
```

Once you got the clientid of the newly created client, you can optionally set the parameters again or set the headers for a request.
#### Parameters
```sqf
private _res = "arma3urlfetch" callExtension [
    "SETCLIP",
    [
        "#clientid=<int/clientid>",
        <string/params_n>,
        ...
    ]
];
//_res = [<string/clientid>, <int/statusCode>, <int/errorCode>];
```

#### Headers
```sqf
private _res = "arma3urlfetch" callExtension [
    "SETCLIH",
    [
        "#clientid=<int/clientid>",
        <string/headers_n>,
        ...
    ]
];
//_res = [<string/clientid>, <int/statusCode>, <int/errorCode>];
```

After you've done this, you can simply call a request with pre-set parameters.<br>
You also can call it multiple time.

```sqf
private _response = [
    <int/clientid>
] call a3uf_common_fnc_clientRequest;
```
Thats it.

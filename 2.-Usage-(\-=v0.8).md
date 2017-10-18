## How to use in 0.8 and above
With the new version 0.8 there is a completely new system. Now ArmA3URLFetch uses parameters of the `"" callExtension ["", []];` command ([see this](https://community.bistudio.com/wiki/callExtension#Alternative_Syntax)).
At version 0.7.5 there exists 3 parameters:
* `#url` which is the url of the request
* `#method` which is the request method (like GET, POST, e.g.) and
* `#jsonToArray` which is converts an JSON result (of for example from an API) to an ArmA 3 array. This array can be parsed by `parseSimpleArray` and can further be selected by the function `a3uf_json_fnc_get` (more in the wiki).

### General request
So a general request can be done in two ways:
The first way is to use our inbuild request function:
```sqf
[<url/string>, <method/string>, <params/array of strings>, <jsonToArray/bool>] call a3uf_common_fnc_request;
```
or you can use the extension on your own:
```sqf
//insert an request
_res = "arma3urlfetch" callExtension ["RQST", ["#url=<url>", "#method=<method>", "#jsonToArray=<bool>", "otherParam1=22", "otherParam2=test"]];
//_res = ["<id/int>", <resultCode>, <errorCode>];

//check the status until it is 1, 2 or 3
//status 2 and 3 are errors
waitUntil
{
    _stat = "arma3urlfetch" callExtension ["STAT", ["<id>"]];
    //_stat = ["<status/int>", <resultCode>, <errorCode>];
    ((_stat select 0) != "0");
};

//request the result
_res = "arma3urlfetch" callExtension ["RECV", ["<id>"]];
//_res = ["<result/string(max 10240 chars)", <resultCode>, <errorCode>];
```

## How to use until version 0.7 (current date: 11.09.2017)
If you are ingame (ArmA 3 both server and client) you have to call
### GET-Request
```sqf
private _key = ("arma3urlfetch" callExtension "<TYPE>|<HEADER>|<URL>|<GETITEM-1>|...|<GETITEM-n>");

waitUntil
{
    uiSleep 0.1;
    ((parseNumber ("arma3urlfetch" callExtension format["<TYPE(STAT)>|%1", _key])) == 1);
};

private _result = ("arma3urlfetch" callExtension format["<TYPE(RECV)>|%1", _key]); //returns <URL> content
```
or you call the following SQF-function:
```sqf
private _result = (["<URL>", "<HEADER>", "<GETITEM-n>", "<...>", "<GETITEM-n>"] call a3uf_common_fnc_getRequest);
```

### POST-Request
```sqf
private _key = ("arma3urlfetch" callExtension "<TYPE>|<HEADER>|<URL>|<POSTITEM-1>|...|<POSTITEM-n>");

waitUntil
{
    uiSleep 0.1;
    ((parseNumber ("arma3urlfetch" callExtension format["<TYPE(STAT)>|%1", _key])) == 1);
};

private _result = ("arma3urlfetch" callExtension format["<TYPE(RECV)>|%1", _key]); //returns <URL> content
```
or you call the following SQF-function:
```sqf
private _result = (["<URL>", "<HEADER>", "<POSTITEM-n>", "<...>", "<POSTITEM-n>"] call a3uf_common_fnc_postRequest);
```
<br>**Note (1):** These calls and functions listed above have to be called in an ArmA 3 scheduled environment to work properly.<br>
**Note (2):** Every new parameter is seperated by a `|`.<br>

## How to use in Pre-Release (v0.1 - 0.1.2)
If you are ingame (ArmA 3 both server and client) you just have to call
```sqf
"arma3urlfetch" callExtensions "<URL>"; //returns content of specified "<URL> result"
```

### Explanation
#### `<URL>`
> The given HTTP-URL. Currently there is no support for TLS/SSL request.

#### `<TYPE>`
> #### GET
> A simple http GET request. Format is: `GET|<HEADER>|<URL>`<br>
> Where `<GETITEM-n>` is in the following format: `valueName=value`<br>
> Every `<GETITEM-n>` gets automatically encoded after the first `=`<br>
> *Returns the applicated `key` (int) for the request as string*

> #### POST
> A simple http POST request. Format is: `POST|<HEADER>|<URL>|<POSTITEM-n>`
> Where `<POSTITEM-n>` is in the following format: `valueName=value`<br>
> Every `<POSTITEM-n>` gets automatically encoded after the first `=`<br>
> *Returns the applicated `key` (int) for the request as string*

> #### STAT
> Checks for the status of a request. Format is: `STAT|<key>`<br>
> *Returns either 0 (=not finished) or 1 (=finished) as string*

> #### RECV
> Takes the result from the *background* process from a given key. Format is: `RECV|<key>`<br>
> *Returns the webpage content of a specific resulted `<key>`*<br>
> *Please note that once the request was finished and type `RECV` was called once the resulted values can vary.*

#### `<HEADER>`
> This header is used by [curl](https://github.com/curl/curl) for evaluating the wanted webpage content.
> For example you only receive JSON as a result: with `<HEADER>`=`application/json`

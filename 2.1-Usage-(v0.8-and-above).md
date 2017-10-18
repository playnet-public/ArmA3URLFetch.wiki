With the new version 0.8 there is a completely new system. Now ArmA3URLFetch uses parameters of the `"" callExtension ["", []];` command ([see this](https://community.bistudio.com/wiki/callExtension#Alternative_Syntax)).
At version 0.8 there exists 3 parameters:
* `#url` which is the url of the request
* `#method` which is the request method (like GET, POST, e.g.) and
* `#jsonToArray` which is converts an JSON result (of for example from an API) to an ArmA 3 array. This array can be parsed by `parseSimpleArray` and can further be selected by the function `a3uf_json_fnc_get` (more in the wiki).<br>
For more information visit [3. Parameters](https://github.com/TheMysteriousVincent/ArmA3URLFetch/wiki/3.-Parameters)

## General request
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

## How to use in Pre-Release (v0.1 - 0.1.2)
If you are ingame (ArmA 3 both server and client) you just have to call
```sqf
"arma3urlfetch" callExtensions "<URL>"; //returns content of specified "<URL> result"
```

## How to use in future versions (current date: 11.09.2017)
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

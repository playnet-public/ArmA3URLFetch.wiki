# Parameters
In ArmA3URLFetch there are two kinds parameters: *custom-* and *predefined* parameters.<br>
A parameter is made of two variables: A predefined `<id>` and a `<value>`.<br>

## Parameter format:
`<id>=<value>` this is the default format for your parameter(s).<br>
*Every custom value* is transmitted as a HTTP form.

#### Predefined parameters:
According to interact with the extension, there a some predefined parameters/id's.<br>
`#url` is one of the id's.<br>
Predefined parameters always start with a '#'. Of course you can use this char in your custom id's.

#### Custom parameters:
Custom parameters are your own parameters send by the extension to the receiving HTTP host.<br>
A custom parameter can be literally anything except predefined parameters.<br>
`myCoolID=myTestString` is a valid parameter whilst<br>
`#url=AnotherCoolString` is not!

In the end your custom parameters will automatically added by the extension to the `#url` like this:<br>
`https://httpbin.org/get?myCoolID=myTestString&<id>=<value>&...`

## Predefined parameters list
ID | Description | Value
--- | --- | ---
`#url` | This is the URL of your wanted request. You simply insert your URL as `<value>`. You may have to check if your URL is correct specified. | `<string>`
`#method` | This is the method of the request. It can be `POST`, `GET`, `PUT`, `DELETE`, `PATCH` and `TRACE`. More about HTTP methods [here](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods). | `<string>`
`#jsonToArray` | If you await a result in JSON format (like from a RESTAPI), you can decode that object with this command to an ArmA 3 friendly array.<br>As `callExtension` only returns strings, you have to use `parseSimpleArray` on the result to get an ArmA 3 readable array.<br>This command is only active if you enter `true` as `<value>` | `<bool>`

That's it for now.
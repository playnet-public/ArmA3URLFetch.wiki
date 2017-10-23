# Commands
With the new version 0.9 there are new features (commands) available. <br>
Here you can find all commands:

Command |
--- |
[`ADDCLI`](https://github.com/TheMysteriousVincent/ArmA3URLFetch/wiki/Commands#ADDCLI) |
[`REMCLI`](https://github.com/TheMysteriousVincent/ArmA3URLFetch/wiki/Commands#REMCLI) |
[`SETCLIP`](https://github.com/TheMysteriousVincent/ArmA3URLFetch/wiki/Commands#SETCLIP) |
[`SETCLIH`](https://github.com/TheMysteriousVincent/ArmA3URLFetch/wiki/Commands#SETCLIH) |
[`SENDRQ`](https://github.com/TheMysteriousVincent/ArmA3URLFetch/wiki/Commands#SENDRQ) |
[`GETRQ`](https://github.com/TheMysteriousVincent/ArmA3URLFetch/wiki/Commands#GETRQ) |


<table>
    <thead>
        <tr><th colspan="2"><a name="user-content-ADDCLI">ADDCLI</a></th></tr>
    </thead>
    <tbody>
        <tr>
            <td colspan=2>
                <b>Description:</b><br>
                Adds a new client session.
            </td>
        </tr>
        <tr>
            <td valign="top">
                <b>Paramter(s):</b><br>
                <ul>
                    <li><code>#url=&#60;string&#62;</code></li>
                    <li><code>#method=&#60;string&#62;</code></li>
                    <li>(optional) <code>#jsonToArray=&#60;bool&#62;</code></li>
                    <li>(optional) <code>&#60;key&#62;=&#60;value&#62;</code></li>
                </ul>
            </td>
            <td valign="top">
                <b>Result(s):</b><br>
                <ol start="0">
                    <li><code>&#60;string/clientid&#62;</code></li>
                    <li><code>&#60;int/statusCode&#62;</code></li>
                    <li><code>&#60;int/errorCode&#62;</code></li>
                </ol>
            </td>
        </tr>
        <tr>
            <td colspan=2>
                <b>Status Codes:</b><br>
                <ul>
                    <li><code>100</code> success</li>
                    <li><code>101</code> failed</li>
                </ul>
            </td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr><th colspan="2"><a name="user-content-REMCLI">REMCLI</a></th></tr>
    </thead>
    <tbody>
        <tr>
            <td colspan=2>
                <b>Description:</b><br>
                Removes an added client session.
            </td>
        </tr>
        <tr>
            <td valign="top">
                <b>Paramter(s):</b><br>
                <ol start="0">
                    <li><code>&#60int/clientid&#62;</code></li>
                </ol>
            </td>
            <td valign="top">
                <b>Result(s):</b><br>
                <ol start="0">
                    <li><code>&#60;string/clientid&#62;</code></li>
                    <li><code>&#60;int/statusCode&#62;</code></li>
                    <li><code>&#60;int/errorCode&#62;</code></li>
                </ol>
            </td>
        </tr>
        <tr>
            <td colspan=2>
                <b>Status Codes:</b><br>
                <ul>
                    <li><code>200</code> success</li>
                    <li><code>201</code> failed</li>
                </ul>
            </td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr><th colspan="2"><a name="user-content-SETCLIP">SETCLIP</a></th></tr>
    </thead>
    <tbody>
        <tr>
            <td colspan=2>
                <b>Description:</b><br>
                Sets parameters of an client sessionif client session exists.
            </td>
        </tr>
        <tr>
            <td valign="top">
                <b>Paramter(s):</b><br>
                <ul>
                    <li><code>#clientid=&#60;int&#62;</code></li>
                    <li>(optional) <code>#url=&#60;string&#62;</code></li>
                    <li>(optional) <code>#method=&#60;string&#62;</code></li>
                    <li>(optional) <code>#jsonToArray=&#60;bool&#62;</code></li>
                    <li>(optional) <code>&#60;key&#62;=&#60;value&#62;</code></li>
                </ul>
            </td>
            <td valign="top">
                <b>Result(s):</b><br>
                <ol start="0">
                    <li><code>&#60;string/clientid&#62;</code></li>
                    <li><code>&#60;int/statusCode&#62;</code></li>
                    <li><code>&#60;int/errorCode&#62;</code></li>
                </ol>
            </td>
        </tr>
        <tr>
            <td colspan=2>
                <b>Status Codes:</b><br>
                <ul>
                    <li><code>300</code> success</li>
                    <li><code>301</code> failed</li>
                </ul>
            </td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr><th colspan="2"><a name="user-content-SETCLIH">SETCLIH</a></th></tr>
    </thead>
    <tbody>
        <tr>
            <td colspan=2>
                <b>Description:</b><br>
                Sets headers of an client session if exists.
            </td>
        </tr>
        <tr>
            <td valign="top">
                <b>Paramter(s):</b><br>
                <ul>
                    <li><code>#clientid=&#60;int&#62;</code></li>
                    <li><code>&#60;headerDefinition&#62;</code></li>
                </ul>
            </td>
            <td valign="top">
                <b>Result(s):</b><br>
                <ol start="0">
                    <li><code>&#60;string/clientid&#62;</code></li>
                    <li><code>&#60;int/statusCode&#62;</code></li>
                    <li><code>&#60;int/errorCode&#62;</code></li>
                </ol>
            </td>
        </tr>
        <tr>
            <td colspan=2>
                <b>Status Codes:</b><br>
                <ul>
                    <li><code>400</code> success</li>
                    <li><code>401</code> failed</li>
                </ul>
            </td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr><th colspan="2"><a name="user-content-SENDRQ">SENDRQ</a></th></tr>
    </thead>
    <tbody>
        <tr>
            <td colspan=2>
                <b>Description:</b><br>
                Sends a request depending on its input.
            </td>
        </tr>
        <tr>
            <td valign="top">
                <b>Paramter(s):</b><br>
                Normal-Request:
                <ul>
                    <li><code>#url=&#60;string&#62;</code></li>
                    <li><code>#method=&#60;string&#62;</code></li>
                    <li>(optional) <code>#jsonToArray=&#60;bool&#62;</code></li>
                    <li>(optional) <code>&#60;key&#62;=&#60;value&#62;</code></li>
                </ul>
                Client-Request:
                <ul>
                    <li><code>#clientid=&#60;int&#62;</code></li>
                    <li>(optional) <code>#url=&#60;string&#62;</code></li>
                    <li>(optional) <code>#method=&#60;string&#62;</code></li>
                    <li>(optional) <code>#jsonToArray=&#60;bool&#62;</code></li>
                    <li>(optional) <code>&#60;key&#62;=&#60;value&#62;</code></li>
                </ul>
            </td>
            <td valign="top">
                <b>Result(s):</b><br>
                <ol start="0">
                    <li><code>&#60;string/requestid&#62;</code></li>
                    <li><code>&#60;int/statusCode&#62;</code></li>
                    <li><code>&#60;int/errorCode&#62;</code></li>
                </ol>
            </td>
        </tr>
        <tr>
            <td colspan=2>
                <b>Status Codes:</b><br>
                <ul>
                    <li><code>500</code> success</li>
                    <li><code>501</code> failed</li>
                </ul>
            </td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr><th colspan="2"><a name="user-content-GETRQ">GETRQ</a></th></tr>
    </thead>
    <tbody>
        <tr>
            <td colspan=2>
                <b>Description:</b><br>
                Gathers the result and removes the given request.
            </td>
        </tr>
        <tr>
            <td valign="top">
                <b>Paramter(s):</b><br>
                <ol start="0">
                    <li><code>&#60int/requestid&#62;</code></li>
                </ol>
            </td>
            <td valign="top">
                <b>Result(s):</b><br>
                <ol start="0">
                    <li><code>&#60;string/requestid&#62;</code></li>
                    <li><code>&#60;int/statusCode&#62;</code></li>
                    <li><code>&#60;int/errorCode&#62;</code></li>
                </ol>
            </td>
        </tr>
        <tr>
            <td colspan=2>
                <b>Status Codes:</b><br>
                <ul>
                    <li><code>600</code> success</li>
                    <li><code>601</code> failed</li>
                    <li><code>602</code> pending</li>
                </ul>
            </td>
        </tr>
    </tbody>
</table>

## Glossary

> **clientid**<br>
> is the unique id of each created client. It refers to the given parameters and (optionally) set headers.

> **statusCode**<br>
> is the returned status of the executed task. The status result depends on which command was executed.
>
> Although, there is one error of the main application. This will be `2`.

> **errorCode**<br>
> is the returned ArmA 3 error code. [More information](https://community.bistudio.com/wiki/callExtension)

> **key=value**<br>
> is a given HTTP parameter pair.<br>
> For example: http://httpbin.org/get?**test=2**

> **headerDefinition**<br>
> is the input for a custom or specific HTTP header.<br>
> For example: `Authority: myVerySecretAuthKey`<br>
> [More information about HTTP Headers](https://developer.mozilla.org/de/docs/Web/HTTP/Headers)

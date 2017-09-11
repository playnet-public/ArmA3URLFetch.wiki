## Usage of curl
Either on linux or windows platform `libcurl` is used in this ArmA 3 extension.
In this modification I used the static variant of `libcurl` because we do not want external dependencies 👍 .
I know curl is able to use TLS/SSL including `OpenSSL` and others but I didn't get there yet to compile a static `OpenSSL` and `zLib` library.
Although it is pretty hard to do it on both platforms.

## "Concept of proof"
In future I will implement the following system because a simple `call URL->return result` is freezing ArmA 3 for a few milliseconds. This happens because ArmA 3 will wait until the shared or dynamic library has completed its job.

Simple structure of the concept:<br>
As for example [extDB3](https://bitbucket.org/torndeco/extdb3/wiki/Home) is using threads/processes/forks for its work, I will try this also.<br>
So in general we've got the following types which the extension can receive: `request`, `status` and `result`. Which are three steps:
1. Every `request` returns a `key` (ASAP for nearly no decreasing performance).<br>
2. As we've got a `key`, we can ask the process if its finished - thats the `status` named before.
   `status` returns either `0` or `1`.<br>
   `0` = not finished<br>
   `1` = finished<br>
   If the result is `1`, then the next step can follow.<br>
3. For this step we already sent the wanted request and know that the `status` returned `1`. So we can receive our wanted `result` with our `key`.
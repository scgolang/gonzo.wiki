The gonzo API is implemented as OSC over UDP.
See [this](http://opensoundcontrol.org/spec-1_0) for more info about OSC.
For a high level overview of what gonzo is and what it does, please see [Overview](https://github.com/scgolang/gonzo/wiki/Overview).

## How to use these docs

Every OSC command has an address and a list of arguments.
Each argument has a type.
The commands supported in this API are documented with a style similar to the docs for the [NSM Protocol](http://non.tuxfamily.org/nsm/API.html)

```
ADDRESS [... TYPE:ARG]
```

So, for example, a command that uses the address `/ping` and takes an integer and a string argument would look like:

```
/ping i:arg1 s:arg2
```

The types of arguments supported by gonzo are exactly what is supported in OSC 1.0:

* `i`: 32-bit integer
* `f`: 32-bit float
* `s`: string
* `b`: blob

## Add a client

```
/nsm/server/add s:name s:executable
```
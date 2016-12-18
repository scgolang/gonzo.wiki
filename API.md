# Contents

* [Introduction](#introduction)
* [Add Client](#add-client)
* [List Clients](#list-clients)

# Introduction

The gonzo API is implemented as OSC over UDP.
See [this](http://opensoundcontrol.org/spec-1_0) for more info about OSC.
For a high level overview of what gonzo is and what it does, please see [Overview](https://github.com/scgolang/gonzo/wiki/Overview).

## How to use these docs

### OSC Message Format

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

### Replies

The reply messages from gonzo are exactly what [nsmd](http://non.tuxfamily.org/nsm/API.html#n:1.2.7.) uses.
A reply from gonzo to a client will be of two forms:

#### Success

```
/reply s:address s:message
```

#### Error

```
/error s:address i:code s:message
```

##### Notes

* See the [nsmd documentation](http://non.tuxfamily.org/nsm/API.html#n:1.2.5.) for the list of error codes.

[top](#contents)

# Add Client

## Request

```
/nsm/server/add s:name s:executable
```

[top](#contents)

# List Clients

## Request

```
/nsm/server/clients
```

### Notes

* _This method is not part of the nsmd API_

[top](#contents)

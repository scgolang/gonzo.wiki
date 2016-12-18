# Contents

* [Introduction](#introduction)
* [Add Client](#add-client)
* [List Clients](#list-clients)
* [List Sessions](#list-sessions)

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

The reply messages from gonzo are (mostly) exactly what [nsmd](http://non.tuxfamily.org/nsm/API.html#n:1.2.7.) uses.
A reply from gonzo to a client will (usually) be of two forms:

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

List clients that are part of the current session.

## Notes

* _This method is not part of the nsmd API_.

## Request

```
/nsm/server/clients
```

## Reply

The reply for this endpoint contains the address `/nsm/server/clients` followed by
an integer `num_clients` that indicates how many clients are part of the current session.
The arguments that follow are in groups of 6, and are described under [Client Arguments](#client-arguments).

```
/reply "/nsm/server/clients" i:num_clients [CLIENT_ARGUMENTS [... CLIENT_ARGUMENTS ]]
```

### Client Arguments

`CLIENT_ARGUMENTS` in the response above consists of the following:

```
s:application_name s:capabilities s:executable i:major i:minor i:pid
```

### Error

If there is an error then the [standard error reply](#replies) will be sent.

[top](#contents)

# List Sessions

List all the sessions that are visible to a gonzo server.

## Request

```
/nsm/server/list
```

## Reply

The reply for this endpoint contains the address `/nsm/server/list` followed by
an integer `num_sessions` that indicates how many sessions are visible to the gonzo server.
The arguments that follow are the names of the sessions.

```
/reply "/nsm/server/list" i:num_sessions [s:session_name [... s:session_name]]
```

### Notes

* _The reply format for this message is different than what nsmd uses._

[top](#contents)
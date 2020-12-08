# Module

`load event.signal`


This module provides the [[Event.Signal|event.signal#EventSignal]] class which provides an evenemential
callback mechanisme.


# Packages

* [[Event|Package Event]]

# Classes

## Event.Signal


This class provides an evenemential callback mechanisme. Multiple
callbacks can be connected to an instance using the [connect](#EventSignalconnect)
method. Each connected callback will then be called on a call to the
[()](#EventSignal-1) operator.

This class is not compatible with [[Event.Watcher|event.watcher#EventWatcher]].


### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+`  | [()](#EventSignal-1) | Calls each callbacks connected to the signal. Parameters provided to this ope... |
| `+`  | [connect](#EventSignalconnect) | Connects the signal to the given `func` function. The `func` function can eit... |
| `+`  | [disconnect](#EventSignaldisconnect) | Disconnects the signal and the given `func` function. The function will no mo... |
| `+`  | [new](#EventSignalnew) | Creates a new signal.  |
| `-`  | [slots](#EventSignalslots) |  |


# Descriptions

## Event.Signal.()

`def (self, ...)`


Calls each callbacks connected to the signal. Parameters provided to
this operator are also provided to the callbacks.


## Event.Signal.connect

`def (self, func)`


Connects the signal to the given `func` function. The `func`
function can either be a `function` or an instane of [[Callback|mint.function#Callback]].

Returns `true` if the function was correctly connected to the signal;
otherwise returs `false` .


`def (self, object, member)`


Connects the signal to an instance of [[Callback|mint.function#Callback]] using the `object`
instance and the `member` method.

Returns `true` if the callback was correctly connected to the signal;
otherwise returs `false` .


## Event.Signal.disconnect

`def (self, object)`


Disconnects the signal and the given `func` function. The function
will no more be called by the signal.

Returns `true` if the function was correctly disconnected from the
signal; otherwise returs `false` .


`def (self, object, member)`


Disconnects the signal and the callback using the `object` instance
and the `member` method. The callback will no more be called by the
signal.

Returns `true` if the callback was correctly disconnected from the
signal; otherwise returs `false` .


## Event.Signal.new

`def (self)`


Creates a new signal.


## Event.Signal.slots

`[]`




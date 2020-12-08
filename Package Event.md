# Description



The `Event` package provide classes to send and schedule events. The core class
of this package is [[Event.Watcher|event.watcher#EventWatcher]] which schedule events. Most of the classes
of this package can be activated to trigger the watcher.

Example :
```mint
load event.watcher
load event.event

watcher = Event.Watcher()
event1 = Event.Event()
event2 = Event.Event()
event3 = Event.Event()

watcher.watch(event1)
watcher.watch(event2)
watcher.watch(event3)

// waits for 10000ms or for an event activation
for event in watcher.poll(10000) {
	// handle event
}
```

The event classes of this package are thread safe and meaned to be used to
performe inter-thread communication.


# Classes

* [[Event.Event|event.event#EventEvent]]
* [[Event.File|event.file#EventFile]]
* [[Event.Pipe|event.pipe#EventPipe]]
* [[Event.Signal|event.signal#EventSignal]]
* [[Event.Timer|event.timer#EventTimer]]
* [[Event.Watcher|event.watcher#EventWatcher]]


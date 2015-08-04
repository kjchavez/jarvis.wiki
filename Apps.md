# Jarvis Apps

## Writing an app
The core components of a Jarvis app are:

1. A python package that exposes the callbacks to be triggered
2. A manifest.prototxt describing routes that trigger the callbacks
3. A state.proto file defining the structure of app state
4. A setup.py script to be executed when app is loaded into Jarvis

A typical, simple app directory should look like this:

    app/
        __init__.py
        main.py
        setup.py
        manifest.prototxt
        state.proto

### __init__.py
In the example above, we assume the callbacks are defined in `main.py`. In that case, we could simply have

    from main import *

or explicitly import the callbacks

### setup.py
A script that will be executed only once, when Jarvis is first booted up. Primarily, this is responsible for setting the initial state correctly for the app (if it isn't the default from the protobuf)

### manifest.prototxt
See the example manifest.prototxt in the `lightapp`. The manifest defines criteria for each of the apps actions. If a Jarvis intent matches the listed action and ALL required parameters, it will trigger the route and the corresponding program will be executed.

### state.proto
Defines the structure of an app's state, as it will be stored in the Jarvis state module.

## What actions can I use?
Jarvis, Mark I, uses API.ai as part of its backend. This means that we get a lot of *actions* for free. It's easiest to build an app using the intents/actions already included as part of their *Domain Knowledge.* In particular, check out the intents described at [http://api.ai/docs/domains/#smarthome](http://api.ai/docs/domains/#smarthome).

Of course, you are welcome to use actions that are not included in these domains. In which case, you must provide two additional files in the app directory:

    entities.json
    intents.json

If you choose to go this route, there are a few Jarvis-specific entities that can help you build your own. In particular:

    jarvis.room

**TODO:** The possible values for these entities should be established when Jarvis boots up, as part of a configuration process.
The python "Bridge" connects the "Runtime" to the python ecosystem including SAGA for generating actions and conversations. This is the layer that supports customizations. See the `python/demos` folder for examples on things like running a custom local model instead of OpenAI.

## The Communication Flow
1. On startup, the Runtime waits until it's connected to the bridge over socketio.
2. Once connected, the Runtime tells the bridge that it's ready via socketio, but doesn't start the simulation immediately.
3. This is where customization of the environment can take place. At launch we are heavily limiting the customization, but each release will bring more options.
4. When it's ready, the Bridge tells the Runtime to resume the simulation.
5. As characters need to generate actions or generate conversations, the Runtime makes a request to the Bridge. More events will be added over time that your code will be able to react to. 
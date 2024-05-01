The python "Bridge" connects the "Runtime" to the python ecosystem including SAGA for generating actions and conversations. This is the layer that supports customizations. See the `python/demos` folder for examples on things like running a custom local model instead of OpenAI.

## The Communication Flow
1. On startup, the Bridge asks the user to choose a demo.
2. Once a demo is selected and configured, the Runtime is launched as a separate process and the Bridge waits for it to connect.
3. Once connected, the Runtime tells the bridge that it's ready via socketio, but doesn't start the simulation immediately.
4. This is where customization of the simulation can take place.
5. When it's ready, the Bridge tells the Runtime to resume the simulation.
6. As characters need to generate actions or generate conversations, the Runtime makes a request to the Bridge. 
7. A number of other events are sent while the simulation is running to allow for additional customization.

## Running the Bridge
When running a Bridge demo from the command line with the --runtime flag, additional flags can be provided to customize the behavior of the Runtime application. These flags must appear INSIDE the double quotes so they will be passed to the Runtime correctly.

Example: `python -m run_demos --runtime "PATH_TO_ITCHIO_DIR/ThistleGulch.exe -agents wyatt_cooper jack_kane -no_conversations -no_player_choice -no_simulation_block -cost_warning_threshold 5"`

## Available Flags
* **-host \<url of host machine\>** : Host url where thistle-gulch is running (localhost by default)
* **-port \<port id\>** : Port to send messages over (8080 by default)
* **-agents \<space-separated list of NPC ids\>** : The characters that will use the Bridge to choose their actions. To find a character’s ID, select them in the Runtime and choose **COPY ID** (characters use a built-in scoring system to choose the next action by default)
* **-no_conversations** : Disables all conversations
* **-no_simulation_block** : Don’t pause the simulation when requesting actions from the Bridge (The simulation is paused by default)
* **-no_player_choice** : Disables the popup dialog that allows the player to choose one of the options returned by thistle-gulch (Player choice dialog is enabled by default) 
* **-cost_warning_threshold \<dollar amount\>** : When this dollar threshold is crossed, a warning popup will appear and the simulation will be paused. At this time, only OpenAI models are supported. (1.0 by default)

# Demos
A suite of demos has been included to showcase how to override the default behavior of SAGA, integrate custom models, and utilize various API calls to customize the simulation for different scenarios. To try the demos, follow the process in the [Quickstart](https://github.com/fablestudio/thistle-gulch?tab=readme-ov-file#quick-start) and choose one of the provided options. To explore the demos in depth and see how they work, check out the source code on Github: https://github.com/fablestudio/thistle-gulch/tree/main/python/demos


## Extending the Demos
The simplest way to extend this project for your own use case is to copy and paste one of the demo classes. We recommend creating a new python file for your class to make future updates easy to rebase.

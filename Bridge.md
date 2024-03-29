The python "Bridge" connects the "Runtime" to the python ecosystem including SAGA for generating actions and conversations. This is the layer that supports customizations. See the `python/demos` folder for examples on things like running a custom local model instead of OpenAI.

## The Communication Flow
1. On startup, the Runtime waits until it's connected to the bridge over socketio.
2. Once connected, the Runtime tells the bridge that it's ready via socketio, but doesn't start the simulation immediately.
3. This is where customization of the environment can take place. At launch we are heavily limiting the customization, but each release will bring more options.
4. When it's ready, the Bridge tells the Runtime to resume the simulation.
5. As characters need to generate actions or generate conversations, the Runtime makes a request to the Bridge. More events will be added over time that your code will be able to react to. 

## Runtime Flags
When running the Thistle Gulch Runtime from the command line, flags can be used to customize the behavior of the application. If running with the –runtime flag via the python Bridge, these flags must appear INSIDE the double quotes.

Example: `python -m run_demos --runtime "PATH_TO_ITCHIO_DIR/ThistleGulch.exe -agents wyatt_cooper jack_kane -no_conversations -no_player_choice -no_simulation_block -cost_warning_threshold 5"`

## Available Flags
* **-host \<url of host machine\>** : Host url where thistle-gulch is running (localhost by default)
* **-port \<port id\>** : Port to send messages over (8080 by default)
* **-agents \<space-separated list of NPC ids\>** : The characters that will use the Bridge to choose their actions. To find a character’s ID, select them in the Runtime and choose “COPY ID” (characters use a built-in scoring system to choose the next action by default)
* **-no_conversations** : Disables all conversations (conversations are enabled by default)
* **-no_simulation_block** : Don’t pause the simulation when requesting actions from the Bridge (The simulation is paused by default)
* **-no_player_choice** : Disables the popup dialog that allows the player to choose one of the options returned by thistle-gulch (Player choice dialog is enabled by default) 
* **-cost_warning_threshold \<dollar amount\>** : When this dollar threshold is crossed, a warning popup will appear and the simulation will be paused. At this time, only OpenAI models are supported. (1.0 by default)

# Other Available Demos
Additional demos have been included to show various methods of overriding the default behavior of SAGA or using custom models with SAGA. To try the demos, follow the process in the quickstart above and choose one of these options below.

## List of Demos
The source code for these demos can be found in thistle-gulch/python/demos/override_action_options.py

### SagaServer
Runs SAGA as a server without any additional modifications. Identical in functionality to just running SAGA directly.

### PrintActionsAndPickFirst
Prints the options returned by SAGA and automatically chooses the first option for the Runtime to execute.

### SkipSagaAlwaysDoTheDefaultAction
Skips sending the SAGA request completely, and just chooses the default option given by the Runtime.

### ReplaceContextWithYamlDump
Formats the prompt context as a YAML string before sending it to SAGA.

### UseLlama2Model
Uses the Llama2 model as the LLM instead of OpenAI when choosing actions and generating conversations.

## Extending the Demos
The simplest way to extend this project for your own use case is to copy and paste one of the demo classes. We recommend creating a new python file for your class to make future updates easy to rebase.

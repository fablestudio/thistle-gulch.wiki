The [Thistle Gulch Runtime](https://fablestudio.itch.io/thistle-gulch) is a standalone application that provides a 3D world to visualize and execute the actions chosen by the thistle-gulch Bridge/SAGA. The Runtime application is launched from the command line using the `–runtime` flag with either the `thistle_gulch.bridge` or `run_demos` python module. Various additional flags may be provided to the Runtime when launching from the command line - see the [README](https://github.com/fablestudio/thistle-gulch) for a full list of flags.

## Basic Controls
The default controls are based on popular “strategy” style games:
* Middle mouse button orbits the camera around a central pivot. 
* WASD moves the camera along the ground.
* Hold Shift to move fast.
* Left-Click on objects to interact with their context menu and re-center the camera pivot.
* Right-Click or ESC to close menus.
* A detailed list of controls is available in the [Settings](https://github.com/fablestudio/thistle-gulch/wiki/Runtime#settings) menu.

## Alternate Cameras
![Camera Icon](assets/images/camera.png)

The camera shutter button on the bottom left of the screen provides a way to experience the world from a First-Person point of view. This mode has a more traditional control scheme with full collisions, allowing the player to climb stairs, jump, crouch, and run. 

Double-jump to enter a special “God” camera mode that can fly around completely unconstrained. 

Press right-click or ESC to exit these alternative camera modes.

## Settings
![Settings Icon](assets/images/settings.png)

The settings menu allows the player to adjust the Graphics Quality, Volume, Music, Sound FX, and Look Sensitivity using sliders. A detailed description of the controls is also found here.

* Connect/Disconnect to Bridge - Manually connects to or disconnects from the Bridge. (See Bridge HUD indicator below.)
* Respawn - Places the camera back at the origin.
* Exit to Desktop - Closes the application.

## Bridge Agents
By default, NPCs use a simple scoring system to automate their behaviors based on underlying commodities such as Energy and Hunger. When opening the application from the command line, the `-agents` flag can be used to specify which of these NPCs should use the Bridge to make decisions using an LLM instead of the built-in scoring system. Increasing the number of agents will increase the number of outbound requests to the Bridge, and this generally correlates with increased costs to run the simulation. Having more agents also may tend to slow down the overall progress of the simulation, especially if the `-no_simulation_block` flag is _not_ used. We recommend starting with a small number of agents and increasing them over time as you explore the system’s capabilities.

## NPC Quick Selection Panel
A grid of icons on the right side of the screen provides quick access to every NPC in the world. Clicking on an icon will immediately move the camera to the corresponding NPC’s current position in the world. The icons for any Bridge Agents that were specified using the `-agents` flag will have a light purple outline. 

![Quick Selection Panel](assets/images/quick-selection-panel.png)

## NPC Focus

Left-click any NPC and choose Focus to make them the active NPC.

![Focus NPC Button](assets/images/focus-npc.png)

Once focused, the NPC’s Focus Panel will appear in the top-left corner of the screen.
* The “Target” icon moves the camera to this NPC, similar to using the Quick Selection Panel icons.
* The “X” icon immediately cancels their current action.
* The “Expand” icon will expand the panel for more detailed information about the NPC.

![Focus Panel Minimized](assets/images/focus-panel-collapsed.png)

The expanded Focus Panel gives detailed information about this NPC:
* Full Name
* Character Summary
* Current Action
* Energy Level

![Focus Panel Expanded](assets/images/focus-panel-expanded.png)

Three additional buttons along the bottom of the focus panel provide additional information about the NPC:

**Calendar**- Displays any scheduled activities.

![Calendar Panel](assets/images/calendar.png)

**Character Details** - The full summary and background story for the NPC

![Character Details Panel](assets/images/character-details.png)

**History** - the list of events executed by this NPC in reverse chronological order

![History Panel](assets/images/history-panel.png)

**Conversations**- Click on any conversation in the History Panel to see the full transcript

![Conversation Panel](assets/images/conversations.png)

## Focused NPC Interaction Overrides
When an NPC is focused, the player can also manually choose to interact with other objects or NPCs on their behalf. Selecting another object will show a context menu with actions that are relevant to the focused NPC.

For example, focusing on Wyatt Cooper and clicking on the cash register at the Trading Post will show an option to Buy Something along with other actions that are related to the Trading Post.

![Object Context Menu](assets/images/object-context-menu.png)

Alternatively, when selecting an NPC we see an option to Talk to them. Note that the inventory-related options are not available in this case since neither NPC had any inventory items at this point in time.

![NPC Context Menu](assets/images/npc-context-menu.png)

## Time Panel
A time panel in the bottom right corner provides the current time, number of days since the simulation started, and a few buttons to control the speed of the simulation.

![Time Panel](assets/images/time-panel.png)

* **Pause** - Stops the simulation tick from calculating new actions or generating conversations. Any outbound requests will still be processed and their responses received, but no action will be taken until the simulation is un-paused.
* **Play** - Plays the simulation at a rate of 1 minute of simulated time per 1 second of real time.
* **Fast-forward** - Plays the simulation at a rate of 5 minutes of simulated time per 1 second of real time.
* **Faster-forward** - Plays the simulation at a rate of 10 minutes of simulated time per 1 second of real time.

## Bridge HUD
A heads-up display for the Bridge can be found in the top-right corner of the screen. 
The circle indicates the connection status of the Bridge: 
* White = Connected
* Red = Disconnected

![Bridge HUD Connected](assets/images/bridge-hud-connected.png)
![Bridge HUD Disconnected](assets/images/bridge-hud-disconnected.png)

The Cost Estimator gives an estimated cost in dollars for the total LLM usage in the current session based on token counts. Currently, estimates are only given for OpenAI models but we expect to support other models in the future.

![Bridge HUD Cost Estimate](assets/images/bridge-hud-cost-estimate.png)

## Player Choice Dialog
The Player Choice Dialog appears any time the Bridge returns a response for NPC action generation. The first choice in the list is the one with the highest score as determined by the Bridge/SAGA. The choice without an icon (in this case “Talk to Rose Morgan…”) is the default option provided by the Runtime based on its own internal scoring system. Choosing Cancel has the same effect as choosing this default option. If you wish to disable this Dialog and have the simulation automatically choose the first option in the list, use the `-no_player_choice` flag when launching the runtime.

![Player Choice Dialog](assets/images/player-choice-dialog.png)

## Cost Threshold Dialog
The Cost Threshold Dialog pauses the simulation after a certain amount of money has been spent, giving the user a way to approve additional costs before continuing forward. Use the `-cost_warning_threshold` flag to specify the dollar amount (default is 1). Only OpenAI model estimates are available at this time.

![Cost Threshold Dialog](assets/images/usage-threshold-dialog.png)
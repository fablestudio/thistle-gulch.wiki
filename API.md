The Thistle Gulch API provides access to many different aspects of the [Runtime application](https://github.com/fablestudio/thistle-gulch/wiki/Runtime)

We have provided a number of [Demos](https://github.com/fablestudio/thistle-gulch/tree/main/python/demos) on Github that showcase how to use the API for different scenarios.

See the [API Source Code](https://github.com/fablestudio/thistle-gulch/blob/main/python/thistle_gulch/api.py) on Github for the required parameters in each API call. Here we simply provide an overview of the interface:

# Simulation API
See the [Simulation Demos](https://github.com/fablestudio/thistle-gulch/blob/main/python/demos/simulation_commands.py) for detailed examples.

### resume()
Start or resume the simulation using the last known simulation speed. Resume can only be called if the simulation is currently paused or an error will be thrown. `on_tick` events are sent from the Runtime on every simulation tick once it has been resumed. This has the same effect as pressing the Play button in the Runtime [Time Panel](https://github.com/fablestudio/thistle-gulch/wiki/Runtime#time-panel) in the lower right corner of the UI. 

### pause()
Pause the simulation. The simulation time clock will no longer be incremented, `on_tick` events will no longer be sent from the Runtime, and all characters will freeze in place. The Runtime remains interactive however - the camera can still be moved and objects can be inspected. Pausing can be useful for executing long-running tasks that need to completed before resuming the simulation. This has the same effect as pressing the Pause button in the Runtime [Time Panel](https://github.com/fablestudio/thistle-gulch/wiki/Runtime#time-panel) in the lower right corner of the UI.

### set_speed()
Change the speed of the simulation. The default play speed of the simulation is one minute of sim time per second of real time, but sometimes this is too slow if we're waiting to see the effect of an action that takes hours or days of simulation time to complete. A set of predefined speed constants is provided to allow the simulation to run at up to 20 minutes of sim time per second of real time.

### set_start_date()
Set the simulation start date and time. This is the date at which the "Day 1" of simulation time is calculated in the [Time Panel](https://github.com/fablestudio/thistle-gulch/wiki/Runtime#time-panel). By default, the simulation starts at 8am so this can be useful for changing the time of day to something else, which in turn affects the environment lighting in the Runtime. Must be set in the on_resume callback otherwise an error will be thrown - changing the date or time after the simulation has started is not currently supported.

### get_world_context()
Request all contextual information from the simulation world. This includes things like available interactions, memories, conversations, skills, etc. This information can be used in many different ways: construct actions using skills, use the current time to trigger an event, observe what other characters are doing or conversing about, finding available locations to travel to, etc.

## modal()
Display a modal dialog with a title and message and button options. Modals are useful for getting user input or displaying important information that requires immediate attention.

# Character API
See the [Character Demos](https://github.com/fablestudio/thistle-gulch/blob/main/python/demos/character_commands.py) for detailed examples.

### enable_agent()
Enable or disable the Bridge agent for a specific character. Enabled agents generate their actions using the python Bridge by sending requests to generate action options. Disabled agents generate their actions in the simulation Runtime using a simple scoring system similar to the one used by The Sims. The agent state does not affect conversation generation - all characters use the Bridge for this purpose.

### update_character_property()
Set a character property to a new value. Characters in Thistle Gulch come with a set of pre-defined properties such as energy, description, and backstory which ultimately define the behavior of the character in the simulation via the generation of actions and conversations. For instance, changing a character's backstory alters their motivations and can lead them to make very different decisions when interacting with other characters.

### get_character_context()
Request all contextual information about a specific character and other relevant world states. This includes things like available interactions, memories, conversations, current action, and other details. This information can be used in many different ways: construct actions using skills, use the current time to trigger an event, observe what other characters are doing or conversing about, finding available locations to travel to, etc.

### override_character_action()
Interrupt the character's current action with the one provided. An action is constructed using one of the [available skills](https://github.com/fablestudio/thistle-gulch?tab=readme-ov-file#skills-and-actions) and sent to the Runtime, which causes the character to immediately stop their current action and begin the new one. This can be useful for orchestrating a series of events over time, or in response to another action that was executed in the simulation. Keep in mind that while the action is guaranteed to start executing, other events in the simulation may still interrupt it for various reasons (e.g. energy goes to zero, character is arrested, etc.)

### focus_character()
Focusing a character shows the character UI and navigation path, and allows the player to take actions on their behalf. A focused character's name label is highlighted, and their chat bubble (and those of any conversation partners) will render on top of everything else. Calling focus_character with a null character id will clear the focus state. Focusing does not cause the camera to follow the character - use the follow_character command if this is desired.

### character_memory_add()
Add a new memory to a character. A subset of these memories are included automatically in the conversation and action generation prompts based on their importance_weight. Memories can be accessed from the WorldContextObject via api.get_world_context().

### character_memory_remove()
Remove a specific memory from a character by id. Memories can be accessed from the WorldContextObject via api.get_world_context().

### character_memory_clear()
Clear all memories for a specific character. Useful for clearing pre-defined character memories in preparation for replacing them with new ones.

# Camera API
See the [Camera Demos](https://github.com/fablestudio/thistle-gulch/blob/main/python/demos/camera_commands.py) for detailed examples.

### follow_character()
Follow a specific character with the camera. When triggered, the camera pivot instantly moves to the given character and follows them as they navigate around the world. Calling follow_character with a null character id will cause the camera to stop following. A followed character's name label and chat bubble (and those of any conversation partners) will render on top of everything else.

### place_camera()
Place the camera with a specific position, rotation and field of view. This temporarily switches to the "God" camera mode - Press ESC or click anywhere in the screen to restore the default camera mode. Useful for programmatically moving the camera for cinematic purposes.

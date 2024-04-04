The Thistle Gulch API provides access to many different aspects of the [Runtime application](https://github.com/fablestudio/thistle-gulch/wiki/Runtime)

We have provided a number of [Demos](https://github.com/fablestudio/thistle-gulch/tree/main/python/demos) on Github that showcase how to use the API for different scenarios.

See the [API Source Code](https://github.com/fablestudio/thistle-gulch/blob/main/python/thistle_gulch/api.py) on Github for the required parameters in each API call. Here we simply provide an overview of the interface:

# Simulation API

## resume

        Start or resume the simulation using the last known simulation speed

## pause

        Pause the simulation


## set_speed

        Change the speed of the simulation


## set_start_date

        Set the simulation start date. Only works if the simulation has not been started yet.


# Character API

## enable_agent

        Enable or disable the LLM agent for the given persona_id.
        Enabled agents generate their actions using the python Bridge.
        Disabled agents generate their actions in the simulation Runtime using a simple scoring system.


## update_character_property

        Update a property value for the given persona

## get_character_context

        Request all contextual information about a specific character


## override_character_action

        Interrupt the character's current action with a new one


## focus_character

        Focusing a character shows the character UI and navigation path, and allows the player to take actions on their behalf

# Camera API

## follow_character

        Follow a specific character with the camera


## place_camera

        Place the camera at a specific position and rotation

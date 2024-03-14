This project consists of two parts that work together: The [Thistle Gulch Simulation](https://fablestudio.itch.io/thistle-gulch) running in a 3D game engine we call a "Runtime" and a python bridge (referred to simply as the "Bridge" from here on out) that acts similar to a client for the Runtime. While each CAN be run independently - for the proper functioning, you will need both parts.

# [[Dependencies]]
You will want to make sure you have all necessary dependencies including, python > 3.10, poetry, OpenAI API (by default), and the itch.io app and access to the runtime before you get started.

# [Quick Start](/fablestudio/thistle-gulch)
The README contains a Quickstart section that will setup the default SAGA using GPT-3.5-turbo.

# [[Runtime]] Documentation
The Thistle Gulch Runtime is a standalone application that provides a 3D world to visualize and execute the actions chosen by SAGA and/or the thistle-gulch Bridge.

# [[Bridge]] Documentation
The Bridge also leverages our [open-source SAGA python library](https://github.com/fablestudio/fable-saga) to generate actions and conversations. The Bridge allows many aspects of the simulation to be customized or overridden by manipulating the metadata and/or prompts that are sent to SAGA. 


# Costs and Licenses
At this time, Fable is not charging for access to the Runtime and it's not our intention to do so any time soon. We even have plans to make more of it available as open-source but as we are using third-party access we can't provide source level access right now. The bridge is available in this repo under a non-commercial use open-source license, while the Runtime is currently available for free under our standard Fable Studio EULA.

Fable doesn't host any services around either product yet, but for the LLM functionality you will need to use either a local model or an LLM Service provider. By default we provide OpenAI via the SAGA demo and use GPT-3.5-turbo by default. You can override this to one of their other models. As a convenience, we try to track token counts and will show you an estimate in the upper right corner. We DO NOT provide any guarantees around that, but we try to keep it up to date for the OpenAI models. GPT-4 has much better results, but the costs are 10x. Make sure you set sensible limits and are validating costs with your provider.





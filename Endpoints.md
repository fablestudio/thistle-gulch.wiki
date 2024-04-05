The Thistle Gulch Bridge provides various endpoints for the Runtime (or other applications) to communicate with it through SocketIO messages.

## generate-actions
Generates a list of action options from a context and list of skills. The Runtime uses this endpoint when deciding the next action for characters that have their [Bridge agents enabled](https://github.com/fablestudio/thistle-gulch/wiki/API#enable_agent). One request is sent per character, but concurrent requests are supported. By default, this request is forwarded to the [SAGA ActionsAgent](https://github.com/fablestudio/fable-saga/blob/main/fable_saga/actions.py) to construct a prompt and generate the actions using LangChain and the specified LLM. See the [Action Generation Demos](https://github.com/fablestudio/thistle-gulch/blob/main/python/demos/override_actions.py) for examples that demonstrate how to override the default behavior of this endpoint.

## generate-conversation
Generates a conversation between one or more characters. A context is provided with descriptions of the characters, previous conversations, and memories so that the dialogue is relevant to their respective personalities and the state of the simulation. One request is sent per conversation, but concurrent requests are supported. By default, this request is forwarded to the [SAGA ConversationAgent](https://github.com/fablestudio/fable-saga/blob/main/fable_saga/conversations.py) to construct a prompt and generate the conversation using LangChain and the specified LLM. Conversations can also be hard-coded or generated offline and sent to the Runtime using the converse_with skill directly (see the [Custom Conversation Demo](https://github.com/fablestudio/thistle-gulch/blob/main/python/demos/character_commands.py) for details.)

## simulation-ready

## simulation-tick
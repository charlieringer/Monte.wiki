
# Constructors:
| Name|Description|
| ------------- |:-------------|
|BasicMCTS()| Constructs an AI using the Basic MCTS algorithm and the default settings|
|BasicMCTS(string file)| Constructs an AI using the Basic MCTS algorithm and the settings file provided|
|BasicMCTS (double _thinkingTime, float _exploreWeight, int _maxRollout)| Constructs an AI using the Basic MCTS algorithm and the settings provided|

# Methods:

|Return Type|Name|Description|
| ------------- | ------------- |:-------------|
|void|run(AIState initalState)| Starts the AI with a supplied starting state.|
|void|reset()| Used once the next move have been retrieved to reset the AI ready for the next iteration|

# Fields:

|Type|Name|Description|
| ------------- | ------------- |:-------------|
|bool|done| True if the AI has finished thinking, false otherwise|
|bool|started| True if this AI iteration has started|
|AIState|next| The next move, represented in an AI state. Null if the AI is thinking|

# Constructors:
| Name|Description|
| ------------- |:-------------|
|BasicMCTS()| Constructs an AI using the Basic MCTS algorithm and the default settings|
|BasicMCTS(string file)| Constructs an AI using the Basic MCTS algorithm and the settings file provided|
|BasicMCTS (double _thinkingTime, float _exploreWeight, int _maxRollout)| Constructs an AI using the Basic MCTS algorithm and the settings provided|

# Methods:

|Return Type|Name|Description|
| ------------- | ------------- |:-------------|
|void|run(AIState initalState)| Constructs an AI using the Basic MCTS algorithm using the settings file provided|
|void|reset()| Constructs an AI using the Basic MCTS algorithm using the settings provided|

# Fields:

|Type|Name|Description|
| ------------- | ------------- |:-------------|
|bool|done| True if the AI has finished thinking, false otherwise|
|bool|started| True if this AI iteration has started|
|AIState|next| The next move, represented in an AI state. Null if the AI is thinking|
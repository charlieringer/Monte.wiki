# Description:
A Monte Carlo Tree Search method with used a supplied Model to 'soft prune' the search tree (so bad moves will be de-prioritised for simulation). To use:
* Create a class which inherits from AI State.
* Train a model and construct it (see Model for more infomation).
* Construct this using one of the supplied constructors. 
* When you are ready to calculate the next move pass the current state into run()
* The AI will run on a sperate thread so keep checking back to see if the `done` flag is true. (The AI runs on a separate thread to decouple it from your code.)
* Once the AI is done and you have retrieved the next state from `next` call `reset()` to reset the AI.

# Constructors:
| Name|Description|
| ------------- |:-------------|
| MCTSWithSoftPruning(Model _model)| Constructs an AI using the supplied model and the default settings|
| MCTSWithSoftPruning(Model _model, String settingsFile)| Constructs an AI using the supplied model and the settings file|
| MCTSWithSoftPruning (int _numbSimulations, double _exploreWeight, int _maxRollout, Model _model, double _softPruneWeight, double _drawScore)| Constructs an AI using the settings and model provided|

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
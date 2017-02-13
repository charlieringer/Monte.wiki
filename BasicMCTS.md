#Descripton:
The simplest Monte Carlo Tree Search method. To use:
* Create a class which inherits from AI State.
* Construct this using one of the supplied constructors. 
* When you are ready to calculate the next move pass the current state into run()
* The AI will run on a sperate thread so keep checking back to see if the 'done' flag is true.
* The AI runs on a separate thread to decouple it from your code.
* Once the AI is done and you have retrieved the next state from 'next' call reset() to reset the AI

# Constructors:
| Name|Description|Exceptions|
| ------------- |:-------------|:-------------|
|BasicMCTS()| Constructs an AI using the Basic MCTS algorithm and the default settings|Throws **System.IO.FileNotFile** if the Default Settings File is missing (usually because the user has moved it). Throws **System.Xml.XmlException** is the XML is malformed, again usually only if the user has tampered with it.|
|BasicMCTS(string file)| Constructs an AI using the Basic MCTS algorithm and the settings file provided|Throws **System.IO.FileNotFile** if the supplied File is missing. Throws **System.Xml.XmlException** is the supplied XML is malformed.
|BasicMCTS (double _thinkingTime, float _exploreWeight, int _maxRollout)| Constructs an AI using the Basic MCTS algorithm and the settings provided|

# Methods:

|Return Type|Name|Description|Exceptions|
| ------------- | ------------- |:-------------|:-------------|
|void|run(AIState initalState)| Starts the AI with a supplied starting state.||
|void|reset()| Used once the next move have been retrieved to reset the AI ready for the next iteration||

# Fields:

|Type|Name|Description|
| ------------- | ------------- |:-------------|
|bool|done| True if the AI has finished thinking, false otherwise|
|bool|started| True if this AI iteration has started|
|AIState|next| The next move, represented in an AI state. Null if the AI is thinking|
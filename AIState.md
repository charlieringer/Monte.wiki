# Description:
An AIState represents a particular game state and is used with any of the AI Agents or the Reinforcement Learning. It is a state, represented by an int[] (although you may implement your own representation if not using Reinforcement Learning) along with a parent (the state the game was previously in) and it's children (all possible states the game maybe in after the next move). 

To use you must define a class which inherits from AIState and implements two functions, `generateChildren()` and `getWinner()`.

`getWinner()` should return 0 if player 0 has won, 1 if player 1 has won, 2 if there is a draw and -1 if the game is still ongoing.

`generateChildren()` should calculate all the possible moves and create then, store them as the children as well as returning them. When constructing children use the `AIState(int pIndex, AIState _parent, int _depth, int[] _stateRep, int _numbPieceTypes)` constructor. The player index should be the player that the current AIState is not, it's parent should be the current AI State, it's depth should be incremented and the state rep etc. should represent the new board.

Feel free to also implement your own constructors if you need to set up your states in a different way

# Constructors (call as base(params) from inside inherited class:
| Name|Description|
| ------------- |:-------------|
|AIState(int pIndex, AIState _parent, int _depth)|Constructs an AI State base class with: <ul><li>A player index <li>A parent <li>A depth |
|AIState(int pIndex, AIState _parent, int _depth, int[] _stateRep, int _numbPieceTypes)|Constructs an AI State base class with <ul><li>A player index <li>A parent <li>A depth <li>A state rep <li>The number of different pieces<ul>|
|AIState()|Constructs an empty AI State base class|

# Abstract Methods:

|Return Type|Name|Description|
| ------------- | ------------- |:-------------|
|abstract List&lt;AIState&gt;|generateChildren ()| Needs to create a list of all child states, set children to it and also return the list. |
|abstract int|getWinner ()| Must return -1 if the game is ongoing, 0 if player 0 has won, 1 if player 1 has won and 2 if the game is a draw.|

# Methods:

|Return Type|Name|Description|
| ------------- | ------------- |:-------------|
|void|addWin ()| Adds a win to this AIState and a loss to it's parent etc.  |
|void|addLoss ()| Adds a loss to this AIState and a win to it's parent etc.  |
|void|addDraw (double value)| Adds a % of a win to this AIState and a % of a win to it's parent etc. Value = % that % (should be between 0-1) |

# Fields:
|Type|Name|Description|
| ------------- | ------------- |:-------------|
|int| playerIndex | The player who caused this state e.g. the person who just moved. (Should be 0 or 1 only).|
|int|depth| How far ahead from an initial state the state is|
|AIState|parent| The state that preceded this move|
|List&lt;AIState&gt;|children| All possible states from this state|
|int[]|stateRep|This is an int[] representation of the game state. Treat this like a save game, you must be able to write a game state to this and read it back + have not 2 states have the same stateRep. A 0 in the stateRep should mean empty and each pieces needs it's own int from 1-number of pieces. These need to be sequential although the ordering does not matter.|

# Sample Code:
```C#
    public class SampleAIState : AIState
    {
        public SampleAIState()
        {
            stateRep = new int[SIZE_OF_BOARD];
            playerIndex = 0;
            parent = null;
            depth = 0;
        }

        public SampleAIState(int pIndex, AIState _parent, int _depth, int[] _stateRep) : base(pIndex, _parent, _depth, _stateRep){}

        public override List<AIState> generateChildren()
        {
            List<AIState> children = new List<AIState> ();

            /*
            Work out which moves are possible and add them to children
            */

            this.children = children;
            return children;
        }

        public override int getWinner()
        {
            //workout if player 0 wins...
            if(player0Wins) return 0;
            //workout if player 1 wins...
            if(player1Wins) return 1;
            //workout if it was a draw...
            if(draw) return 2;
            //Otherwise game is still going...
            return -1;
        }
    }
```
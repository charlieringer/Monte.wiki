# Description:
An AIState represents a particular game state for use with any of the AI Agents or learning. Basically it is a state, represented by an int[] (although you may implement your own representation if not using learning) along with a parent (the state the game was previously in) and it's children (all possible state the game maybe in after the next move. 

To use you must define a class which inherits from AIState and implements two functions, generateChildren() and getWinner().

# Constructors (call as base(params) from inside inherited class:
| Name|Description|
| ------------- |:-------------|
|AIState(int pIndex, AIState _parent, int _depth)||
|AIState(int pIndex, AIState _parent, int _depth, int[] _stateRep)||
|AIState(int pIndex)||
|AIState(int pIndex, int[] _stateRep)||

# Methods:

|Return Type|Name|Description|
| ------------- | ------------- |:-------------|
|void|run(AIState initalState)| Starts the AI with a supplied starting state.|
|void|reset()| Used once the next move have been retrieved to reset the AI ready for the next iteration|

# Fields:
|Type|Name|Description|
| ------------- | ------------- |:-------------|
|int| playerIndex | The player whose turn it is (should be 0 or 1 only).|
|int|depth| How far ahead from an initial state the state is|
|AIState|parent| The state that preceded this move|
|List<AIState>|children| All possible states from this state|
|int[]|stateRep||

# Sample Code:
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
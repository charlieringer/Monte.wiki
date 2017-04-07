# Description 
An AIState represents a particular game state for use with any of the AI Agents or learning. Basically it is a state, represented by an int[] (although you may implement your own representation if not using learning) along with a parent (the state the game was previously in) and it's children (all possible state the game maybe in after the next move. 

To use you must define a class which inherits from AIState and implements two functions, generateChildren() and getWinner().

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
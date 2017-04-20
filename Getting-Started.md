# Getting Started
* Download this project
* Move Monte.dll and the Default Settings to a folder called 'Monte' in your Unity projects Assets directory 
* At the top of each file that uses Monte add 'using Monte;'
* Read the documentation about AIState and create your own
* Look at the sample games to see how the AI loop works
* Off you go!

# Sample Game Loop
The AI works on a separate thread so, when it is time for the AI to make a move, you just need to kick off the AI with the current state and keep checking back in on it each update loop to see how it is getting on. Then, once it is finished simply get the next state and your AIs move.

    public void runGame()
    {
        //If it is not the human player's
        if (!playersTurn){
            //AIs turn
            if (!ai.started) ai.run(currentState);
            if (ai.done){
                  currentState = ai.next;//Note: You nay need to cast this to the correct type
                  ai.reset();
                  playersTurn = true;
                  int result = latestAIState.getWinner(); 
                  if (result == 2) { winlose.text = "You drew!"; //If 2 then a draw
                  else if (result == playerIndx)winlose.text = "You won!"; //If playerIndx then win
                  else winlose.text = "You lost!";
            }
        }
    }
# Unity Examples
* If you would like to view a sample Unity project it can be found at https://github.com/cring002/MonteExamples
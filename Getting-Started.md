# Getting Started
* Download this project
* Move Monte.dll and the Default Settings to a folder called 'Monte' in your Unity projects Assets directory 
* At the top of each file that uses Monte add 'using Monte;'
* Read the documentation about AIState and create your own
* Look at the sample games to see how the AI loop works
* Off you go!

# Sample Game Loop

    public void runGame()
    {
        //If it is not the human player's turn and the game is playing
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
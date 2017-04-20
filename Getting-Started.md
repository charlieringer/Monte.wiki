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
		if (!(currentPlayersTurn == playerIndx) && gamePlaying) {
			//Turn on the AIThinking popup
			AIThinking.SetActive(true);
			//Check the AI
			int result = if (!ai.started)
		{
			//Start it with the current state.
			AIState currentState = new OCAIState((currentPlayersTurn+1)%2, null, 0, latestStateRep, lastMovePlayed, numbMovesPlayed);
			ai.run(currentState);
		}
		//Otherwise if the AI is done 
		else if (ai.done)
		{
			//Get the next state (after the AI has moved)
			OCAIState nextAIState = (OCAIState)ai.next;
			//Unpack the state 
			latestAIState = nextAIState;
			latestStateRep = nextAIState == null ? null : nextAIState.stateRep;
			//Reset the AI
			ai.reset();
			//Switch which player is playing
			currentPlayersTurn = (currentPlayersTurn + 1) % 2;
			//Update the graphical rep of the board
			updateBoard ();
			//And increment the number of moves
			numbMovesPlayed++;
		}
		//Return who the winner is
		return latestAIState.getWinner();
			//If it is >= 0 the game is over
			if (result >= 0) {
				//If 2 then a draw
				if (result == 2) {
					winlose.text = "You drew!";
				//If playerIndx then win
				} else if (result == playerIndx) {
					winlose.text = "You won!";
				//Otherwise loss
				} else {
					winlose.text = "You lost!";
				}
				//Pop up the end game menu
				EndGame.SetActive (true);
				//Game is over
				gamePlaying = false;
			}
			//Otherwise turn the AI thinking pop up off (and wait for the player to make a move)
		} else AIThinking.SetActive(false);
	}



# Unity Examples
* If you would like to view a sample Unity project it can be found at https://github.com/cring002/MonteExamples
# Getting Started
* Download this project
* Move Monte.dll and the Default Settings to a folder called 'Monte' in your Unity projects Assets directory 
* At the top of each file that uses Monte add 'using Monte;'
* Read the documentation about AIState and create your own
* Look at the sample games to see how the AI loop works
* Off you go!

# AIState
The AIState is really the heart of Monte as it is how Monte is able to learn about the game and play moves. However, all games are different and so I need you to implement an AIState (inheriting from mine) for your game. Check out the page for AIState to understand what this is about.

# Training Models
Training a model requires only two lines of code:

    Model model = new Model("DefaultSettings.xml");
    model.train(games_per_episode, episodes, () => new CustomAIState());

First you make an empty model, using the default settings and then you can train it. Training takes place over a number of episodes, and each episode has a number of games you place. A good starting point might to play 100 games per episode and to play 100 episodes. () => new CustomAIState() is an anonymous function which creates a new 'CustomAIState' (which, for your project would be an AIState relevant to your game).

# Instantiating AI Agents
Making an AI agent is easy. All you need is the settings file you want to use (or the raw settings if you don't want to use a file) and, if you are using an Agent that needs a model, a model file.
```C#
        Model model = new Model("A_Model.model");
        string settings = "DeafaultSettings.xml";
        
        RandomAgent random = new RandomAgent();
        ModelBasedAgent modelBased = new ModelBasedAgent(model);
        MCTSSimpleAgent simple1 = new MCTSSimpleAgent (500, 1.4, 64, 0.5);
        MCTSSimpleAgent simple2 = new MCTSSimpleAgent (settings);
        MCTSWithLearning learnt = new MCTSWithLearning(model, settings);
```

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
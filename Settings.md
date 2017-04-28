# Description
Settings control a variety of parameters both in training and for run time agents. To use you can simply copy the DefaultSettings.xml file and change the settings accordingly. 

# MCTSSettings
Governs various settings for all MCTS agents.
```XML
<MCTSSettings 
    NumberOfSimulations="1000" 
    ExploreWeight="1.45" 
    MaxRollout="64" 
    DrawScore="0.5">
</MCTSSettings>
```

| Type | Name|Description|
| ------------- |:-------------|:-------------|
| int|NumberOfSimulations|This controls the number of simulations an MCTS Agent will carry out. The higher the better the result but the longer it will take to run.|
|double|ExploreWeight|This is how much weight you wish to put on exploring new move over retesting moves you have already tried.|
|int|MaxRollout|During the rollout phase this puts a hard limit of the number of turns that can be take. It's recommend to set this to the average length of a max (or max length for games with a finite length).|
|double|DrawScore|This is how much value (where 1 = a win and 0 = a loss) you wish to place on a draw result.|

# PruningSettings
Handles pruning settings (for the MCTSWithPruning and MCTSWithSoftPruning agents).
```XML
<PruningSettings 
    PruneWorsePercent="0.33"
    StopAt="10"
    SoftPruneWeight="0.5">
</PruningSettings>
```
| Type | Name|Description|
| ------------- |:-------------|:-------------|
|double| PruneWorsePercent|The percentage of moves you wish to prune.|
|int| StopAt |Defines the number of children which are too small to prune |
|double| SoftPruneWeight |Accepts how much weight soft pruning is given in move selection.|
# Rollout Settings
Controls how often the Rollout choses the best move
```XML
<RolloutSettings
   Epsilon="0.2">
</RolloutSettings>
```
| Type | Name|Description|
| ------------- |:-------------|:-------------|
|double| Epsilon|The percentage chance the rollout just chooses the best move.|
# DeepLearning Settings
Controls the settings when learning. 
```XML	
<DeepLearningSettings 
    Alpha="0.01" 
    MaxForwardItters="64" 
    NumbHiddenLayers="3" 
    Normalisation="0.05" 
    ConfidenceThreshold="0.8"
    DrawScore="0.5">
</DeepLearningSettings>
```
| Type | Name|Description|
| ------------- |:-------------|:-------------|
|double|Alpha| Alpha is the learning rate. The smaller the learning rate the smaller the changes at each step which means it will train more slowly but also be less erratic.|
|int| MaxForwardItters|Mirroring 'MaxRollout'from MCTSSettings this is a hard limit of the number of turns played before a draw is decided. It's recommend to set this to the average length of a max (or max length for games with a finite length).|
|double|Normalisation||
|double|ConfidenceThreshold|When training moves are selected based on their score (a move with a score of 1 will be selected 100% of the time, a move with the score of 0.5 will be selected 50% of the time etc.). This is a threshold which imposes an upper bound on this confidence so that the search space is explored more.|
|double|DrawScore|This is how much value (where 1 = a win and 0 = a loss) you wish to place on a draw result.|

# Full Settings:
```XML
<?xml version="1.0" encoding="UTF-8"?>
<Settings>
	<MCTSSettings 
		Itterations="500" 
		ExploreWeight="1.45" 
		MaxRollout="64" 
		DrawScore="0.5">
	</MCTSSettings>

	<PruningSettings 
		PruneWorsePercent="0.33"
		SoftPruneWeight="0.25">	
	</PruningSettings>

	<RolloutSettings
		Epsilon="0.2">
	</RolloutSettings>
	
	<DeepLearningSettings 
		Alpha="0.01" 
		MaxForwardItters="64" 
		NumbHiddenLayers="3" 
		Normalisation="0.05" 
		ConfidenceThreshold="0.8"
		DrawScore="0.5">
	</DeepLearningSettings>
</Settings>

```
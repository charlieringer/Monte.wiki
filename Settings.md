# Description
Settings control a variety of parameters both in training and for run time agents. To use you can simply copy the DefaultSettings.xml file and change the settings accordingly. 

# MCTSSettings



<?xml version="1.0" encoding="UTF-8"?>
<Settings>
	<MCTSSettings 
		NumberOfSimulations="1000" 
		ExploreWeight="1.45" 
		MaxRollout="64" 
		DrawScore="0.5">
	</MCTSSettings>

	<PruningSettings 
		PruneWorsePercent="0.33">	
	</PruningSettings>
	
	<DeepLearningSettings 
		Alpha="0.01" 
		MaxForwardItters="64" 
		NumbHiddenLayers="3" 
		Normalisation="0.05" 
		ConfidenceThreshold="0.8"
		DrawScore="0.5">
	</DeepLearningSettings>
</Settings>

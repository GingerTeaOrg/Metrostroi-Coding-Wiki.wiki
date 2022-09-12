``lua/entities/``
The default folder for scripted entities. It's not specific to Metrostroi, but anything you make that is a scripted entity goes here.

``lua/metrostroi``
The main folder of Metrostroi. Your vehicle scripts reference other scripts in this folder. The bare script files found in here are really not something you should edit, unless you have grand plans of forking Metrostroi itself.

``lua/systems``
This is the folder for train system simulations. Metrostroi prefers to modularise its scripts, so that different trains that have components in common can use one and the same script interchangeably. Turbostroi also hooks into these files specifically I believe, to speed up their execution. (Citation needed)

``lua/skins``
This one is self-explanatory I think. It contains the scripts that add skin entries to the train spawner. If you implement skin support in your train script correctly, you can write a script that adds alternative liveries to your train and put them here.

``lua/maps``
This folder contains scripts correlating to Metrostroi maps. They add announcers, destination boards, etc. Unless you make a map, you don't need to learn what they are in detail.

``lua/metrostroi_data``
Contains prerecorded track data for maps, and translations. You will only need to touch this once you create translations for your train.

And these are all the vaguely relevant folders of Metrostroi!
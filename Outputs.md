Each of these bots produces an output in the form of JSON files, which are stored under the ```\Data-Storage\aamasters\AAMasters``` folder, sorted by bot.

## Topics

* [Sensors and Indicators Output](#sensors-and-indicators-output)
* [Trading Engine Output](#trading-engine-output)

## Sensors and Indicators Output

The route for writing bot's output is built as follows:

```Bot Name and version > the version of AACloud (an internal platform component) > the version of the data set > Output folder```

_e.g.:_

```
\AAOlivia.1.0\AACloud.1.1\Poloniex\dataSet.V1\Output
```

The format in which bots store their output is standardized. In an attempt to make data highly accessible, a tree-like folder structure is built following this pattern (which may slightly differ from bot to bot, depending on the specific data set):

```
Data Set Name > Process Name > Time Period > Year > Month > Day > Hour
```

_e.g.:_

```
\Candles\Multi-Period-Daily\01-min\2019\08\15
```

![Technical-Outputs](https://user-images.githubusercontent.com/13994516/63342762-979b9f00-c34c-11e9-8975-4735f0778d35.gif)

## Trading Engine Output

The trading engine is a particular case, as it stores data from multiple simulation and live-trading sessions, including sessions from different definitions and even workspaces.

To do this efficiently, the trading engine creates folders for storing the output and status reports of each session, naming each folder after the session ID, which is unique across definitions.

If for some reason you wish to change the name of an output folder for something easier to read, you may include the following snippet under the *Edit Session* option in the menu of the corresponding session:

```
"folderName":"YourName"
```

Your custom name will be displayed along with the session ID in the name of the folder, in the following format:

```
YourName - 3e139ae2-138c-42ac-99d6-e0cf9c7c6ee6
```

If you wish to know which ID corresponds to a certain session without defining a custom name, you may obtain it by clicking <kbd>Ctrl</kbd> + <kbd>.</kbd> while hovering the mouse pointer over the target session element.

![Session-ID](https://user-images.githubusercontent.com/13994516/67281472-c1e61600-f4cf-11e9-85dc-d81d7b2d014b.gif)

> **NOTE:** Replace <kbd>Ctrl</kbd> with <kbd>Command</kbd> in Mac systems.
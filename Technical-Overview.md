The Superalgos Desktop App is the client implementation of the Superalgos Platform—a larger system that will eventually include the implementation of a peer-top-peer network hosting a Collective Trading Intelligence.

The App is built out of several components. The main three components are: [AAWeb](https://github.com/Superalgos/AAWeb), [CanvasApp](https://github.com/Superalgos/CanvasApp), and [CloneExecutor](https://github.com/Superalgos/CloneExecutor).

These Node.js components provide the infrastructure required to run different kinds of algorithms or bots:

* **Sensors**: extract raw trades data from exchanges and store it in a standardized format in the form of a JSON file.

* **Indicators**: process the output of sensors and other indicators to produce more elaborate data sets.

* **Plotters**: create visual representations of data sets to render the information in a human-friendly manner, most likely over the charts.

* **Trading Engine**: read a Superalgos Protocol file containing the details of trading strategies and interact with the Superalgos Desktop App to run them as simulations (using a simulation plotter) or to trade live.
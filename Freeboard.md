### General info
This Freeboard implementation relies on a **conf** file with CherryPy webserver IP and port.

### Execution
When launched, the Freeboard script should:
* Create a `conf` variable which contains local _static_ directories of the Freeboard for the CherryPy webserver.
* Start a CherryPy webserver where **Index()** is mounted on `/` and **SaveDashboard()** is mounted on `/savedashboard`.

### Classes
#### Index()
It returns the main **index.htlm** script of the Freeboard.
#### SaveDashboard()
Save the **dashboard.json** file into the **dashboard** directory.

### Utilisation
This Freeboard implementation can be used like the one from the [freeboard.io website](https://freeboard.io) with the difference that it runs on your device. It is possible to add ThingSpeak channels as sources and add graphs and gauges as usual.


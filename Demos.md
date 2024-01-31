# Demos

## Demo 1 - Connect AGL ECU to the Truck Data and Custom Commands​

## Demo 2 - Display Truck Data on Dashboard GUI

1. Open a terminal (terminal 1) and run the following script

```
$ cd src
$ python3 j1939_to_viss.py
```

Wait until the script finish setting up, i.e., the following message is
displayed: `Configuration done... ready to handle CAN messages!`

2. Open another terminal (terminal 2) and send the CAN dump (log) file
using:

```
$ canplayer -I candump-2023-08-26_131227.log
```

You can see on terminal 1 that the script is handling the incoming CAN
messages and it's decoding them and printing the different components of
each received PGN.

## Demo 3 – MITRE ATT&CK: Port knocking [1]​


 





[1] https://resources.infosecinstitute.com/topics/mitre-attck/mitre-attck-port-knocking/​
# Demos

## Demo 1 - Connect AGL ECU to the Truck Data and Custom Commands​

![demo1_connect](https://github.com/roemvaar/AGL_testbench/assets/20572328/6d2f65ad-9956-4dd2-b08f-6c3028c19067)

## Demo 2 - Display Truck Data on Dashboard GUI

![demo2_truck_data](https://github.com/roemvaar/AGL_testbench/assets/20572328/5fcf7cd7-8fb8-4085-beb9-9a7ad6cab446)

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

![demo3_port_knocking](https://github.com/roemvaar/AGL_testbench/assets/20572328/50904a56-ed39-44c8-92d9-9c06f47f828e)
 

[1] https://resources.infosecinstitute.com/topics/mitre-attck/mitre-attck-port-knocking/​
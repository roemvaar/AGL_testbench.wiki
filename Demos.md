# Demos

## Demo 1 - Connect AGL ECU to the Truck Data and Custom Commands​

![demo1_connect](https://github.com/roemvaar/AGL_testbench/assets/20572328/6d2f65ad-9956-4dd2-b08f-6c3028c19067)

1. Connect to the AGL testbench using SSH

2. Open a terminal (terminal 1) and run the candump tool

```
$ candump can1
```

3. Open another terminal (terminal 2) and send the CAN dump (log) file
using

```
$ canplayer -I candump-2023-08-26_131227.log
```

## Demo 2 - Display Truck Data on Dashboard GUI

![demo2_truck_data](https://github.com/roemvaar/AGL_testbench/assets/20572328/5fcf7cd7-8fb8-4085-beb9-9a7ad6cab446)

1. Connect to the AGL testbench using SSH

2. Open a terminal (terminal 1) and run the J1939 to Vehicle Signals
script

```
$ cd src
$ python3 j1939_to_viss.py
```

3. Open another terminal (terminal 2) and send the CAN dump (log) file
using

```
$ canplayer -I candump-2023-08-26_131227.log
```

Wait until the script finish setting up, i.e., the following message is
displayed: `Configuration done... ready to handle CAN messages!`

3. Open another terminal (terminal 2) and send the CAN dump (log) file
using

```
$ canplayer -I candump-2023-08-26_131227.log
```

You can see on terminal 1 that the script is handling the incoming CAN
messages and it's decoding them and printing the different components of
each received PGN.

## Demo 3 – MITRE ATT&CK: Port knocking [1]​

![demo3_port_knocking](https://github.com/roemvaar/AGL_testbench/assets/20572328/50904a56-ed39-44c8-92d9-9c06f47f828e)

1. Connect to the AGL testbench using SSH

2. Open a terminal (terminal 1) and run the port knocking RX script

```
$ cd src
$ python3 port_knocking.py
```

3. Use the port knocking script to send the correct sequence

```
$ ./tx_port_knocking
```

See how the port knocking receiving terminal don't react to the initial
`setValue` command until the correct sequence is received, and after this
the value on the dashboard is updated correctly.

[1] https://resources.infosecinstitute.com/topics/mitre-attck/mitre-attck-port-knocking/​
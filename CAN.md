# CAN

## vcan

If you get the following error `Bind: no such device`,
is caused when the CAN device is not setup, in order to solve
this use the following commands.

```
$ sudo modprobe vcan
$ sudo ip link add dev vcan0 type vcan
$ sudo ip link set up vcan0
```

[Reference](https://stackoverflow.com/questions/21022749/how-to-create-virtual-can-port-on-linux-c)

```
sudo ip -details link show can0
```

## Replay CAN truck data

Terminal 1:

```
$ candump can1
```

Terminal 2:

```
$ canplayer -I <candump>.log
```

If the candump is from another can bus, you can
specify it to be the necessary bus with `can1=can0`, e.g,:

```
$ canplayer -I <candump>.log can1=can0
```

## CAN / J1939

* https://www.csselectronics.com/pages/dbc-editor-can-bus-database

* Some scripts need a J1939 dbc on the `j1939` directory.
This dbc file can't be hosted on GitHub because of licensing.


# Tutorials

## CAN (vcan) Network Setup

If you get the following error `Bind: no such device`,
is caused when the CAN device is not setup, in order to solve
this use the following commands.

```
$ sudo modprobe vcan
$ sudo ip link add dev vcan0 type vcan
$ sudo ip link set up vcan0
```

[Reference](https://stackoverflow.com/questions/21022749/how-to-create-virtual-can-port-on-linux-c)

## Basic connection - TX and RX

### Build

```
$ gcc can_transmit.c -o can_tx
$ gcc can_receive.c -o can_rx
```

### Run

Terminal 1:

```
$ ./can_rx
```

Terminal 2:

```
$ ./can_tx
```

### CAN Dump

```
$ candump vcan0
```

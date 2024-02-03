# AGL_testbench

## Motivation

* Testbed for quantitative evaluation of research​

* Safe environment to try cyber attacks​

* Real-world example as connectable to J1939 in trucks​

* Standardized testbed sharable with the research and industry community

## Build

```
$ gcc can_transmit.c -o can_tx
$ gcc can_receive.c -o can_rx
```

## Run

Terminal 1:

```
$ ./can_rx
```

Terminal 2:

```
$ ./can_tx
```

## CAN Dump

```
$ candump vcan0
```


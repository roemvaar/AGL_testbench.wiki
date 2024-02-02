There are three ways to connect to the target.

> **_NOTE:_** Keep in mind that the first two options are used for
development or demos that don't use the physical CAN bus.

## SSH

```
ssh root@<ip_address>
```

Ask in the lab for the IP address of the RPi4.

## VSCode

> **_NOTE:_** This is the preferred connection method for development.

For detail instructions, check the official [documentation](https://code.visualstudio.com/docs/remote/ssh).

## Kvaser

Equipment needed:

* 2x Kvaser USB to CAN adapters
* CAN bus terminal

Steps:

1. Plug one of the Kvaser adapters to the computer and the CAN bus terminal.
Use `dmesg | tail` to check if the computer detected the adapter correctly.

2. Setup `can0` network on the computer. Check if `can0` is setup using `ifconfig`, if you don't see the network, then do the following:

```
$ sudo modprobe can
$ sudo ip link set can0 type can bitrate 250000
$ sudo ip link set up can0
```

3. Plug the other Kvaser adapter to the RPi4 and the CAN bus terminal. The RPi4
should automatically setup the `can0` network after the Kvaser is plugged in,
if that's not the case follow the same instructions on step 3 on the RPi4
terminal.

4. Send CAN messages from the computer and make sure that you received it on the RPi4.

Computer terminal:

```
$ cansend can0 12345678#1234567812345678
```

RPi4 terminal (use SSH to connect to the Pi):

```
$ candump can0
```

You should see the incoming message on the RPi4 terminal. More info can be
found [here](https://elinux.org/Bringing_CAN_interface_up).

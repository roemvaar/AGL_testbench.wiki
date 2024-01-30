# CAN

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


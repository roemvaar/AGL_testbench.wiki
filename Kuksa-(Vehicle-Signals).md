# Automotive Grade Linux Demo

## Kuksa Client - Connect on CLI on RPi4

```
$ kuksa_viss_client
$ printTokenDir
$ getMetaData Vehicle.Speed
$ authorize /usr/lib/python3.10/site-packages/kuksa_certificates/jwt/super-admin.json.token
$ setValue Vehicle.Speed 11
$ getValue Vehicle.Speed
```
## Vehicle Signal Specification - standardized way to describe automotive data 

In order to find the Kuksa variables you want to modify, look for it on COVESA's
[vehicle_signal_specification](https://github.com/COVESA/vehicle_signal_specification/tree/master/spec) repo.


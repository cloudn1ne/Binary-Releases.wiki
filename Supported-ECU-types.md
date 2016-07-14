### Supported ECU types

Any KLINE/CAN T4e ECU - thats about MY06-07 should work fine - as long as it has the stock Lotus calibration. As those older T4es do OBD only via KLINE (and the Arduino + CAN Shield cant do that) functionality is a bit limited, however dumping, flashing (soon) and Datalogger should work fine.

Later MY07+ CAN only T4e ECUs are locked down and they first need a reflash to re-enable the free read/write functions again. However the OBD based features and the Datalogger should work fine even if its is not unlocked.



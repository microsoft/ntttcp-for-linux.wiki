```
                       main.h
                         |
    ----------------------------------------
    |                    |                 |
parameter.h    throughputmanagement.h      |
    |                    |                 |
    |              endpointsync.h          |
    |                    |                 |
    |              tcpstream.h         udpstream.h
    |                    |                 |     
    |             --------------------------
    |             |                        |
    |-----------util.h              multithreading.h
                  |                        |
               ntttcp.h                    |
                  |                        |
                  -----------------------  |
                  |                     |  |
               const.h                logger.h
```
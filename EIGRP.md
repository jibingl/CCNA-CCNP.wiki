# Enhanced Interior Gateway Routing Protocol

This is a simplified formula to calculate the metric of a path/route to a destination network.
```
                  10 ^ 7      Total Delay
Metric =  ( --------------- + ----------- ) x 256
            Least Bandwidth       10
```

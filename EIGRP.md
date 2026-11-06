# Enhanced Interior Gateway Routing Protocol

This is a simplified formula to calculate the metric/cost of a path/route to a destination network.
```
                  10 ^ 7      Total Delay
Metric =  ( --------------- + ----------- ) x 256
            Least Bandwidth       10
```

FD calculation
```
Feasible Distance (FD) = Neighbor's Reported Distance (RD) + Cost of local link to Neighbor
                              (Neighbor's Metric)                    (Own Metric)
```
> RD also known as Advertised Distance (AD).
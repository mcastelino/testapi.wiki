# Impact of system load

To assess the impact of system load we can trigger a system load using /load and assess its impact on the responsiveness

```
root@lat01:~# kubectl get svc
NAME                  TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)             AGE
branch                ClusterIP   10.103.219.189   <none>        8888/TCP,8887/TCP   6m33s
kubernetes            ClusterIP   10.96.0.1        <none>        443/TCP             4h49m
leaf                  ClusterIP   10.100.33.127    <none>        8888/TCP,8887/TCP   6m33s
prometheus-operated   ClusterIP   None             <none>        9090/TCP            4h46m
root                  ClusterIP   10.102.142.16    <none>        8888/TCP,8887/TCP   6m33s
testapi-prom          ClusterIP   10.108.229.52    <none>        9090/TCP            4h46m
zipkin                ClusterIP   10.105.60.138    <none>        9411/TCP            4h46m
```

# http forwarding

# Baseline no system load
**We see the 99% at 1.9 ms with a max variability of .4ms.**
```
  10% in 0.0015 secs
  99% in 0.0019 secs
```

```
root@lat01:~# hey -c 1 -z 10s http://10.102.142.16:8888/; curl 10.102.142.16:8888/load; hey -c 1 -z 10s http://10.102.142.16:8888/; curl 10.102.142.16:8888/load-status
```

```
Summary:
  Total:        10.0021 secs
  Slowest:      0.0563 secs
  Fastest:      0.0013 secs
  Average:      0.0017 secs
  Requests/sec: 601.9717

  Total data:   240840 bytes
  Size/request: 40 bytes

Response time histogram:
  0.001 [1]     |
  0.007 [6019]  |■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
  0.012 [0]     |
  0.018 [0]     |
  0.023 [0]     |
  0.029 [0]     |
  0.034 [0]     |
  0.040 [0]     |
  0.045 [0]     |
  0.051 [0]     |
  0.056 [1]     |


Latency distribution:
  10% in 0.0015 secs
  25% in 0.0016 secs
  50% in 0.0016 secs
  75% in 0.0017 secs
  90% in 0.0018 secs
  95% in 0.0018 secs
  99% in 0.0019 secs

Details (average, fastest, slowest):
  DNS+dialup:   0.0000 secs, 0.0013 secs, 0.0563 secs
  DNS-lookup:   0.0000 secs, 0.0000 secs, 0.0000 secs
  req write:    0.0000 secs, 0.0000 secs, 0.0011 secs
  resp wait:    0.0015 secs, 0.0012 secs, 0.0562 secs
  resp read:    0.0001 secs, 0.0000 secs, 0.0002 secs

Status code distribution:
  [200] 6021 responses
```

## With system load

**We see the 99% at 3.8ms (vs 1.9 ms) with a max variability of 2.8ms (vs .4ms)**

```
  10% in 0.0010 secs
  99% in 0.0038 secs
```


```
hello:root:/load:hello:branch:/load:hello:leaf:/load
Summary:
  Total:        10.0013 secs
  Slowest:      0.1022 secs
  Fastest:      0.0008 secs
  Average:      0.0013 secs
  Requests/sec: 777.2991

  Total data:   310960 bytes
  Size/request: 40 bytes

Response time histogram:
  0.001 [1]     |
  0.011 [7769]  |■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
  0.021 [2]     |
  0.031 [0]     |
  0.041 [0]     |
  0.051 [0]     |
  0.062 [0]     |
  0.072 [0]     |
  0.082 [0]     |
  0.092 [0]     |
  0.102 [2]     |


Latency distribution:
  10% in 0.0010 secs
  25% in 0.0010 secs
  50% in 0.0011 secs
  75% in 0.0011 secs
  90% in 0.0013 secs
  95% in 0.0030 secs
  99% in 0.0038 secs

Details (average, fastest, slowest):
  DNS+dialup:   0.0000 secs, 0.0008 secs, 0.1022 secs
  DNS-lookup:   0.0000 secs, 0.0000 secs, 0.0000 secs
  req write:    0.0000 secs, 0.0000 secs, 0.0008 secs
  resp wait:    0.0012 secs, 0.0007 secs, 0.1021 secs
  resp read:    0.0001 secs, 0.0000 secs, 0.0002 secs

Status code distribution:
  [200] 7774 responses
```

# Scheduler

We see the 99% rise from 35ms to 135ms and the range rise from 3.2ms to 103.4ms.

```
  10% in 0.0321 secs
  99% in 0.0353 secs
```
vs
```
  10% in 0.0317 secs
  99% in 0.1351 secs
```


```
root@lat01:~# hey -c 1 -z 10s http://10.102.142.16:8888/busywork; curl 10.102.142.16:8888/load; hey -c 1 -z 10s http://10.102.142.16:8888/busywork; curl 10.102.142.16:8888/load-status

Summary:
  Total:        10.0283 secs
  Slowest:      0.0555 secs
  Fastest:      0.0319 secs
  Average:      0.0323 secs
  Requests/sec: 30.9125

  Total data:   19840 bytes
  Size/request: 64 bytes

Response time histogram:
  0.032 [1]     |
  0.034 [306]   |■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
  0.037 [2]     |
  0.039 [0]     |
  0.041 [0]     |
  0.044 [0]     |
  0.046 [0]     |
  0.048 [0]     |
  0.051 [0]     |
  0.053 [0]     |
  0.055 [1]     |


Latency distribution:
  10% in 0.0321 secs
  25% in 0.0322 secs
  50% in 0.0322 secs
  75% in 0.0323 secs
  90% in 0.0324 secs
  95% in 0.0325 secs
  99% in 0.0353 secs

Details (average, fastest, slowest):
  DNS+dialup:   0.0000 secs, 0.0319 secs, 0.0555 secs
  DNS-lookup:   0.0000 secs, 0.0000 secs, 0.0000 secs
  req write:    0.0000 secs, 0.0000 secs, 0.0001 secs
  resp wait:    0.0322 secs, 0.0318 secs, 0.0553 secs
  resp read:    0.0001 secs, 0.0000 secs, 0.0002 secs

Status code distribution:
  [200] 310 responses



hello:root:/load:hello:branch:/load:hello:leaf:/load
Summary:
  Total:        10.0304 secs
  Slowest:      0.2563 secs
  Fastest:      0.0313 secs
  Average:      0.0356 secs
  Requests/sec: 28.1146

  Total data:   18048 bytes
  Size/request: 64 bytes

Response time histogram:
  0.031 [1]     |
  0.054 [276]   |■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
  0.076 [1]     |
  0.099 [0]     |
  0.121 [0]     |
  0.144 [3]     |
  0.166 [0]     |
  0.189 [0]     |
  0.211 [0]     |
  0.234 [0]     |
  0.256 [1]     |


Latency distribution:
  10% in 0.0317 secs
  25% in 0.0318 secs
  50% in 0.0325 secs
  75% in 0.0344 secs
  90% in 0.0367 secs
  95% in 0.0431 secs
  99% in 0.1351 secs

Details (average, fastest, slowest):
  DNS+dialup:   0.0000 secs, 0.0313 secs, 0.2563 secs
  DNS-lookup:   0.0000 secs, 0.0000 secs, 0.0000 secs
  req write:    0.0000 secs, 0.0000 secs, 0.0001 secs
  resp wait:    0.0354 secs, 0.0311 secs, 0.2561 secs
  resp read:    0.0001 secs, 0.0000 secs, 0.0001 secs

Status code distribution:
  [200] 282 responses
```

# Prime Computation
This shows the 99% increase from 20.4ms to 185.3ms and the range increase significantly as well. The 10% numbers see some increase in performance (which needs to be investigated).

```
  10% in 0.0171 secs
  99% in 0.0204 secs
```
vs
```
  10% in 0.0116 secs
  99% in 0.1853 secs
```




```
root@lat01:~# hey -c 1 -z 10s http://10.102.142.16:8888/prime; curl 10.102.142.16:8888/load; hey -c 1 -z 10s http://10.102.142.16:8888/prime; curl 10.102.142.16:8888/load-status

Summary:
  Total:        10.0105 secs
  Slowest:      0.0631 secs
  Fastest:      0.0154 secs
  Average:      0.0183 secs
  Requests/sec: 54.5427

  Total data:   30030 bytes
  Size/request: 55 bytes

Response time histogram:
  0.015 [1]     |
  0.020 [538]   |■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
  0.025 [6]     |
  0.030 [0]     |
  0.034 [0]     |
  0.039 [0]     |
  0.044 [0]     |
  0.049 [0]     |
  0.054 [0]     |
  0.058 [0]     |
  0.063 [1]     |


Latency distribution:
  10% in 0.0171 secs
  25% in 0.0177 secs
  50% in 0.0183 secs
  75% in 0.0187 secs
  90% in 0.0193 secs
  95% in 0.0195 secs
  99% in 0.0204 secs

Details (average, fastest, slowest):
  DNS+dialup:   0.0000 secs, 0.0154 secs, 0.0631 secs
  DNS-lookup:   0.0000 secs, 0.0000 secs, 0.0000 secs
  req write:    0.0000 secs, 0.0000 secs, 0.0002 secs
  resp wait:    0.0182 secs, 0.0153 secs, 0.0619 secs
  resp read:    0.0001 secs, 0.0000 secs, 0.0002 secs

Status code distribution:
  [200] 546 responses



hello:root:/load:hello:branch:/load:hello:leaf:/load
Summary:
  Total:        10.1279 secs
  Slowest:      0.2731 secs
  Fastest:      0.0105 secs
  Average:      0.0207 secs
  Requests/sec: 48.2824

  Total data:   26895 bytes
  Size/request: 55 bytes

Response time histogram:
  0.010 [1]     |
  0.037 [453]   |■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
  0.063 [3]     |
  0.089 [8]     |■
  0.116 [9]     |■
  0.142 [7]     |■
  0.168 [2]     |
  0.194 [3]     |
  0.221 [2]     |
  0.247 [0]     |
  0.273 [1]     |


Latency distribution:
  10% in 0.0116 secs
  25% in 0.0119 secs
  50% in 0.0125 secs
  75% in 0.0142 secs
  90% in 0.0174 secs
  95% in 0.0973 secs
  99% in 0.1853 secs

Details (average, fastest, slowest):
  DNS+dialup:   0.0000 secs, 0.0105 secs, 0.2731 secs
  DNS-lookup:   0.0000 secs, 0.0000 secs, 0.0000 secs
  req write:    0.0000 secs, 0.0000 secs, 0.0001 secs
  resp wait:    0.0206 secs, 0.0104 secs, 0.2729 secs
  resp read:    0.0001 secs, 0.0000 secs, 0.0002 secs

Status code distribution:
  [200] 489 responses

```
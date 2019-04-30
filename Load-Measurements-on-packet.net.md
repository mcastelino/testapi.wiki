```
root@lat01:~# kubectl get svc
NAME                  TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)             AGE
branch                ClusterIP   10.103.169.67   <none>        8888/TCP,8887/TCP   66m
kubernetes            ClusterIP   10.96.0.1       <none>        443/TCP             69m
leaf                  ClusterIP   10.102.33.251   <none>        8888/TCP,8887/TCP   66m
prometheus-operated   ClusterIP   None            <none>        9090/TCP            67m
root                  ClusterIP   10.107.118.13   <none>        8888/TCP,8887/TCP   66m
testapi-prom          ClusterIP   10.108.229.52   <none>        9090/TCP            67m
zipkin                ClusterIP   10.105.60.138   <none>        9411/TCP            67m
```

# Scheduler baseline

There is only 0.5ms difference between the 10% and 99% on a best case of 3 x 10 ms + HTTP Overhead (1.9 ms), i.e. 31.9ms.

```
  10% in 0.0321 secs
  99% in 0.0326 secs
```


```
root@lat01:~# hey -c 1 -z 10s http://10.107.118.13:8888/busywork

Summary:
  Total:        10.0321 secs
  Slowest:      0.0340 secs
  Fastest:      0.0319 secs
  Average:      0.0322 secs
  Requests/sec: 31.0006

  Total data:   19904 bytes
  Size/request: 64 bytes

Response time histogram:
  0.032 [1]     |
  0.032 [41]    |■■■■■■■
  0.032 [219]   |■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
  0.033 [46]    |■■■■■■■■
  0.033 [2]     |
  0.033 [0]     |
  0.033 [0]     |
  0.033 [0]     |
  0.034 [1]     |
  0.034 [0]     |
  0.034 [1]     |


Latency distribution:
  10% in 0.0321 secs
  25% in 0.0322 secs
  50% in 0.0322 secs
  75% in 0.0323 secs
  90% in 0.0324 secs
  95% in 0.0324 secs
  99% in 0.0326 secs

Details (average, fastest, slowest):
  DNS+dialup:   0.0000 secs, 0.0319 secs, 0.0340 secs
  DNS-lookup:   0.0000 secs, 0.0000 secs, 0.0000 secs
  req write:    0.0000 secs, 0.0000 secs, 0.0001 secs
  resp wait:    0.0321 secs, 0.0318 secs, 0.0339 secs
  resp read:    0.0001 secs, 0.0000 secs, 0.0002 secs

Status code distribution:
  [200] 311 responses
```

# Prime Computation Workload

Here there is a difference of 3.5ms between the 10th and 99th percentile. The best case being 3 * 5 + 1.9 which is 16.9ms. However this could be the difference in the prime computation itself.

```
  10% in 0.0170 secs
  99% in 0.0205 secs
```


```
root@lat01:~# hey -c 1 -z 10s http://10.107.118.13:8888/prime

Summary:
  Total:        10.0058 secs
  Slowest:      0.0906 secs
  Fastest:      0.0153 secs
  Average:      0.0184 secs
  Requests/sec: 54.3686

  Total data:   29920 bytes
  Size/request: 55 bytes

Response time histogram:
  0.015 [1]     |
  0.023 [540]   |■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
  0.030 [1]     |
  0.038 [0]     |
  0.045 [0]     |
  0.053 [0]     |
  0.061 [0]     |
  0.068 [0]     |
  0.076 [0]     |
  0.083 [0]     |
  0.091 [2]     |


Latency distribution:
  10% in 0.0170 secs
  25% in 0.0176 secs
  50% in 0.0181 secs
  75% in 0.0188 secs
  90% in 0.0192 secs
  95% in 0.0194 secs
  99% in 0.0205 secs

Details (average, fastest, slowest):
  DNS+dialup:   0.0000 secs, 0.0153 secs, 0.0906 secs
  DNS-lookup:   0.0000 secs, 0.0000 secs, 0.0000 secs
  req write:    0.0000 secs, 0.0000 secs, 0.0001 secs
  resp wait:    0.0183 secs, 0.0152 secs, 0.0905 secs
  resp read:    0.0001 secs, 0.0000 secs, 0.0001 secs

Status code distribution:
  [200] 544 responses
```
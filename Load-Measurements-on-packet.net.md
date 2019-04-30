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
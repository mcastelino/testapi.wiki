# Test Setup

We setup a 4 node cluster of https://www.packet.com/cloud/servers/c1-xlarge/ 

```
PROC2 x Intel E5-2640 v3RAM128GB
DISK2 x 120GB SSD
DISK1 x 2.4TB NVMENIC2 x 10Gbps Bonded Ports
```

```
root@lat01:~# lscpu
Architecture:        x86_64
CPU op-mode(s):      32-bit, 64-bit
Byte Order:          Little Endian
CPU(s):              32
On-line CPU(s) list: 0-31
Thread(s) per core:  2
Core(s) per socket:  8
Socket(s):           2
NUMA node(s):        2
Vendor ID:           GenuineIntel
CPU family:          6
Model:               63
Model name:          Intel(R) Xeon(R) CPU E5-2640 v3 @ 2.60GHz
Stepping:            2
CPU MHz:             2190.144
CPU max MHz:         3400.0000
CPU min MHz:         1200.0000
BogoMIPS:            5200.28
Virtualization:      VT-x
L1d cache:           32K
L1i cache:           32K
L2 cache:            256K
L3 cache:            20480K
NUMA node0 CPU(s):   0-7,16-23
NUMA node1 CPU(s):   8-15,24-31
Flags:               fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx pdpe1gb rdtscp lm constant_tsc arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc cpuid aperfmperf pni pclmulqdq dtes64 monitor ds_cpl vmx smx est tm2 ssse3 sdbg fma cx16 xtpr pdcm pcid dca sse4_1 sse4_2 x2apic movbe popcnt aes xsave avx f16c rdrand lahf_lm abm cpuid_fault epb invpcid_single pti intel_ppin tpr_shadow vnmi flexpriority ept vpid fsgsbase tsc_adjust bmi1 avx2 smep bmi2 erms invpcid cqm xsaveopt cqm_llc cqm_occup_llc dtherm ida arat pln pts
```



# Network baseline


Cost of hopping across the cluster.

```
root@lat01:~# kubectl get nodes -o wide
NAME    STATUS   ROLES    AGE   VERSION   INTERNAL-IP     EXTERNAL-IP   OS-IMAGE           KERNEL-VERSION      CONTAINER-RUNTIME
lat01   Ready    master   24m   v1.14.1   147.75.88.133   <none>        Ubuntu 18.04 LTS   4.15.0-20-generic   containerd://1.2.4
lat02   Ready    <none>   22m   v1.14.1   147.75.201.83   <none>        Ubuntu 18.04 LTS   4.15.0-20-generic   containerd://1.2.4
lat03   Ready    <none>   22m   v1.14.1   147.75.201.53   <none>        Ubuntu 18.04 LTS   4.15.0-20-generic   containerd://1.2.4
lat04   Ready    <none>   22m   v1.14.1   147.75.201.51   <none>        Ubuntu 18.04 LTS   4.15.0-20-generic   containerd://1.2.4
root@lat01:~# mtr 147.75.201.83
root@lat01:~# mtr 147.75.201.83^C
root@lat01:~# man mtr
root@lat01:~# mtr -r 147.75.201.83
Start: 2019-04-30T17:43:52+0000
HOST: lat01                       Loss%   Snt   Last   Avg  Best  Wrst StDev
  1.|-- 147.75.88.132              0.0%    10   13.0  28.6   8.0  73.2  19.6
  2.|-- lat02                      0.0%    10    0.2   0.2   0.1   0.2   0.0
root@lat01:~# mtr -r 147.75.201.53
Start: 2019-04-30T17:44:27+0000
HOST: lat01                       Loss%   Snt   Last   Avg  Best  Wrst StDev
  1.|-- 147.75.88.132              0.0%    10   34.0  58.5   2.3 430.4 130.9
  2.|-- lat03                      0.0%    10    0.2   0.2   0.1   0.2   0.0
root@lat01:~# mtr -r 147.75.201.51
Start: 2019-04-30T17:44:49+0000
HOST: lat01                       Loss%   Snt   Last   Avg  Best  Wrst StDev
  1.|-- 147.75.88.132              0.0%    10   53.2  89.3  20.4 333.8 116.1
  2.|-- lat04                      0.0%    10    0.2   0.2   0.2   0.3   0.0

```


# Single Node Kubernetes (i.e. localhost) with iptables

Localhost the same type of node. Establishes the application level processing costs. 

```
root@lat01:~# kubectl get po -o wide
NAME                     READY   STATUS    RESTARTS   AGE     IP            NODE    NOMINATED NODE   READINESS GATES
branch-97fb69f87-2hfvt   1/1     Running   0          24s     10.244.0.8    lat01   <none>           <none>
leaf-d5db79cc9-tvpqq     1/1     Running   0          24s     10.244.0.9    lat01   <none>           <none>
root-78fcd95657-7mhqf    1/1     Running   0          24s     10.244.0.10   lat01   <none>           <none>
zipkin                   1/1     Running   0          2m18s   10.244.0.6    lat01   <none>           <none>
root@lat01:~# kubectl get svc
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)             AGE
branch       ClusterIP   10.111.207.72   <none>        8888/TCP,8887/TCP   28s
kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP             4m3s
leaf         ClusterIP   10.110.97.99    <none>        8888/TCP,8887/TCP   28s
root         ClusterIP   10.109.192.55   <none>        8888/TCP,8887/TCP   28s
zipkin       ClusterIP   10.101.160.4    <none>        9411/TCP            2m22s
root@lat01:~# hey -c 1 -z 10s http://10.110.97.99:8888

Summary:
  Total:        10.0005 secs
  Slowest:      0.0268 secs
  Fastest:      0.0002 secs
  Average:      0.0003 secs
  Requests/sec: 3063.3502

  Total data:   367620 bytes
  Size/request: 12 bytes

Response time histogram:
  0.000 [1]     |
  0.003 [30633] |■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
  0.006 [0]     |
  0.008 [0]     |
  0.011 [0]     |
  0.013 [0]     |
  0.016 [0]     |
  0.019 [0]     |
  0.021 [0]     |
  0.024 [0]     |
  0.027 [1]     |


Latency distribution:
  10% in 0.0003 secs
  25% in 0.0003 secs
  50% in 0.0003 secs
  75% in 0.0003 secs
  90% in 0.0004 secs
  95% in 0.0004 secs
  99% in 0.0004 secs

Details (average, fastest, slowest):
  DNS+dialup:   0.0000 secs, 0.0002 secs, 0.0268 secs
  DNS-lookup:   0.0000 secs, 0.0000 secs, 0.0000 secs
  req write:    0.0000 secs, 0.0000 secs, 0.0005 secs
  resp wait:    0.0002 secs, 0.0001 secs, 0.0267 secs
  resp read:    0.0001 secs, 0.0000 secs, 0.0024 secs

Status code distribution:
  [200] 30635 responses



root@lat01:~# hey -c 1 -z 10s http://10.111.207.72:8888

Summary:
  Total:        10.0009 secs
  Slowest:      0.0845 secs
  Fastest:      0.0006 secs
  Average:      0.0008 secs
  Requests/sec: 1311.1805

  Total data:   354051 bytes
  Size/request: 27 bytes

Response time histogram:
  0.001 [1]     |
  0.009 [13111] |■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
  0.017 [0]     |
  0.026 [0]     |
  0.034 [0]     |
  0.043 [0]     |
  0.051 [0]     |
  0.059 [0]     |
  0.068 [0]     |
  0.076 [0]     |
  0.085 [1]     |


Latency distribution:
  10% in 0.0007 secs
  25% in 0.0007 secs
  50% in 0.0008 secs
  75% in 0.0008 secs
  90% in 0.0008 secs
  95% in 0.0008 secs
  99% in 0.0009 secs

Details (average, fastest, slowest):
  DNS+dialup:   0.0000 secs, 0.0006 secs, 0.0845 secs
  DNS-lookup:   0.0000 secs, 0.0000 secs, 0.0000 secs
  req write:    0.0000 secs, 0.0000 secs, 0.0011 secs
  resp wait:    0.0006 secs, 0.0005 secs, 0.0844 secs
  resp read:    0.0001 secs, 0.0000 secs, 0.0002 secs

Status code distribution:
  [200] 13113 responses



root@lat01:~# hey -c 1 -z 10s http://10.109.192.55:8888

Summary:
  Total:        10.0021 secs
  Slowest:      5.0049 secs
  Fastest:      0.0010 secs
  Average:      0.0024 secs
  Requests/sec: 413.1123

  Total data:   165280 bytes
  Size/request: 40 bytes

Response time histogram:
  0.001 [1]     |
  0.501 [4130]  |■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
  1.002 [0]     |
  1.502 [0]     |
  2.003 [0]     |
  2.503 [0]     |
  3.003 [0]     |
  3.504 [0]     |
  4.004 [0]     |
  4.505 [0]     |
  5.005 [1]     |


Latency distribution:
  10% in 0.0011 secs
  25% in 0.0011 secs
  50% in 0.0012 secs
  75% in 0.0012 secs
  90% in 0.0013 secs
  95% in 0.0013 secs
  99% in 0.0013 secs

Details (average, fastest, slowest):
  DNS+dialup:   0.0000 secs, 0.0010 secs, 5.0049 secs
  DNS-lookup:   0.0000 secs, 0.0000 secs, 0.0000 secs
  req write:    0.0000 secs, 0.0000 secs, 0.0002 secs
  resp wait:    0.0023 secs, 0.0009 secs, 5.0037 secs
  resp read:    0.0001 secs, 0.0000 secs, 0.0002 secs

Status code distribution:
  [200] 4132 responses

```

# Cluster Baseline

The processes running across the cluster standalone. i.e. no iptable rules. Just normal packet routing.

```
root@lat01:~# hey -c 1 -z 10s http://10.88.102.7:8888

Summary:
  Total:        10.0025 secs
  Slowest:      0.0045 secs
  Fastest:      0.0013 secs
  Average:      0.0015 secs
  Requests/sec: 657.6377

  Total data:   282854 bytes
  Size/request: 43 bytes

Response time histogram:
  0.001 [1]     |
  0.002 [5765]  |■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
  0.002 [808]   |■■■■■■
  0.002 [0]     |
  0.003 [1]     |
  0.003 [0]     |
  0.003 [0]     |
  0.004 [0]     |
  0.004 [1]     |
  0.004 [0]     |
  0.005 [2]     |


Latency distribution:
  10% in 0.0014 secs
  25% in 0.0015 secs
  50% in 0.0015 secs
  75% in 0.0016 secs
  90% in 0.0016 secs
  95% in 0.0016 secs
  99% in 0.0016 secs

Details (average, fastest, slowest):
  DNS+dialup:   0.0000 secs, 0.0013 secs, 0.0045 secs
  DNS-lookup:   0.0000 secs, 0.0000 secs, 0.0000 secs
  req write:    0.0000 secs, 0.0000 secs, 0.0009 secs
  resp wait:    0.0014 secs, 0.0012 secs, 0.0044 secs
  resp read:    0.0001 secs, 0.0000 secs, 0.0002 secs

Status code distribution:
  [200] 6578 responses
```

# Kubernetes End to End


```
root@lat01:~# kubectl get svc
NAME                  TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)             AGE
branch                ClusterIP   10.106.6.75      <none>        8888/TCP,8887/TCP   9m
kubernetes            ClusterIP   10.96.0.1        <none>        443/TCP             14m
leaf                  ClusterIP   10.98.196.40     <none>        8888/TCP,8887/TCP   9m
prometheus-operated   ClusterIP   None             <none>        9090/TCP            9m25s
root                  ClusterIP   10.105.153.245   <none>        8888/TCP,8887/TCP   9m
testapi-prom          ClusterIP   10.102.219.19    <none>        9090/TCP            9m26s
zipkin                ClusterIP   10.98.239.86     <none>        9411/TCP            9m25s
root@lat01:~# hey -c 1 -z 10s http://10.98.196.40:8888

Summary:
  Total:        10.0018 secs
  Slowest:      0.0017 secs
  Fastest:      0.0002 secs
  Average:      0.0004 secs
  Requests/sec: 2844.8911

  Total data:   341448 bytes
  Size/request: 12 bytes

Response time histogram:
  0.000 [1]     |
  0.000 [24163] |■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
  0.001 [4266]  |■■■■■■■
  0.001 [14]    |
  0.001 [2]     |
  0.001 [2]     |
  0.001 [2]     |
  0.001 [0]     |
  0.001 [2]     |
  0.002 [0]     |
  0.002 [2]     |


Latency distribution:
  10% in 0.0003 secs
  25% in 0.0003 secs
  50% in 0.0003 secs
  75% in 0.0004 secs
  90% in 0.0004 secs
  95% in 0.0004 secs
  99% in 0.0004 secs

Details (average, fastest, slowest):
  DNS+dialup:   0.0000 secs, 0.0002 secs, 0.0017 secs
  DNS-lookup:   0.0000 secs, 0.0000 secs, 0.0000 secs
  req write:    0.0000 secs, 0.0000 secs, 0.0004 secs
  resp wait:    0.0003 secs, 0.0002 secs, 0.0012 secs
  resp read:    0.0000 secs, 0.0000 secs, 0.0010 secs

Status code distribution:
  [200] 28454 responses



root@lat01:~# hey -c 1 -z 10s http://10.106.6.75:8888

Summary:
  Total:        10.0009 secs
  Slowest:      0.0280 secs
  Fastest:      0.0007 secs
  Average:      0.0010 secs
  Requests/sec: 966.4120

  Total data:   260955 bytes
  Size/request: 27 bytes

Response time histogram:
  0.001 [1]     |
  0.003 [9662]  |■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
  0.006 [1]     |
  0.009 [0]     |
  0.012 [0]     |
  0.014 [0]     |
  0.017 [0]     |
  0.020 [0]     |
  0.023 [0]     |
  0.025 [0]     |
  0.028 [1]     |


Latency distribution:
  10% in 0.0009 secs
  25% in 0.0010 secs
  50% in 0.0010 secs
  75% in 0.0011 secs
  90% in 0.0011 secs
  95% in 0.0011 secs
  99% in 0.0012 secs

Details (average, fastest, slowest):
  DNS+dialup:   0.0000 secs, 0.0007 secs, 0.0280 secs
  DNS-lookup:   0.0000 secs, 0.0000 secs, 0.0000 secs
  req write:    0.0000 secs, 0.0000 secs, 0.0003 secs
  resp wait:    0.0009 secs, 0.0006 secs, 0.0279 secs
  resp read:    0.0001 secs, 0.0000 secs, 0.0002 secs

Status code distribution:
  [200] 9665 responses



root@lat01:~# hey -c 1 -z 10s http://10.105.153.245:8888

Summary:
  Total:        10.0010 secs
  Slowest:      0.0280 secs
  Fastest:      0.0013 secs
  Average:      0.0017 secs
  Requests/sec: 604.3425

  Total data:   241760 bytes
  Size/request: 40 bytes

Response time histogram:
  0.001 [1]     |
  0.004 [6040]  |■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
  0.007 [2]     |
  0.009 [0]     |
  0.012 [0]     |
  0.015 [0]     |
  0.017 [0]     |
  0.020 [0]     |
  0.023 [0]     |
  0.025 [0]     |
  0.028 [1]     |


Latency distribution:
  10% in 0.0015 secs
  25% in 0.0016 secs
  50% in 0.0016 secs
  75% in 0.0017 secs
  90% in 0.0018 secs
  95% in 0.0018 secs
  99% in 0.0019 secs

Details (average, fastest, slowest):
  DNS+dialup:   0.0000 secs, 0.0013 secs, 0.0280 secs
  DNS-lookup:   0.0000 secs, 0.0000 secs, 0.0000 secs
  req write:    0.0000 secs, 0.0000 secs, 0.0001 secs
  resp wait:    0.0015 secs, 0.0012 secs, 0.0279 secs
  resp read:    0.0001 secs, 0.0000 secs, 0.0014 secs

Status code distribution:
  [200] 6044 responses
```
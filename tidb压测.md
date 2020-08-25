### 测试环境配置

>操作系统配置: CentOS Linux release 7.2.1511 (Core)

>硬件配置： 一台云CVM部署tidb集群 、CVM主机配置 8核 32G 

| 实例        | 个数    |  
| --------    | -----: 
| TiKV        | 3      
| TiDB        | 1      
| PD          | 1      


### 1. 编辑topo.yaml 配置文件，详细参数参考
> https://github.com/pingcap-incubator/tidb-in-action/blob/master/session4/chapter8/threadpool-optimize.md

> https://github.com/pingcap/docs-cn/blob/release-4.0/config-templates/complex-mini.yaml   详细配置模板

### 2. 部署

  `tiup cluster deploy tidb-test v4.0.0 topo.yaml ./topo.yaml --user tidb -p tidb ` 

### 3. 启动

`  tiup cluster start tidb-test`

### 4. sysbench 测试

>https://docs.pingcap.com/zh/tidb/stable/benchmark-tidb-using-sysbench

配置文件参考示例如下：


```
   ##vim cofig 
   mysql-host=127.0.0.1
   mysql-port=4000
   mysql-user=root
   mysql-db=sbtest
   time=300
   threads=8
   report-interval=10
   db-driver=mysql
```

创建数据库：

   `create database sbtest;`

数据导入

1). 在数据导入前，设置为乐观事务模式。在 MySQL 客户端中执行如下命令：

`set global tidb_disable_txn_auto_retry = off;`

然后退出客户端。TiDB 使用乐观事务模型，当发现并发冲突时，会回滚事务。将 tidb_disable_txn_auto_retry 设置为 off 会开启事务冲突后的自动重试机制，可以尽可能避免事务冲突报错导致 Sysbench 程序退出的问题。


2). 导入数据之后，设置回悲观事务模式

`set global tidb_trx_mode="optimistic" ;`

3). 导入数据 

`sysbench --config-file=config oltp_read_write --tables=32 --table-size=10000 prepare`

\### ll /usr/share/sysbench/

测试
```
[root@VM_24_22_centos tidb]# sysbench --config-file=config oltp_read_write --tables=32 --table-size=10000 run 
sysbench 1.0.9 (using system LuaJIT 2.0.4)

Running the test with following options:
Number of threads: 8
Report intermediate results every 10 second(s)
Initializing random number generator from current time


Initializing worker threads...

Threads started!

[ 10s ] thds: 8 tps: 112.38 qps: 2261.38 (r/w/o: 1584.51/451.32/225.56) lat (ms,95%): 106.75 err/s: 0.00 reconn/s: 0.00
[ 20s ] thds: 8 tps: 112.10 qps: 2240.35 (r/w/o: 1568.24/447.91/224.21) lat (ms,95%): 101.13 err/s: 0.00 reconn/s: 0.00
[ 30s ] thds: 8 tps: 115.00 qps: 2302.00 (r/w/o: 1610.90/461.10/230.00) lat (ms,95%): 95.81 err/s: 0.00 reconn/s: 0.00

[ 280s ] thds: 8 tps: 122.30 qps: 2445.00 (r/w/o: 1711.60/488.80/244.60) lat (ms,95%): 90.78 err/s: 0.00 reconn/s: 0.00
[ 290s ] thds: 8 tps: 132.50 qps: 2648.89 (r/w/o: 1853.70/530.20/265.00) lat (ms,95%): 82.96 err/s: 0.00 reconn/s: 0.00
[ 300s ] thds: 8 tps: 126.70 qps: 2535.89 (r/w/o: 1775.79/506.70/253.40) lat (ms,95%): 90.78 err/s: 0.00 reconn/s: 0.00
SQL statistics:
    queries performed:
        read:                            500136
        write:                           142896
        other:                           71448
        total:                           714480
    transactions:                        35724  (119.05 per sec.)
    queries:                             714480 (2380.93 per sec.)
    ignored errors:                      0      (0.00 per sec.)
    reconnects:                          0      (0.00 per sec.)

General statistics:
    total time:                          300.0832s
    total number of events:              35724

Latency (ms):
         min:                                 35.50
         avg:                                 67.19
         max:                                223.15
         95th percentile:                     95.81
         sum:                            2400148.53

Threads fairness:
    events (avg/stddev):           4465.5000/13.32
    execution time (avg/stddev):   300.0186/0.02

```
![图1](https://github.com/kellymao/gostudy/blob/master/photo/1-0.png)
![图2](https://github.com/kellymao/gostudy/blob/master/photo/1-1.png)
![图3](https://github.com/kellymao/gostudy/blob/master/photo/1-2.png)
![图4](https://github.com/kellymao/gostudy/blob/master/photo/1-3.png)
![图5](https://github.com/kellymao/gostudy/blob/master/photo/1-4.png)
![图6](https://github.com/kellymao/gostudy/blob/master/photo/1-5.png)

### 5.  go-ycsb测试

下载https://github.com/pingcap/go-ycsb 执行make完成安装

\### 加载数据1000000行

```
[root@VM_centos go-ycsb]# ./bin/go-ycsb load mysql -P workloads/workloada -p recordcount=1000000 -p mysql.host=127.0.0.1 -p mysql.port=4000 --threads 16
***************** properties *****************
"scanproportion"="0"
"operationcount"="1000"
"requestdistribution"="uniform"
"readproportion"="0.5"
"insertproportion"="0"
"workload"="core"
"mysql.port"="4000"
"threadcount"="16"
"updateproportion"="0.5"
"readallfields"="true"
"recordcount"="1000000"
"mysql.host"="127.0.0.1"
"dotransactions"="false"
**********************************************
INSERT - Takes(s): 10.0, Count: 18786, OPS: 1879.1, Avg(us): 8474, Min(us): 324, Max(us): 52615, 99th(us): 31000, 99.9th(us): 40000, 99.99th(us): 53000
INSERT - Takes(s): 20.0, Count: 28904, OPS: 1445.4, Avg(us): 11035, Min(us): 324, Max(us): 54079, 99th(us): 32000, 99.9th(us): 41000, 99.99th(us): 53000
INSERT - Takes(s): 30.0, Count: 38529, OPS: 1284.4, Avg(us): 12417, Min(us): 324, Max(us): 67766, 99th(us): 33000, 99.9th(us): 41000, 99.99th(us): 55000
INSERT - Takes(s): 40.0, Count: 47984, OPS: 1199.7, Avg(us): 13301, Min(us): 324, Max(us): 67766, 99th(us): 34000, 99.9th(us): 46000, 99.99th(us): 53000
INSERT - Takes(s): 50.0, Count: 58606, OPS: 1172.2, Avg(us): 13614, Min(us): 324, Max(us): 67766, 99th(us): 34000, 99.9th(us): 46000, 99.99th(us): 54000
INSERT - Takes(s): 60.0, Count: 68945, OPS: 1149.1, Avg(us): 13890, Min(us): 324, Max(us): 67766, 99th(us): 33000, 99.9th(us): 46000, 99.99th(us): 54000
INSERT - Takes(s): 70.0, Count: 78493, OPS: 1121.4, Avg(us): 14233, Min(us): 324, Max(us): 67766, 99th(us): 34000, 99.9th(us): 46000, 99.99th(us): 54000
INSERT - Takes(s): 80.0, Count: 86891, OPS: 1086.2, Avg(us): 14694, Min(us): 324, Max(us): 67766, 99th(us): 34000, 99.9th(us): 45000, 99.99th(us): 53000
INSERT - Takes(s): 90.0, Count: 95406, OPS: 1060.1, Avg(us): 15056, Min(us): 324, Max(us): 67766, 99th(us): 34000, 99.9th(us): 47000, 99.99th(us): 60000
INSERT - Takes(s): 100.0, Count: 104822, OPS: 1048.2, Avg(us): 15227, Min(us): 324, Max(us): 67766, 99th(us): 34000, 99.9th(us): 47000, 99.99th(us): 60000
INSERT - Takes(s): 110.0, Count: 113572, OPS: 1032.5, Avg(us): 15461, Min(us): 324, Max(us): 727944, 99th(us): 34000, 99.9th(us): 50000, 99.99th(us): 720000
INSERT - Takes(s): 120.0, Count: 123630, OPS: 1030.3, Avg(us): 15494, Min(us): 324, Max(us): 727944, 99th(us): 34000, 99.9th(us): 48000, 99.99th(us): 720000
INSERT - Takes(s): 130.0, Count: 132028, OPS: 1015.6, Avg(us): 15716, Min(us): 324, Max(us): 727944, 99th(us): 35000, 99.9th(us): 51000, 99.99th(us): 720000
INSERT - Takes(s): 140.0, Count: 139234, OPS: 994.5, Avg(us): 16050, Min(us): 324, Max(us): 727944, 99th(us): 37000, 99.9th(us): 52000, 99.99th(us): 720000
INSERT - Takes(s): 150.0, Count: 146310, OPS: 975.4, Avg(us): 16367, Min(us): 324, Max(us): 727944, 99th(us): 37000, 99.9th(us): 52000, 99.99th(us): 720000
INSERT - Takes(s): 160.0, Count: 153109, OPS: 956.9, Avg(us): 16683, Min(us): 324, Max(us): 727944, 99th(us): 38000, 99.9th(us): 54000, 99.99th(us): 511000

```

\### 测试 
```
[root@VM_24_22_centos go-ycsb]# ./bin/go-ycsb run mysql -P workloads/workloada -p recordcount=10000 -p mysql.host=127.0.0.1 -p mysql.port=4000 --threads 256
***************** properties *****************
"mysql.host"="127.0.0.1"
"threadcount"="256"
"updateproportion"="0.5"
"requestdistribution"="uniform"
"recordcount"="10000"
"operationcount"="1000"
"insertproportion"="0"
"workload"="core"
"readallfields"="true"
"scanproportion"="0"
"dotransactions"="true"
"mysql.port"="4000"
"readproportion"="0.5"
**********************************************
Run finished, takes 1.424070106s
READ   - Takes(s): 1.4, Count: 383, OPS: 270.1, Avg(us): 11648, Min(us): 674, Max(us): 40991, 99th(us): 34000, 99.9th(us): 41000, 99.99th(us): 41000
UPDATE - Takes(s): 1.4, Count: 385, OPS: 282.0, Avg(us): 43540, Min(us): 9660, Max(us): 87642, 99th(us): 84000, 99.9th(us): 88000, 99.99th(us): 88000
```
### 6. go-tpc测试

安装方式
>○ git clone https://github.com/pingcap/go-tpc.git

>○ make build

准备数据

`./bin/go-tpc tpcc -H 127.0.0.1 -P 4000 -D tpcc --warehouses 2 prepare -T 8  `

运行测试

```
[root@VM_24_22_centos go-tpc]# ./bin/go-tpc tpcc -H 127.0.0.1 -P 4000 -D tpcc --warehouses 2 run --time 10m --threads 8 

[Summary] PAYMENT - Takes(s): 599.9, Count: 15355, TPM: 1535.8, Sum(ms): 2430318, Avg(ms): 158, 90th(ms): 512, 99th(ms): 512, 99.9th(ms): 1000
[Summary] PAYMENT_ERR - Takes(s): 599.9, Count: 4, TPM: 0.4, Sum(ms): 2610, Avg(ms): 652, 90th(ms): 1000, 99th(ms): 1000, 99.9th(ms): 1000
[Summary] STOCK_LEVEL - Takes(s): 599.9, Count: 1521, TPM: 152.1, Sum(ms): 17188, Avg(ms): 11, 90th(ms): 20, 99th(ms): 40, 99.9th(ms): 64
tpmC: 1599.4
```

### 结论

由于资源有限，在单台机器部署tidb集群，测试时机器IO 使用率已达到100%。 等有足够的资源时在准确的测试。 推测 tidb集群的性能瓶颈在raftdb 数据读写上。




### 1. 编辑topo.yaml 配置文件，详细参数参考
\### https://github.com/pingcap-incubator/tidb-in-action/blob/master/session4/chapter8/threadpool-optimize.md

\### https://github.com/pingcap/docs-cn/blob/release-4.0/config-templates/complex-mini.yaml   详细配置模板

### 2. 部署

tiup cluster deploy tidb-test v4.0.0 topo.yaml ./topo.yaml --user tidb -p tidb  

### 3. 启动

tiup cluster start tidb-test

### 4. sysbench 测试

###https://docs.pingcap.com/zh/tidb/stable/benchmark-tidb-using-sysbench

配置文件参考示例如下：

\###  vim cofig 

mysql-host=127.0.0.1

mysql-port=4000

mysql-user=root

mysql-db=sbtest

time=300

threads=8

report-interval=10

db-driver=mysql

创建数据库：

create database sbtest;

数据导入

1). 在数据导入前，设置为乐观事务模式。在 MySQL 客户端中执行如下命令：

set global tidb_disable_txn_auto_retry = off;

然后退出客户端。TiDB 使用乐观事务模型，当发现并发冲突时，会回滚事务。将 tidb_disable_txn_auto_retry 设置为 off 会开启事务冲突后的自动重试机制，可以尽可能避免事务冲突报错导致 Sysbench 程序退出的问题。


2). 导入数据之后，设置回悲观事务模式

set global tidb_trx_mode="optimistic" ;

3). 导入数据 

sysbench --config-file=config oltp_read_write --tables=32 --table-size=10000 prepare

#ll /usr/share/sysbench/

测试

[root@VM_centos tidb]# sysbench --config-file=config oltp_read_write --tables=32 --table-size=10000 run 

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

5. go-ycsb测试
下载https://github.com/pingcap/go-ycsb 执行make完成安装

## 加载数据1000000行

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

## 测试 
[root@VM_centos go-ycsb]# ./bin/go-ycsb run mysql -P workloads/workloada -p recordcount=10000 -p mysql.host=127.0.0.1 -p mysql.port=4000 --threads 256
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

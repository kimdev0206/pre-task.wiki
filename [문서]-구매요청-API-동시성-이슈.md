## 배경

구매요청 API 가 같은 상품의 상태를 동시에 변경할 시, 발생합니다.

```
=====================================
2024-05-25 01:12:24 0x4de4 INNODB MONITOR OUTPUT
=====================================
Per second averages calculated from the last 11 seconds
-----------------
BACKGROUND THREAD
-----------------
srv_master_thread loops: 401 srv_active, 0 srv_shutdown, 450527 srv_idle
srv_master_thread log flush and writes: 0
----------
SEMAPHORES
----------
OS WAIT ARRAY INFO: reservation count 54082
OS WAIT ARRAY INFO: signal count 53651
RW-shared spins 0, rounds 0, OS waits 0
RW-excl spins 0, rounds 0, OS waits 0
RW-sx spins 0, rounds 0, OS waits 0
Spin rounds per wait: 0.00 RW-shared, 0.00 RW-excl, 0.00 RW-sx
------------------------
LATEST FOREIGN KEY ERROR
------------------------
2024-05-24 19:02:23 0x5be0 Transaction:
TRANSACTION 3690764, ACTIVE 0 sec inserting, thread declared inside InnoDB 4799
mysql tables in use 2, locked 2
9 lock struct(s), heap size 1128, 202 row lock(s), undo log entries 8
MySQL thread id 836, OS thread handle 23520, query id 14036 localhost 127.0.0.1 root copy to tmp table
/* ApplicationName=DBeaver 24.0.5 - Main */ ALTER TABLE `pre-task`.transactions ADD CONSTRAINT transactions_products_FK FOREIGN KEY (id) REFERENCES `pre-task`.products(id)
Foreign key constraint fails for table `pre-task`.`#sql-1894_344`:
,
  CONSTRAINT `transactions_products_FK` FOREIGN KEY (`id`) REFERENCES `products` (`id`)
Trying to add in child table, in index PRIMARY tuple:
DATA TUPLE: 7 fields;
  0: len 4; hex 80000065; asc    e;;
  1: len 6; hex 00000038510c; asc    8Q ;;
  2: len 7; hex 80000000000000; asc        ;;
  3: len 4; hex 80000001; asc     ;;
  4: len 4; hex 80000002; asc     ;;
  5: len 1; hex 02; asc  ;;
  6: len 4; hex 80001b8f; asc     ;;

But in parent table `pre-task`.`products`, in index PRIMARY,
the closest match we can find is record:
PHYSICAL RECORD: n_fields 8; compact format; info bits 0
  0: len 4; hex 80000064; asc    d;;
  1: len 6; hex 0000003850d8; asc    8P ;;
  2: len 7; hex 80000000000000; asc        ;;
  3: len 4; hex 8000000a; asc     ;;
  4: len 3; hex 436172; asc Car;;
  5: len 4; hex 800025fd; asc   % ;;
  6: len 1; hex 01; asc  ;;
  7: len 4; hex 80000027; asc    ';;

------------------------
LATEST DETECTED DEADLOCK
------------------------
2024-05-25 01:12:23 0x1f50
*** (1) TRANSACTION:
TRANSACTION 3691410, ACTIVE 0 sec starting index read
mysql tables in use 1, locked 1
LOCK WAIT 7 lock struct(s), heap size 1128, 3 row lock(s), undo log entries 1
MySQL thread id 1172, OS thread handle 19940, query id 16432 localhost 127.0.0.1 root updating
UPDATE
        products
      SET
        status = '판매중'
      WHERE
        id = 171

*** (1) HOLDS THE LOCK(S):
RECORD LOCKS space id 4065 page no 4 n bits 216 index PRIMARY of table `pre-task`.`products` trx id 3691410 lock mode S locks rec but not gap
Record lock, heap no 142 PHYSICAL RECORD: n_fields 8; compact format; info bits 0
  0: len 4; hex 800000ab; asc     ;;
  1: len 6; hex 000000385391; asc    8S ;;
  2: len 7; hex 82000001e90110; asc        ;;
  3: len 4; hex 80000043; asc    C;;
  4: len 3; hex 486174; asc Hat;;
  5: len 4; hex 8000206c; asc    l;;
  6: len 1; hex 01; asc  ;;
  7: len 4; hex 80000002; asc     ;;


*** (1) WAITING FOR THIS LOCK TO BE GRANTED:
RECORD LOCKS space id 4065 page no 4 n bits 216 index PRIMARY of table `pre-task`.`products` trx id 3691410 lock_mode X locks rec but not gap waiting
Record lock, heap no 142 PHYSICAL RECORD: n_fields 8; compact format; info bits 0
  0: len 4; hex 800000ab; asc     ;;
  1: len 6; hex 000000385391; asc    8S ;;
  2: len 7; hex 82000001e90110; asc        ;;
  3: len 4; hex 80000043; asc    C;;
  4: len 3; hex 486174; asc Hat;;
  5: len 4; hex 8000206c; asc    l;;
  6: len 1; hex 01; asc  ;;
  7: len 4; hex 80000002; asc     ;;


*** (2) TRANSACTION:
TRANSACTION 3691411, ACTIVE 0 sec starting index read
mysql tables in use 1, locked 1
LOCK WAIT 7 lock struct(s), heap size 1128, 3 row lock(s), undo log entries 1
MySQL thread id 1175, OS thread handle 18292, query id 16433 localhost 127.0.0.1 root updating
UPDATE
        products
      SET
        status = '판매중'
      WHERE
        id = 171

*** (2) HOLDS THE LOCK(S):
RECORD LOCKS space id 4065 page no 4 n bits 216 index PRIMARY of table `pre-task`.`products` trx id 3691411 lock mode S locks rec but not gap
Record lock, heap no 142 PHYSICAL RECORD: n_fields 8; compact format; info bits 0
  0: len 4; hex 800000ab; asc     ;;
  1: len 6; hex 000000385391; asc    8S ;;
  2: len 7; hex 82000001e90110; asc        ;;
  3: len 4; hex 80000043; asc    C;;
  4: len 3; hex 486174; asc Hat;;
  5: len 4; hex 8000206c; asc    l;;
  6: len 1; hex 01; asc  ;;
  7: len 4; hex 80000002; asc     ;;


*** (2) WAITING FOR THIS LOCK TO BE GRANTED:
RECORD LOCKS space id 4065 page no 4 n bits 216 index PRIMARY of table `pre-task`.`products` trx id 3691411 lock_mode X locks rec but not gap waiting
Record lock, heap no 142 PHYSICAL RECORD: n_fields 8; compact format; info bits 0
  0: len 4; hex 800000ab; asc     ;;
  1: len 6; hex 000000385391; asc    8S ;;
  2: len 7; hex 82000001e90110; asc        ;;
  3: len 4; hex 80000043; asc    C;;
  4: len 3; hex 486174; asc Hat;;
  5: len 4; hex 8000206c; asc    l;;
  6: len 1; hex 01; asc  ;;
  7: len 4; hex 80000002; asc     ;;

*** WE ROLL BACK TRANSACTION (2)
------------
TRANSACTIONS
------------
Trx id counter 3691412
Purge done for trx's n:o < 3691406 undo n:o < 0 state: running but idle
History list length 0
LIST OF TRANSACTIONS FOR EACH SESSION:
---TRANSACTION 284215768852032, not started
0 lock struct(s), heap size 1128, 0 row lock(s)
---TRANSACTION 284215768851256, not started
0 lock struct(s), heap size 1128, 0 row lock(s)
---TRANSACTION 284215768850480, not started
0 lock struct(s), heap size 1128, 0 row lock(s)
---TRANSACTION 284215768849704, not started
0 lock struct(s), heap size 1128, 0 row lock(s)
---TRANSACTION 284215768848928, not started
0 lock struct(s), heap size 1128, 0 row lock(s)
---TRANSACTION 284215768848152, not started
0 lock struct(s), heap size 1128, 0 row lock(s)
---TRANSACTION 284215768847376, not started
0 lock struct(s), heap size 1128, 0 row lock(s)
---TRANSACTION 284215768846600, not started
0 lock struct(s), heap size 1128, 0 row lock(s)
---TRANSACTION 284215768845824, not started
0 lock struct(s), heap size 1128, 0 row lock(s)
---TRANSACTION 284215768845048, not started
0 lock struct(s), heap size 1128, 0 row lock(s)
---TRANSACTION 284215768844272, not started
0 lock struct(s), heap size 1128, 0 row lock(s)
--------
FILE I/O
--------
I/O thread 0 state: wait Windows aio ((null))
I/O thread 1 state: wait Windows aio (insert buffer thread)
I/O thread 2 state: wait Windows aio (read thread)
I/O thread 3 state: wait Windows aio (read thread)
I/O thread 4 state: wait Windows aio (read thread)
I/O thread 5 state: wait Windows aio (read thread)
I/O thread 6 state: wait Windows aio (write thread)
I/O thread 7 state: wait Windows aio (write thread)
I/O thread 8 state: wait Windows aio (write thread)
Pending normal aio reads: [0, 0, 0, 0] , aio writes: [0, 0, 0, 0] ,
  ibuf aio reads:
Pending flushes (fsync) log: 0; buffer pool: 0
2855 OS file reads, 37957 OS file writes, 24833 OS fsyncs
0.00 reads/s, 0 avg bytes/read, 3.11 writes/s, 2.69 fsyncs/s
-------------------------------------
INSERT BUFFER AND ADAPTIVE HASH INDEX
-------------------------------------
Ibuf: size 1, free list len 0, seg size 2, 0 merges
merged operations:
  insert 0, delete mark 0, delete 0
discarded operations:
  insert 0, delete mark 0, delete 0
Hash table size 34679, node heap has 2 buffer(s)
Hash table size 34679, node heap has 2 buffer(s)
Hash table size 34679, node heap has 1 buffer(s)
Hash table size 34679, node heap has 4 buffer(s)
Hash table size 34679, node heap has 2 buffer(s)
Hash table size 34679, node heap has 2 buffer(s)
Hash table size 34679, node heap has 4 buffer(s)
Hash table size 34679, node heap has 2 buffer(s)
0.36 hash searches/s, 5.82 non-hash searches/s
---
LOG
---
Log sequence number          4953433482
Log buffer assigned up to    4953433482
Log buffer completed up to   4953433482
Log written up to            4953433482
Log flushed up to            4953433482
Added dirty pages up to      4953433482
Pages flushed up to          4953431258
Last checkpoint at           4953431258
Log minimum file id is       1505
Log maximum file id is       1512
16618 log i/o's done, 1.83 log i/o's/second
----------------------
BUFFER POOL AND MEMORY
----------------------
Total large memory allocated 0
Dictionary memory allocated 942447
Buffer pool size   8191
Free buffers       4319
Database pages     3853
Old database pages 1402
Modified db pages  6
Pending reads      0
Pending writes: LRU 0, flush list 0, single page 0
Pages made young 3870, not young 128032
0.08 youngs/s, 0.00 non-youngs/s
Pages read 2771, created 1206, written 16093
0.00 reads/s, 0.00 creates/s, 1.01 writes/s
Buffer pool hit rate 1000 / 1000, young-making rate 6 / 1000 not 0 / 1000
Pages read ahead 0.00/s, evicted without access 0.00/s, Random read ahead 0.00/s
LRU len: 3853, unzip_LRU len: 0
I/O sum[0]:cur[12], unzip sum[0]:cur[0]
--------------
ROW OPERATIONS
--------------
0 queries inside InnoDB, 0 queries in queue
0 read views open inside InnoDB
Process ID=6292, Main thread ID=8172 , state=sleeping
Number of rows inserted 10604, updated 263, deleted 5577, read 50378157
0.55 inserts/s, 0.00 updates/s, 0.00 deletes/s, 8.45 reads/s
Number of system rows inserted 3097, updated 8233, deleted 2868, read 62206
0.00 inserts/s, 0.00 updates/s, 0.00 deletes/s, 0.00 reads/s
----------------------------
END OF INNODB MONITOR OUTPUT
============================
```

## 해결

https://github.com/kst6294/wanted-preonboarding-challenge-backend-20/pull/3#discussion_r1622327198
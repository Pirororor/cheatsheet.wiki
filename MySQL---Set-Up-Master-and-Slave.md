## On both Master and Slave DB

Set my.cnf, set the ServerID. (Give each server a distinct server ID)
In the below example, set the "121" to some other number.
See: http://dba.stackexchange.com/questions/4400/mysql-if-server-id-is-not-explicitly-set-then-get-error-error-1200-hy000-a
```
sed -i 's/server-id = 1/server-id = 121/' /etc/my.cnf
```

## On Master DB

Grant replication to slave 

```
GRANT REPLICATION SLAVE ON *.* TO repl@{SLAVE_IP_ADDRESS} IDENTIFIED BY 'repl';
```

Now check the current position in the Master DB
```
FLUSH TABLES WITH READ LOCK;
SHOW MASTER STATUS;
```
You should see something like this:
```
+------------------+----------+--------------+------------------+
| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB |
+------------------+----------+--------------+------------------+
| mysql-bin.000001 |      834 |              |                  |
+------------------+----------+--------------+------------------+
```
Remember this position!

Now you can unlock the DB:
```
You can unlock the tables.
```

## On Slave DB

Stop slave
```
STOP SLAVE;
```

Set the Master DB. Get the MASTER_LOG_POS as shown above. In this case, it is 834.
```
CHANGE MASTER TO
    MASTER_HOST='{MASTER_DB_IP}',
    MASTER_USER='repl',
    MASTER_PASSWORD='repl',
    MASTER_LOG_FILE='mysql-bin.000001',
    MASTER_LOG_POS=834;
```

Start up the slave
```
START SLAVE;
SHOW SLAVE STATUS\G;
```

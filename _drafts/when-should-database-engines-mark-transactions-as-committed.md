---
title: "When should database engines mark transactions as committed"
date: 2026-08-18 00:00:00 +0000
categories: [Databases]
tags: ["database-engines"]
image:
---

I've been thinking about this for a while now. When should database engines mark transactions as committed?

I am writing this experimental key-value transactional database engine to verify my assumptions and answer my own question.

Every database engine that guarantees *strong* durability(I'm emphasizing strong because there is also weak durability) needs a way to guarantee that changes applied by a committed transaction survive a process / machine crash. A WAL is the most popular way of providing this.

There are 2 approaches I thought about on when to mark transactions as committed.


- A transction is marked committed immedaitely it operations are made durable in the WAL, but before the serialiezed transaction ops are persisted in the database.(WAL write -> Mark committed -> Memtable insert)
- A transaction is marked as committed after all of its operations are made durable in the WAL in the same monotinic order they were performed, and the serialized transaction ops are persisted in the database.(WAL write -> Memtable insert -> Mark committed))

In both of these scenarios, the invariant that holds is that on success, a transaction need to be marked as committed before returning a response to the caller.

Let's explore each approach in-depth, look at the failure modes each one survives or doesn't and how each influences database recovery.

This is my implementation of transaction commit within the engine I am building.

```c
int txn_commit(txn_t *txn){
    ...
    txn_state_t expected = ACTIVE;
    if (!atomic_compare_exchange_strong(&txn->state, &expected, COMMITTING)){
        return -1;
    }

    uint32_t buf_size = 0;
    for (int op_index = 0; op_index < txn->num_ops; op_index++){
        txn_op_t *op = &txn->ops[op_index];
        buf_size += (op->key_size + op->value_size + sizeof(uint32_t) * 2);
    }

    uint8_t *commit_buf = malloc(buf_size);
    if (!commit_buf){
        return -1;
    }

    uint8_t *buf = commit_buf;

    for (int op_index = 0; op_index < txn->num_ops; op_index++){
        txn_op_t *op = &txn->ops[op_index];

        encode_uint32_record(buf, (uint32_t)op->key_size);
        buf += sizeof(uint32_t);

        encode_uint32_record(buf, (uint32_t)op->value_size);
        buf += sizeof(uint32_t);

        memcpy(buf, op->kv_buf, op->key_size);
        buf += op->key_size;

        memcpy(buf, op->kv_buf + op->key_size, op->value_size);
        buf += op->value_size;
    }

    if (wal_write(txn->wal, commit_buf, buf_size, txn->current_lsn) == -1){
        free(commit_buf);

        return -1;
    }

    atomic_store(&txn->state, COMMITED);

    /* I should ideally be doing batch insert to the memtable here */
    for (int i = 0; i < txn->num_ops; i++){
        txn_op_t *op = &txn->ops[i];
        int ret = memtable_insert(txn->memtable, op->kv_buf, op->kv_buf+op->key_size,
                                    op->key_size, op->value_size);
        if (ret < 0){
            return -1;
        }
    }

    free(commit_buf);

    return 0;
}
```

This is the approach that marks the transaction as committed immediatelly the proposed changes hit the WAL.

Now, imagine what happens when `memtable_insert` fails on one of the operations. It will fail the entire commit operation, and maybe force the caller to retry the commit operation.

 However, the transaction had already been marked as committed meaning a subsequent retry will fail because the engine validates that only active transactions can be committed.

 The good thing with this is that the committed operations are alredy durable in the WAL, it's just that they were never made public in the database. So during crash recovery, the engine replays all records in the WAL, and the records that failed insertion into the memtable will get rebuilt from the WAL.

 The only problem comes when we want to think of atomicity. For any transaction that is atomic, on success, all operations in the transaction are treated as a single, indivisible unit where either every operation succeeds completely or the entire transaction is rolled back. It's called the `All-or-nothing` rule.

 What this means for us is that when a transaction fails at a critical step such as memtable insert, returning a failure return-code is not enough. The engine is required to rollback all the already applied operations returning the system to its exact starting state.

 The updated memtable_insert code looks like this;
 ```c
int txn_commit(txn_t *txn){
    ...

    for (int i = 0; i < txn->num_ops; i++){
        txn_op_t *op = &txn->ops[i];
        int ret = memtable_insert(txn->memtable, op->kv_buf, op->kv_buf+op->key_size,
                                    op->key_size, op->value_size);
        if (ret < 0){
            /* If any operation fails, the entire transaction is rolled back so that
             * we eliminate partial changes being applied to the database
             */
            txn_rollback(txn);
            return -1;
        }
    }

    ...
}
 ```

Imagine the transaction was moving money from Account A to Account B and involves: subtracting money from Account A and adding it to Account B. With the rollback: If the system subtracts the money from Account A but crashes before adding it to Account B, atomicity forces the system to roll back the subtraction. Account A keeps its original balance.Without Atomicity: The money would vanish from Account A without ever reaching Account B, corrupting the data.

However, even with rolling back the transaction, 2 questios still linger in my mind. Is it safe for the caller to retry this transaction? What happens to the records that had already been persisted in the WAL, in the sense that recovery will re-apply all operations in the WAL and will include operations from the rolled back transaction?

Now the second approach, mark the transaction as committed only after the WAL has been written and all transaction operations applied to the memtable.
 The updated memtable_insert code looks like this;
 ```c
int txn_commit(txn_t *txn){
    ...

    if (wal_write(txn->wal, commit_buf, buf_size, txn->current_lsn) == -1){
        free(commit_buf);

        return -1;
    }

    for (int i = 0; i < txn->num_ops; i++){
        txn_op_t *op = &txn->ops[i];
        int ret = memtable_insert(txn->memtable, op->kv_buf, op->kv_buf+op->key_size,
                                    op->key_size, op->value_size);
        if (ret < 0){
            return -1;
        }
    }

    
    atomic_store(&txn->state, COMMITED);

    return 0;
}
 ```

This approach correctly communicates the API behaviour. Once a transaction is marked as committed, all subsequent read transaction against a key inserted in the committed transaction will return the key, unless a subsequent put transaction deleted it.

However, this approach still falls short when it comes to transaction atomicity. A failure might occur during memtable insert and leave the database in an inconsistenst state with only a portion of the transaction operations applied.

With all that said, sometimes the best was of doing something is not doing it at all.

The whole idea on when a transaction needs to be marked as committed stems from the fact memtable_insert can fail midway and leave other transaction operations un-applied to the memtable. So the question was wether to allow the caller to retry the commit operation or not.

However, found myself rethinking the whole thing once more. Is `memtable_insert` failing here even a case worth designing rollback-after-durability for? It's a pure in-memory insert not I/O, so the only realistic failure is allocation exhaustion. Most engines (RocksDB, WiredTiger) sidestep this entire class of bug by doing admission control before the WAL write such as reserving/checking memtable capacity, stalling or flushing writers ahead of time so that once the WAL write succeeds, the memtable apply is essentially guaranteed.

The question I started with was: **when should a database engine mark a transaction as committed?**

I initially thought the answer was a choice between two points in the commit path:

```text
WAL → mark committed → memtable
```

or:

```text
WAL → memtable → mark committed
```

But I eventually realized that the in-memory transaction state is not the most important part of the question.

The more important question is: **what event makes the transaction durable, and how does recovery determine its outcome?**

In my engine, once the transaction's complete set of operations has been made durable in the WAL, the transaction has enough information to be recovered after a crash. The remaining challenge is ensuring that applying those operations to the in-memory database cannot leave the engine in a state where only part of the transaction is visible.

That changes the problem from:

> "How do I roll back a transaction after the WAL has been written?"

to:

> **"How do I make the post-WAL portion of the commit path effectively infallible?"**

For an in-memory memtable, the primary failure mode I need to account for is resource exhaustion. Rather than building a complicated rollback protocol around that failure, the simpler design is to establish the required resources before making the transaction durable. Once the WAL has been persisted, applying the transaction should therefore be a guaranteed operation under normal execution.

A crash is different. A crash can interrupt the process at any point, including between WAL persistence and memtable application. But unlike an ordinary function failure, a crash is precisely the failure mode the WAL is designed to handle. Recovery can reconstruct the in-memory state from the durable log.

The lesson for me was that transaction commit is not really about one `COMMITTED` flag. It is about establishing a set of invariants between **durability, visibility, atomicity, and recovery**.

The interesting part is making sure that, once the database has crossed its durable commit point, every subsequent state transition is either guaranteed to succeed or can be reconstructed correctly after a crash.

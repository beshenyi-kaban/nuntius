# nuntius — Architecture

## Process model

`nuntius` runs under Guardian as a small set of cooperating processes,
typically configured as a Pathway application.

```
              +---------------------+
              |  $NUNT-MGR          |   supervisor / config
              +---------+-----------+
                        |
        +---------------+---------------+
        |               |               |
+-------v-----+  +------v------+  +-----v-------+
| $NUNT-IN-nn |  | $NUNT-RTR-n |  | $NUNT-OUT-n |
|  inbound    |  |  router     |  |  outbound   |
|  ServerClass|  |             |  |  ServerClass|
+-------+-----+  +------+------+  +-----+-------+
        |               |               |
        +-------+-------+-------+-------+
                |               |
         +------v------+ +------v-------+
         | Enscribe    | | NonStop SQL  |
         | queue files | | audit / dup  |
         +-------------+ +--------------+
```

Inbound flow:

1. SWIFTNet CI link writes a frame onto the inbound queue (Enscribe
   key-sequenced file `$DATA01.NUNTDAT.INQ`).
2. `$NUNT-IN-nn` ServerClass dequeues, parses block 1..5, looks up the
   bilateral key, verifies LAU/MAC if applicable, and writes the parsed
   logical record into the routing queue.
3. `$NUNT-RTR-n` consults the RMA cache, the duplicate detection window
   and the BIC routing table, then enqueues the message for the right
   downstream consumer.
4. `$NUNT-OUT-n` (or an application ServerClass) takes delivery.

Outbound flow is symmetric: an application enqueues a logical message,
the router applies RMA / dup / MAC (compute) and the outbound link
ServerClass forwards onto SWIFTNet.

## Transactions

All queue writes use TMF.  The router opens a transaction, reads the
inbound record, writes the routed copy, optionally writes an audit row
and commits.  On any soft error the transaction is aborted and the
inbound record stays available for retry.

## Duplicate detection

PDE / PDM control is enforced over a 5-day sliding window keyed by
`{sender BIC, MIR}`.  The window is held in memory in the router and
periodically checkpointed to `$DATA01.NUNTDAT.DUPIDX`.

## RMA

The Relationship Management Application authorisations are kept in
`$DATA01.NUNTREF.RMA` and cached in the router process.  The cache is
a simple LRU; entries are refreshed every 30 minutes from the master
file.

## MAC / LAU

Bilateral keys are stored encrypted under the master key in
`$DATA01.NUNTREF.BLK`.  MAC computation follows ISO 9797-1 algorithm 3
(retail MAC, padding method 1) on the canonicalised text block, as per
SWIFT user handbook.

## Audit

Every message that enters or leaves the gateway produces one or more
audit rows, written to `NUNT.AUDLOG` (NonStop SQL/MP).  Audit rows are
append-only and are required for SWIFT CSP attestation.

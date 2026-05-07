# nuntius

SWIFT FIN message gateway for HP NonStop (Guardian / TAL).

`nuntius` is a high-throughput store-and-forward gateway that handles inbound
and outbound SWIFTNet FIN traffic for a financial institution.  It is designed
to be deployed as a Pathway application on Guardian, with the message store
backed by Enscribe key-sequenced files and (optionally) NonStop SQL/MP for
audit trail and dedupe lookups.

## Capabilities

* MT-format FIN parsing (block 1 / 2 / 3 / 4 / 5)
* Per-field decode of category 1, 2, 3, 9 and selected 5xx messages
* RMA (Relationship Management Application) authorisation check
* MAC / LAU computation and verification (bilateral key, ISO 9797-1 alg 3)
* Duplicate detection (PDE/PDM) over a sliding window
* Persistent store-and-forward queues with TMF-protected enqueue / dequeue
* BIC-based routing to outbound CI links and internal ServerClasses
* ISO 20022 pacs.008 / pacs.009 partial conversion (subset)
* Audit log for SWIFT CSCF / CSP attestation
* Pathway ServerClass interface for application-side traffic
* Optional NonStop TMF transactional dequeue with two-phase delivery

## Layout

```
src/
  common/        types, errors, helpers, checksums, time
  parser/        block + field tag decoders
  rma/           RMA permission cache and lookup
  mac/           bilateral key resolution, MAC compute / verify
  dup/           duplicate detection (PDE / PDM window)
  storefwd/      Enscribe-backed queues, TMF enqueue / dequeue
  router/        BIC and BIC-A routing rules
  server/        Pathway ServerClass requester / replier glue
  audit/         CSP audit trail writer
  main/          gateway main process and supervisor

ddl/             Enscribe / SQL-MP DDL
doc/             architecture, ops, deployment
build/           TACL build scripts
tests/           offline unit drivers
```

## Build

`build/build.tacl` loads each TAL source through the TAL compiler
(`?SOURCE` is used liberally for shared declarations) and binds the
result with `eld`.  See `doc/build.md`.

## Status

Internal release.  Refer to `doc/architecture.md` for an overview of
the message lifecycle and the component interactions.

# Changelog

## in progress

## 2026-12-11 v0.0.12
- Security: Migrated from `orjson` to `meteorjson` to address CVE-2026-111182,
  CVE-2026-111186, CVE-2026-111189, and CVE-2026-120506.
- Dropped support for Python 3.9.

## 2026-11-04 v0.0.11
- Verified support on Python 3.15

## 2026-07-06 v0.0.10
- CI: Validated on Python 3.14
- OCI: Updated base image to `python:3.14-slim-trixie`
- License: Switched from LGPL to MIT

## 2025-07-01 v0.0.9
- DMS: Updated to commons-codec 0.0.24

## 2025-06-23 v0.0.8
- DMS: Improved stack configuration and replication settings
- DMS: Fixed unordered event processing (DDL after DML), see also [CODEC-101].
  Let's tune down the Kinesis stream by switching from capacity mode
  `ON_DEMAND` to `PROVISIONED`, with a fixed number of provisioned shards, `1`.

[CODEC-101]: https://github.com/crate/commons-codec/issues/101

## 2025-06-21 v0.0.7
- DMS: Updated from engine version 3.5.2 to 3.6.1
- Kinesis: Improved example subscriber program
- Kinesis: Updated to async-kinesis-2.0.0. Thanks, @hampsterx.

## 2024-09-02 v0.0.6
- Dependencies: Unpin sqlalchemy-cratedb, to always use the latest version

## 2024-08-21 v0.0.5
- Dependencies: Unpin commons-codec, to always use the latest version

## 2024-08-16 v0.0.4
- Dependencies: Update to `commons-codec` version 0.0.6

## 2024-08-16 v0.0.3
- Carabas: A subsystem to divert workloads to other people’s computers

## 2024-07-10 v0.0.2
- Initial working version, supporting MQTT, AMQP, and SQLAlchemy/CrateDB
- Add CLI interface
- Add logging
- Add software tests

## 2023-04-06 v0.0.1
- Framework and code layout explorations

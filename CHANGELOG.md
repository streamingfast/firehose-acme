# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

### Added

- Add Firehose proto annotations (`firehose/options.proto`) on the `sf.acme.type.v1` block model so generic tooling (e.g. block stats) can understand it: `Block` is the block message, `Block.transactions` the transactions, `Transaction.events` / `Event.attributes` countable elements `event` / `attribute`.
- Add `Transaction.gas_used` (`uint64`, field `10`), annotated as quantity `gas`.

### Changed

- `proto/buf.yaml` now depends on `buf.build/streamingfast/firehose`; `pb/generate.sh` now uses `buf generate` (new `proto/buf.gen.yaml`) instead of `protoc`.


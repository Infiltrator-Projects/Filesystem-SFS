# Linux SFS adapter

> **Historical source layout.** Production consumes the canonical Common V2 provider, not a standalone Linux or Windows filesystem adapter. This source record is retained for attribution and native format research.

This directory contains the project-authored Linux adapter for the independent
SFS implementation.

Filesystem-format rules belong to `../core/`. This directory owns Linux VFS,
buffer, mount and module integration only. The Linux product is `sfs.ko` and
registers the filesystem name `sfs`.

No alternate filesystem implementation is retained here.

# SFS Common V2 migration status

The same self-contained SFS.so handles hosted and Boot access. The offline writer accepts the 4096-byte formatter profile with both root copies, a single extent leaf, one object-node leaf and the root directory containing the native recycled directory and ordinary files. It uses 14-byte extent records and a 32-bit file length. It supports creation, range writes, ownership checks, file extent maps, allocation paging, relocation with optional free growth gaps and explicit recovery. Other layouts retain their existing reader support. See [limitations and validation](README.md).

## Historical migration checkpoint

The dated record below preserves earlier reader limitations and earlier release gates, not the current deployment contract.

The installed SFS.so uses the source-owned SFS0 checksum, root, bitmap,
object, directory and extent readers from this repository and exports only
`infiltrator_filesystem_api_v2`. Historical V1 workers, fixtures and
filesystem-specific Linux driver code remain as non-installed test/source
material; they do not provide a production ABI or fallback.

## Current implementation

- Hosted Common V2 PROBE, read-only MOUNT/UNMOUNT, STAT, LIST, READ and
  VOLUME.QUERY. No unqualified write operations are advertised.
- Shared freestanding and hosted C format engine, with a no-import firmware
  ELF carried in the canonical SO as `.infiltrator_boot`.
- Root/backup checksum and format validation, metadata bitmap checks,
  generation-protected sessions, path and object traversal, directory
  enumeration and extent-based data reads.
- Reject allocation bitmaps marking an active root, bitmap, administration,
  object, transaction-marker or extent-tree block free even if its checksum
  has been correctly recomputed.
- Production Common V2 test fixtures exercise valid nested directories and
  fragmented file reads, corrupt structures, 4K host logical-sector I/O
  and nonmutation. These tests do not independently prove a real-media
  OVMF kernel/initramfs boot.

## Outstanding release gates

The exact packaged SFS.so still requires the unmodified BOOT production
`validate-module` contract, a disposable OVMF boot reading an actual
EFI-stub kernel and initramfs, and the complete DEB/native RUN release
qualification on the same commit. A hosted/firmware ELF compile is not
BOOT qualification. The existing published v1.0.10 release is not declared
compliant simply because newer main source code has progressed. Do not
publish a BOOT-ready replacement until these checks pass.

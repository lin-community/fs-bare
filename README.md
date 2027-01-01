# fs-bare

English | [简体中文](README.zh-CN.md)

Zero-GC, 100% safe pure-Lin bare-metal Copy-on-Write (COW) block filesystem designed for freestanding kernels (`--bare`, `aarch64-none`, `riscv64-none`), embedded flash/block storage, and hosted environments. Requires Lin `>=0.22.0`.

## Architecture & Zero-Duplication Layering

- **Core (`@file:NoGC`, `--bare` clean, zero external dependencies, every file `<= 600` lines)**:
  - `src/error.lin`: Structured `FsError`/`FsErrorKind` types and overflow-safe little-endian wire helpers.
  - `src/crc32c.lin`: 100% safe Slicing-by-8 Castagnoli CRC32C (RFC 3720 / iSCSI) using 8 fixed `Array[U32, 256]` `.rodata` tables (8 KiB) with zero heap allocations.
  - `src/device.lin`: Zero-dependency `BlockDevice` DIP trait (`BlockSize`, `BlockCount`, `ReadBlock`, `WriteBlock`, `Sync`) plus deterministic fault-injecting `MemoryBlockDevice` (`FailAfterNWrites`, `FailAfterNWritesTorn`, `FailNextSync`, `CorruptByte`).
  - `src/superblock.lin`: On-disk format constants, `InodeKind`, dual-slot `Superblock` codec, and `BitmapState` block allocator with persistent bad-block skip list.
  - `src/metadata.lin`: Sharded `Inode` table codec (per-block CRC32C), `DirEntry` table codec, and VFS summary records (`FileStat`, `DirEntryInfo`, `DirProbe`, `PathParentInfo`).
  - `src/path.lin`: Zero-GC path validation (`ValidatePathComponent`, `ValidatePath`), canonical normalization (`NormalizePath`), and depth helpers (`PathDepth`).
  - `src/fs.lin`: Power-loss atomic dual-slot COW core (`FsBare`: `Format`, `Mount`, `Sync`, `MarkBadBlock`, and transaction commit).
  - `src/fs_resolve.lin`: Multi-level nested path resolution helpers (`Exists`, `IsDir`, `IsFile`, `ResolveInodeId`, `StatByInode`, `ResolveParentInfo`, `SyncFile`).
  - `src/fs_dir.lin`: Directory and namespace operations (`Stat`, `ListDir`, `ListDirAt`, `ReadDirCount`, `ProbeDir`, `ReadDirPacked`, `Mkdir`, `MkdirAll`, `CreateFile`, `Rename`, `Unlink`).
  - `src/fs_file.lin`: Regular file COW I/O operations (`WriteFile`, `ReadFile`, `Truncate`).
- **Hosted Adapter (`@file:When(BuildTarget.HAS_FS)`)**:
  - `src/host_storage.lin`: Bridges `lin-community/storage` (`storage.PageIo` and `storage.FilePageIo`) to `fs-bare`'s `BlockDevice` trait (`PageIoBlockDevice[P]` and `OpenHostFileBlockDevice`), keeping the core 100% `--bare` compatible while reusing `storage` on hosted OS targets.

## Features

- **Dual-Slot Atomic COW Superblocks**: Blocks `0` and `1` alternate on every commit with monotonically increasing generation counters and trailing CRC32C checksums. New data and metadata blocks are always allocated into strictly disjoint free blocks and `Sync`ed before toggling the inactive superblock slot.
- **End-to-End CRC32C Integrity**: Superblocks, bitmap/bad-block tables, inode shards, directory tables, and every individual 4 KiB file data block carry CRC32C checksums. `Mount` automatically falls back to the alternate superblock slot if the newest slot or any referenced metadata block is torn or bit-flipped.
- **Bitmap Block Allocator & Bad-Block Skip List**: Tracks up to `30,432` 4 KiB blocks and `64` persistent bad-block entries (`MarkBadBlock`, `IsBadBlock`, `BadBlockCount`); the allocator skips bad blocks permanently.
- **PAL-47-Aligned VFS Operations**:
  - Full directory tree & file lifecycle: `Format`, `Mount`, `Sync`, `SyncFile`, `Mkdir`, `MkdirAll`, `CreateFile`, `WriteFile`, `ReadFile`, `Truncate`, `Rename` (atomic POSIX replacement with cycle & type checks), `Unlink`, `Stat`, and `StatByInode`.
  - Multi-level path resolution & normalization: `ValidatePathComponent`, `ValidatePath`, `NormalizePath`, `PathDepth`, `Exists`, `IsDir`, `IsFile`, `ResolveInodeId`, and `ResolveParentInfo` with strict overflow-safe bounds checks (rejecting `.`, `..`, NUL bytes, non-absolute paths, and components `> 52` bytes).
  - PAL `readdir` probe/fill contract: `ListDir`, paginated `ListDirAt`, `ReadDirCount`, `ProbeDir`, and two-phase `ReadDirPacked` (probe required byte length with empty slice, then fill delimited names).
- **Power-Loss Crash Verification**: Verified with 1,000 randomized power-loss & torn-write crash-recovery rounds plus deterministic fault-injection sweeps across `Rename`, `MkdirAll`, dual-slot metadata corruption fallback, and minimal 16-block full-volume boundaries with zero block leaks and 100% metadata/data integrity.

## Usage

```toml
[dependencies]
fs_bare = { pkg = "lin-community/fs-bare", version = ">=0.2.0" }
```

```lin
import fs_bare

fun BareSmoke(backing: Slice[U8]) -> I64 ! fs_bare.FsError {
	var dev = try fs_bare.MemoryBlockDevice.New(backing, fs_bare.FS_BLOCK_SIZE)
	var fs = try fs_bare.FsBare.Format(var dev)
	_ = try fs.MkdirAll(var dev, b"/etc/app")
	_ = try fs.CreateFile(var dev, b"/etc/app/init.tmp")
	_ = try fs.WriteFile(var dev, b"/etc/app/init.tmp", 0, b"mode=bare")
	try fs.Rename(var dev, b"/etc/app/init.tmp", b"/etc/app/init.cfg")
	try fs.Sync(var dev)

	var out: Array[U8, 16] = Array.Zero()
	let mounted = try fs_bare.FsBare.Mount(dev)
	mounted.ReadFile(dev, b"/etc/app/init.cfg", 0, out.AsSlice())
}
```

## Benchmarks

Measured with `lin bench --opt speed --samples 5 --time 200ms .` on `aarch64-macos` (`Lin 0.22.0-rc.1`):

| Benchmark | `0.1.0` Baseline | `0.1.1` Optimized | Speedup | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchFsBareCrc32cBlock` | `9.2 us` (`423.7 MB/s`) | **`6.7 us`** | **1.37×** | **`585.9 MB/s`** | `0 B` | `0` |
| `BenchFsBareWriteRead4K` | `86.0 us` (`90.8 MB/s`) | **`56.1 us`** | **1.53×** | **`139.2 MB/s`** | `0 B` | `0` |

## Cross-Target Verification

Passes `lin check --deny-warnings` across:
- `--bare` (freestanding)
- `--bare --target aarch64-none`
- `--bare --target riscv64-none`
- `native --include-tests`
- `--target x86_64-linux`
- `--target wasm32-wasi`

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).

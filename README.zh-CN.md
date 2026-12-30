# fs-bare

[English](README.md) | 简体中文

零 GC、100% 安全纯 Lin 实现的裸机写时复制（COW）块文件系统，面向无操作系统内核（`--bare`、`aarch64-none`、`riscv64-none`）、嵌入式块存储以及宿主环境设计。要求 Lin `>=0.22.0`。

## 架构与零重复分层

- **核心层（`@file:NoGC`，通过 `--bare` 编译，零外部依赖）**：
  - `src/device.lin`：零依赖 `BlockDevice` DIP 契约（`BlockSize`、`BlockCount`、`ReadBlock`、`WriteBlock`、`Sync`），内置确定性掉电/损坏故障注入设备 `MemoryBlockDevice`（支持 `FailAfterNWrites`、`FailAfterNWritesTorn`、`FailNextSync`、`CorruptByte`）。
  - `src/crc32c.lin`：100% 安全、零分配的 Slicing-by-8 Castagnoli CRC32C（RFC 3720 / iSCSI，8×`Array[U32, 256]` 共 8 KiB `.rodata` 查表）。
  - `src/core.lin`：超级块、分配位图与坏块跳过表、分片 Inode 表（含逐块 CRC32C）及目录项表编解码。
  - `src/fs.lin`：掉电原子双槽位 COW 文件系统核心（`FsBare`）。
- **宿主适配层（`@file:When(BuildTarget.HAS_FS)`）**：
  - `src/host_storage.lin`：将 `lin-community/storage`（`storage.PageIo` 与 `storage.FilePageIo`）桥接至 `fs-bare` 的 `BlockDevice` 契约（`PageIoBlockDevice[P]` 与 `OpenHostFileBlockDevice`），在宿主平台复用 `storage` 而不破坏 `--bare` 兼容性。

## 特性

- **双槽位原子 COW 超级块**：块 `0` 与块 `1` 在每次提交时交替写入，附带单调递增版本号与尾部 CRC32C 校验。新数据块与新元数据块始终分配至与当前已提交快照完全不相交的空闲块，先 `Sync` 落盘后再切换非活跃超级块槽位。
- **端到端 CRC32C 校验**：超级块、位图/坏块表、Inode 分片、目录表以及每个 4 KiB 文件数据块均受 CRC32C 保护。若最新超级块或其引用的任意元数据块遭遇撕裂写或比特翻转，`Mount` 自动回退到另一有效槽位。
- **位图块分配器与坏块跳过表**：单块位图管理最多 `30,432` 个 4 KiB 块与 `64` 条持久化坏块记录（`MarkBadBlock`、`IsBadBlock`、`BadBlockCount`），分配器永久跳过已标记坏块。
- **目录树与文件操作**：完整支持 `Format`、`Mount`、`Mkdir`、`CreateFile`、`WriteFile`、`ReadFile`、`Truncate`、`Unlink`、`ListDir` 与 `Stat`，具备防溢出边界检查与严格路径校验（拒绝 `.`、`..`、NUL 字节及非绝对路径）。
- **掉电崩溃恢复验证**：通过 1,000 轮随机掉电、撕裂写与 Sync 故障注入崩溃恢复测试，与参考模型逐字节比对 100% 一致，零块泄漏。

## 使用示例

```toml
[dependencies]
fs_bare = { pkg = "lin-community/fs-bare", version = ">=0.1.1" }
```

```lin
import fs_bare

fun BareSmoke(backing: Slice[U8]) -> I64 ! fs_bare.FsError {
	var dev = try fs_bare.MemoryBlockDevice.New(backing, fs_bare.FS_BLOCK_SIZE)
	var fs = try fs_bare.FsBare.Format(var dev)
	_ = try fs.Mkdir(var dev, b"/etc")
	_ = try fs.CreateFile(var dev, b"/etc/init.cfg")
	_ = try fs.WriteFile(var dev, b"/etc/init.cfg", 0, b"mode=bare")

	var out: Array[U8, 16] = Array.Zero()
	let mounted = try fs_bare.FsBare.Mount(dev)
	mounted.ReadFile(dev, b"/etc/init.cfg", 0, out.AsSlice())
}
```

## 基准测试

在 `aarch64-macos`（`Lin 0.22.0-rc.1`）下运行 `lin bench --opt speed --samples 5 --time 200ms .` 实测结果：

| Benchmark | `0.1.0` 基线 | `0.1.1` 优化后 | 加速比 | 吞吐量 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchFsBareCrc32cBlock` | `9.2 us` (`423.7 MB/s`) | **`6.7 us`** | **1.37×** | **`585.9 MB/s`** | `0 B` | `0` |
| `BenchFsBareWriteRead4K` | `86.0 us` (`90.8 MB/s`) | **`56.1 us`** | **1.53×** | **`139.2 MB/s`** | `0 B` | `0` |

## 跨目标验证

以下目标均通过 `lin check --deny-warnings`：
- `--bare`（裸机无运行时）
- `--bare --target aarch64-none`
- `--bare --target riscv64-none`
- `native --include-tests`
- `--target x86_64-linux`
- `--target wasm32-wasi`

## 许可证

采用 Apache License 2.0 许可协议，详见 [LICENSE](LICENSE)。

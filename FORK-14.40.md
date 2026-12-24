# ps5debug-NG — Firmware 14.40 / 14.42 port

This is a **fork** of [Pharaoh2k/ps5debug-NG](https://github.com/Pharaoh2k/ps5debug-NG)
that adds support for **PS5 firmware 14.00 – 14.42** (the upstream project stops
at 13.60). Everything else is unchanged.

It is **not** an official release and is **not affiliated** with the original
authors. It is published under **GPL-3.0**, the same license as upstream, with
the source included (that is what the license requires for a modified binary).

## Credits (unchanged from upstream)

- **Pharaoh2k** — author and maintainer of ps5debug-NG.
- **OSR (OpenSourcereR)** — original author.
- Inspired by **Ctn**'s `ps5debug 1.0b5` (wire-compatible).
- Firmware 14.x kernel offsets taken from the upstream
  [ps5-payload-dev/sdk](https://github.com/ps5-payload-dev/sdk).

## What changed

Only firmware-dispatch tables were touched. **23 inserted lines across 3 files**,
no behavioural changes to any existing firmware. The firmware group added is
`14.00, 14.10, 14.20, 14.22, 14.23, 14.40, 14.42`.

### 1. `ps5-payload-sdk/crt/kernel.c` — kernel offsets (the important one)

Added the 14.x case to the per-firmware kernel-address switch. Values are the
official ones from the upstream SDK:

```c
case 0x14000000:
case 0x14100000:
case 0x14200000:
case 0x14220000:
case 0x14230000:
case 0x14400000:
case 0x14420000:
    KERNEL_ADDRESS_TEXT_BASE        = KERNEL_ADDRESS_DATA_BASE - 0x0CE0000;
    KERNEL_ADDRESS_ALLPROC          = KERNEL_ADDRESS_DATA_BASE + 0x28D9EA0;
    KERNEL_ADDRESS_SECURITY_FLAGS   = KERNEL_ADDRESS_DATA_BASE + 0x0DA4064;
    KERNEL_ADDRESS_ROOTVNODE        = KERNEL_ADDRESS_DATA_BASE + 0x315B510;
    KERNEL_ADDRESS_BUS_DATA_DEVICES = KERNEL_ADDRESS_DATA_BASE + 0x20A8878;
    KERNEL_OFFSET_VMSPACE_P_ROOT    = 0x1d0;
    KERNEL_ADDRESS_PRISON0          = kernel_get_ucred_prison(0);
    break;
```

### 2. `installer/source/main.c` — kpatch (debug-settings byte)

```c
case 0x14000000u: case 0x14100000u: case 0x14200000u:
case 0x14220000u: case 0x14230000u:
case 0x14400000u: case 0x14420000u:   /* 14.00 14.10 14.20 14.22 14.23 14.40 14.42 */
    patch_addr = kbase + 0xDA4088ULL;  /* SECURITY_FLAGS (0xDA4064) + 0x24 */
    fw_label = "FW 14.x";
    break;
```

The `0xDA4088` value is derived the same way every other family's kpatch is:
`SECURITY_FLAGS offset + 0x24` (verified against the 11.x / 12.x / 13.x rows).

### 3. `debugger/source/kern_dbreg.c` — kernel debug-register path

```c
case 0x14000000u: case 0x14100000u: case 0x14200000u: case 0x14220000u:
case 0x14230000u: case 0x14400000u: case 0x14420000u:
    return true;
```

All other firmware checks in the code are threshold-based (`>= version`) and
already covered 14.x without changes.

The full diff is in [`FORK-14.40.patch`](FORK-14.40.patch).

## Testing

- **Builds clean** against the ps5-payload-sdk toolchain.
- **Verified live on a real PS5 running firmware 14.40**: the payload loads,
  reports `Firmware: 14.40`, and `proc_list` returns a coherent process list
  (86 processes, all with readable names such as `SceShellCore`, `eboot.bin`),
  which exercises the new `ALLPROC` / proc-field offsets through real kernel
  reads. This confirms the 14.40 kernel offsets are correct.
- Features that write game/kernel memory were **not** exhaustively tested.
  Use at your own risk; back up saves.

## Build note (honest)

The ELF attached to the release was built with **Clang/LLD 21.1.8**, not the
project's pinned **18.1.8**, and carries a non-release build fingerprint. It is
functionally correct but is **not** the byte-reproducible official release
binary. To reproduce the canonical build, use the toolchain in the upstream
README.

## Build it yourself

See the upstream [README](README.md). In short: the ps5-payload-sdk toolchain,
then `make -C debugger` and `make -C installer` (or `./build.sh` on the
supported host). The resulting `installer/build/ps5debug-NG.elf` is the payload.

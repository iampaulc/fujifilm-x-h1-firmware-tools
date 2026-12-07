# Fujifilm X-H1 Firmware Tools

Companion repository for **Fujifilm X-H1** (`FWUP0015.DAT`, v2.15) unpacked with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware).

## Firmware Info

- **File**: `FWUP0015.DAT` (54,407,600 bytes / `0x33e31b0`)
- **Container Type**: Type 6 (`Payload Offset: 0x27c`, header version `2.21`, release `v2.15`)
- **SHA-256**: `98187635e5b3e8356fbd9ad91d2d9b45863f2b451d8ce04f3a418d06e99646d0`
- **Integrity Sums**: 4/4 present Type-6 checksums verified (`image`, `table`, `segment-a`, `segment-b`; `trailer` unused `0xffffffff`)
- **Support Status**: `FULL` (Method-4 decompress/recompress + Type-6 reseal)

## Method-4 Streams

| Stream | Offset | Packed | Unpacked | Base | Size | Entry |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `stream_00_0x230274.bin` | `0x0230274` | `0x0290f03` | `0x059b7a4` | `0xb51000` | `0x59c000` | `0xd40870` |
| `stream_01_0x4d0274.bin` | `0x04d0274` | `0x042ea82` | `0x0796000` | `0x156d000` | `0x796000` | `0x157a020` |

## Usage

```bash
node open-camera-firmware.mjs info FWUP0015.DAT
node open-camera-firmware.mjs unpack FWUP0015.DAT unpacked/
```

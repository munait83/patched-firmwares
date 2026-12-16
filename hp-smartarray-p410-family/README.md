# HP Smart Array P410 family — mixed SAS HDD/SSD patch

Firmware for the HP Smart Array **P212, P410, P410i, P411, P711m, P712m, P812** RAID
controllers (CP027483, firmware 6.64, July 2015), patched to accept **SAS HDD and SAS
SSD drives in the same array**.

The controller image is a 4 MB little-endian MIPS32 binary. In the `set_cfg` handler
(array creation), each drive is classified and compared against the array's stored mix
class; a mismatched drive was dropped from the selection, failing the whole operation.

## Details

| | |
|---|---|
| Device / controller | HP Smart Array P212, P410, P410i, P411, P711m, P712m, P812 |
| Source package | `hp-firmware-smartarray-14ef73e580-6.64-2.i386.rpm` (HP CP027483) |
| Original firmware version | 6.64 (build 6.64-2, 2015-07-10) |
| Architecture | MIPS32 little-endian, position-independent, linked at `0x9fc00000` |
| Patch summary | 8 bytes changed: new all-SAS arrays are assigned mix class 8 (SAS-any, HDD+SSD) instead of 3/6; the reject branches in class 3 (SAS HDD pool) and class 6 (SAS SSD pool) are neutralized |
| Patch effect | SAS HDD and SAS SSD can be combined in one array, in any order, including expanding pre-existing arrays |
| Unchanged | SAS/SATA separation (mixing SATA into a SAS array still rejected), RAID levels, cache logic, everything else |
| Verification | All 4 sites disassembled after patching; package digests recomputed (FILEMD5S, header+payload MD5, size tags); payload extracted back from both packages and verified byte-identical to `firmware/firmware.bin` |
| Hardware tested | None available — verify on one array before production use |

### Mix classes (as patched)

| Class | Meaning | Accepted media after patch |
|---|---|---|
| 2 | SATA HDD pool | SATA HDD only |
| 3 | SAS HDD pool | SAS HDD **and SAS SSD** |
| 5 | SATA SSD pool | SATA SSD only |
| 6 | SAS SSD pool | SAS SSD **and SAS HDD** |
| 8 | SAS-any pool | any SAS drive (assigned to all new SAS arrays) |

### Changed bytes (offsets in `firmware.bin`)

| File offset | Original | Patched | Instruction |
|---|---|---|---|
| `0x115ed8` | `06 00 0e 34` | `08 00 0e 34` | `ori $t6,$zero,6` → `ori $t6,$zero,8` (new SAS SSD array → class 8) |
| `0x115ee8` | `03 00 18 34` | `08 00 18 34` | `ori $t8,$zero,3` → `ori $t8,$zero,8` (new SAS HDD array → class 8) |
| `0x115f60` | `0a 00 d8 11` | `00 00 00 00` | `beq $t6,$t8,fail` → `nop` (class 3 stops rejecting SSDs) |
| `0x11602c` | `0a 00 d8 15` | `00 00 00 00` | `bne $t6,$t8,fail` → `nop` (class 6 stops rejecting HDDs) |

## Files

| File | Description | MD5 | SHA-256 |
|---|---|---|---|
| `firmware/firmware.bin` | Patched controller firmware (standalone) | `461f8edd73b02c1beaadd1c11c544f5c` | `f7144815398b4316a41574137f3c36af396d8eb06956fa9925dc5a570f7ab22a` |
| `packages/hp-firmware-smartarray-14ef73e580_6.64-2_mixedpool_i386.deb` | Debian package (patched firmware + vendor flashing tools) | `0ee3ae77bcf5c6d6762e94ae81fe5e55` | `91f777d75aff62f2ad7d3d5ae81e42a8b17c86b4708fc86c042b9ffdf375fb39` |
| `packages/hp-firmware-smartarray-14ef73e580-6.64-2-mixedpool.i386.rpm` | RPM package (same content) | `82692951dd07fba4824c0e863598687d` | `f21a59f18c8ba3aca27eed85ce56b5538a7945d1571c81d8fcf86925f277c6e4` |

Original `firmware.bin` MD5 for reference: `885f0d12911c2f03c7a0e532cd13826f`.

## Installation (Debian)

```sh
sudo dpkg -i packages/hp-firmware-smartarray-14ef73e580_6.64-2_mixedpool_i386.deb
# then flash, interactively:
/usr/lib/i386-linux-gnu/hp-firmware-smartarray-14ef73e580-6.64-2/hpsetup
```

The flasher is a 32-bit x86 binary; on amd64 install the i386 runtime first
(`dpkg --add-architecture i386 && apt update && apt install libc6:i386`).

## Caveats

- The vendor's embedded RSA signature on the packages is invalidated by the patch
  (it cannot be re-signed); file and payload digests were recomputed and are valid.
  The flashing tools do not check the signature.
- Flash only with the controller idle; power loss mid-flash can brick the card.
- Not tested on physical hardware — validate with a non-critical array first.

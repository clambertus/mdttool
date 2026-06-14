# MDTTool

MDTTool is a simple multiplatform Python tool for manipulating CF card images
for the Reactive Micro MicroDrive/Turbo card for the Apple II family.

It is written in Python 3 and licenced under GPL v3.

## Usage

There are four use cases for the tool at the current time:

  1. Display MicroDrive/Turbo partition table in human-readable format.
  2. Take a CF card image (or raw CF card device) and extract all the
     partitions as disk images.
  3. Take a list of disk images and construct a MicroDrive/Turbo disk image
     (or write directly to the raw CF card device.)
  4. Install (or remove) the on-card **boot selector** -- a menu that lists
     every volume and lets you pick one at boot, set a persistent default,
     hide volumes, and auto-boot on a timer.

```
Usage:
  mdttool [-haxl] [-C nnnn] [-H nn] [-S nn] [-D mode] [-o outputfile] inputfile [inputfile2...]

  -h       Show this help
  -a       Assemble CF Card image from list of .PO disk images
  -x       eXplode a CF Card image into constituent partitions
  -l       Display partition table
  -C  nnnn Set number of cylinders (when assembling new image)
  -H  nn   Set number of heads (when assembling new image)
  -S  nn   Set number of sectors (when assembling new image)
  -D  mode DMA mode (when assembling new image)
           mode can be off, iie, gsrom01, gsrom03

  Boot selector (operates in place on an existing MDT image/device):
  -I       --install-bootsel  Install selector (backs up LBA1 to
                              <image>.lba1.bak; writes LBA1/2-9/16 only)
  -R       --restore-bootsel  Remove it; restore LBA1 from backup or stock
  -T  nn   --timer nn         Autoboot countdown seconds (0=off)
  -f       --force            Overwrite existing backup / claim blocks
```

## Display Partition Table

The `-l` flag is used to display the partition table embedded in a
MicroDrive/Turbo CF card image.

For example:
```
$ mdttool -l cf-card.img 

MicroDrive/Turbo Partition Table

  Cylinders:   995
  Heads:       16
  Sectors:     63
  GS ROM Vers: 0

  #    Start      End   Length
  1      256    65790    65535
  2    65791   131325    65535
  3   131326   196860    65535
  4   196861   696892   500032

```

## Explode a CF Card Image into .PO Disk Images

Each partition will be written to a separate file in the current working
directory.

For each partition, `mdttool` checks if the filesystem is HFS (whuch can
be easily identified).  If the filesystem is not HFS it is assumed to be
ProDOS format.  For both HFS and ProDOS the tool extracts the volume
name and uses for the filename.

For example:
```
$ ~/Personal/Development/mdttool/mdttool -x cf.img 
** Partition 1 ProDOS Volume 'SYSTEM.6.0.4'
Writing 33553920 bytes to SYSTEM.6.0.4.po
** Partition 2 ProDOS Volume 'H1'
Writing 33553920 bytes to H1.po
** Partition 3 HFS Volume 'GNO'
Writing 33553920 bytes to GNO.hfs
** Partition 4 HFS Volume 'GS.Apps'
Writing 402653184 bytes to GS.Apps.hfs
```

## Assemble a CF Card Image from a list of .PO Disk Images

This command builds a MicroDrive/Turbo partition table from scratch.

The partition table embeds the physical drive parameters - the number of
cylinders, heads and sectors.  It also encodes the setting for the DMA
mode (off, Apple //e, Apple IIgs ROM01 or Apple IIgs ROM03.)

When creating a new CF card image in this way, MDTTool will use the
hard-coded defaults for cylinders, heads, sectors and GS ROM version.  These
defaults were copied from typical 512MB CF card.

You can override these with the `-C`, `-H`, `-S` and `-D` command line
options.  The heads always seems to be set to 16 and the number of sectors
to 63.  However the number of cylinders depends on the size of the CF card
in question.

For example:
```
$ mdttool -a -o new-cf.img partition1.po partition2.po partition3.po partition4.po 
  Reading partition1.po ...
  Reading partition2.po ...
  Reading partition3.po ...
  Reading partition4.po ...
New CF card image created in new-cf.img
```

Another example, overriding the number of cylinders and setting the DMA mode
for the Apple //e:
```
$ mdttool -a -D iie -C 32000 -o new-cf.img partition1.po partition2.po partition3.po partition4.po 
  Reading partition1.po ...
  Reading partition2.po ...
  Reading partition3.po ...
  Reading partition4.po ...
New CF card image created in new-cf.img
```

## Boot Selector

The boot selector replaces the MicroDrive/Turbo's stock "hold Open-Apple and a
number" boot method with an on-screen menu of every volume on the card.  At
boot it shows the card geometry and DMA mode, the named volumes with their
filesystem type and size, a highlighted selection bar, a `*` on the default
volume, and an optional auto-boot countdown:

![Boot selector](docs/bootsel-default.png)

It runs entirely from the CF card -- no firmware or EPROM change -- and is
slot-independent, so the same card works in any slot.

### Reading the display

The header line summarises the card:

```
MICRODRIVE/TURBO   995/16/63 DMA:R03
```

`995/16/63` is the card's CHS geometry -- **cylinders / heads / sectors** -- as
recorded in the partition table (the same values `mdttool -l` reports and the
`-C` / `-H` / `-S` options set).  `DMA:R03` is the configured DMA mode -- `IIE`,
`R01`, `R03` (Apple IIgs ROM 01 / ROM 03) or `OFF` -- matching the `-D` option.

Each volume row looks like:

```
*4 /MD.PRODOS           P     31M  OFF
```

| Field        | Meaning                                                      |
|--------------|-------------------------------------------------------------|
| `*`          | Marks the default (auto-boot) volume; blank otherwise       |
| `4`          | Volume index (`1`-`9`, then `A`-`G`)                        |
| `/MD.PRODOS` | Volume name, read from the volume's directory header        |
| `P`          | Filesystem type: **`P` = ProDOS, `H` = HFS**, `?` = unknown |
| `31M`        | Volume size in megabytes                                     |
| `OFF`        | Shown when the volume is hidden (see Space, below)          |

### Keyboard controls

| Key       | Action                                               |
|-----------|------------------------------------------------------|
| Up / Down | Move the selection bar                               |
| Return    | Boot the highlighted volume                          |
| `D`       | Set the highlighted volume as the default (`*`)      |
| Space     | Hide / show the highlighted volume (`OFF` = hidden)  |
| any key   | Resets the auto-boot countdown                       |

Hidden volumes are not auto-booted and are removed from the volume list the OS
sees.  The default volume, the hidden flags and the timer all persist on the
card.

![Selector with a default, hidden volumes and a 45-second countdown](docs/bootsel-features.png)

### Installing

`-I` / `--install-bootsel` installs the selector onto an existing MDT image or
raw CF device, in place.  It writes only the blocks it needs and **backs the
original boot block up to a host-side sidecar file** (`<image>.lba1.bak`) -- it
never stores backups on the card:

```
$ mdttool -I cf.img
Backed up current LBA 1 -> cf.img.lba1.bak
Installed boot selector: LBA1=boot1, LBA2-9=browser, LBA16=MDTSEL
```

Before writing it scans its target blocks and refuses if any hold unexpected
data (use `-f` / `--force` to override).  Re-installing is idempotent and keeps
the original backup.

### Setting the auto-boot timer

`-T nn` / `--timer nn` sets the auto-boot countdown in seconds (`0` disables it;
max 255).  When the timer expires with no key pressed, the default volume boots;
any key press resets the countdown.

```
$ mdttool -T 45 cf.img          # 45-second countdown
$ mdttool -T 0  cf.img          # disable the timer
```

### Removing

`-R` / `--restore-bootsel` removes the selector: it restores the original boot
block from the sidecar backup (or, if none is present, the stock boot block
built into mdttool) and clears the selector's blocks, returning the card to its
stock boot behaviour.

```
$ mdttool -R cf.img
Restored LBA 1 from backup cf.img.lba1.bak; cleared browser (LBA2-9) and MDTSEL (LBA16).
```

### Assemble and install in one step

In assemble mode, add `-I` (or just `-T nn`) to install the selector on the new
image in the same command:

```
$ mdttool -a -I -T 45 -D gsrom03 -o cf.img *.po
```

This assembles `cf.img` from the `.po` volumes, installs the selector and sets a
45-second timer.

### On-card layout

The selector lives in the MDT reserved area.  Volumes start at block 256, so
these blocks are otherwise unused:

| Block(s) | Contents                                                          |
|----------|-------------------------------------------------------------------|
| LBA 0    | MDT config / partition table (unchanged; byte `0x1A` = default vol) |
| LBA 1    | `boot1` bootstrap (replaces the stock boot block)                 |
| LBA 2-9  | `browser` -- the selector program                                 |
| LBA 16   | `MDTSEL` state block                                              |

The `MDTSEL` block (`"MDTS"` magic) holds the persistent selector state:

| Offset | Field                                          |
|--------|------------------------------------------------|
| 0-3    | magic `"MDTS"`                                  |
| 4      | version (1)                                     |
| 5      | auto-boot seconds (0 = off)                     |
| 16..   | one byte per volume: 1 = visible, 0 = hidden    |

### Rebuilding the embedded selector blobs (developers)

The `boot1` and `browser` programs (the on-CF boot selector — *not* the card's
firmware, which is unchanged) are embedded in `mdttool` as base64 (the
`BOOTSEL BLOBS` block).  After rebuilding the 6502 sources, refresh them with:

```
$ ./gen_blobs.py     # reads ../../disassembly/bootsel/{boot1,browser}.bin
```



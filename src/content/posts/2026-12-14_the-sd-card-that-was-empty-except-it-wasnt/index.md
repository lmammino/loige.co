---
title: "The SD card that was empty... except it wasn't"
slug: the-sd-card-that-was-empty-except-it-wasnt
subtitle: 'How Claude Code recovered the missing audio for an episode of AWS Bites and I ended up learning how FAT32 works'
date: 2026-12-14T11:44:04.000Z
header_img: ./the-sd-card-that-was-empty-except-it-wasnt.jpg
status: published
tags:
  - macos
  - shell
  - filesystems
  - python
  - ai
description: "My Mac showed an empty SD card, but the Zoom H6 could see 44 minutes of audio. Here's how Claude Code and a Python script recovered both WAV files on macOS."
---

What happened in Vegas didn't stay in Vegas (thankfully)! 😅

It nearly did, though. I had less than an hour to get 44 minutes of podcast audio off an SD card that looked completely empty on my Mac.

One of the highlights of this year's AWS re:Invent in Las Vegas was that I finally got to meet [Will Farrell](https://github.com/willfarrell), the maintainer of [Middy.js](https://middy.js.org/), in person!

Just to give you an idea of how long we have been working together, [here's me thanking Will for helping me out with Middy back in April 2020](/middy-1-is-here/#looking-for-help). It took us more than 6 years to get into the same room!

Now, one of the really cool things that AWS made available to AWS Heroes and Community Builders at re:Invent was a fully equipped podcast studio. You could book the room for an hour and record your own podcast. So Will and I thought, what better opportunity to record an episode of [AWS Bites](https://awsbites.com) about Middy?

Here's [the episode](https://www.youtube.com/watch?v=mC6f5dwzFvg), in case you are curious:

<div style="position: relative; padding-bottom: 56.25%; height: 0; margin-bottom: 2em;">
<iframe style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" src="https://www.youtube.com/embed/mC6f5dwzFvg" title="AWS Bites 156. The Past, Present and Future of Middy.js with Will Farrell" loading="lazy" allowfullscreen></iframe>
</div>

The fact that you can actually _hear_ us in this video is pretty much the biggest spoiler I could give you for the rest of this article... 🤓

## Why did the SD card look empty on my Mac?

The studio came equipped with a [Zoom H6](https://zoomcorp.com/en/us/handheld-recorders/handheld-recorders/h6-audio-recorder/). If you have never seen one before, it's this little contraption:

![A Zoom H6 portable audio recorder with microphone cables plugged into both sides and four individual gain knobs on the front](./zoom-h6.jpg)

<small>Photo: <a href="https://www.flickr.com/photos/mujitra/49407670621/">ZOOM H6.</a> by MIKI Yoshihito (<a href="https://creativecommons.org/licenses/by/2.0/">CC BY 2.0</a>).</small>

The cool thing about the H6 is that you can plug multiple microphones into it and record from all of them at the same time. In our case, we had one microphone each and the H6 was recording **a separate, high-quality WAV file for each microphone** onto an SD card.

Why would you want to do that? Well, let's say I get a bit too excited talking about JavaScript and I end up being a lot louder than Will. When editing the episode I can turn down the volume on my track without affecting Will's!

Plus, having a microphone each means we can both speak nice and close to the mic. You generally get much better audio that way, with less echo and less background noise.

At the end of the recording we got 2 SD cards, one with the video and one with the audio. We had an hour to copy everything over and give the cards back.

I plugged the first card into my Mac and copied the video over. But once I plugged in the second card, **I couldn't see a single file**!

Now, if you put the very same card back into the Zoom H6, you could see the recording, both tracks and all 44 minutes of it!

So the good news was that the recording was there. The bad news was that I couldn't figure out how to copy it over to my Mac and the clock was ticking!

I spent a good bit of time googling and trying all sorts of things, without much luck. At some point, realising that I was running out of time, I fired up Claude Code, explained what was going on and asked, more or less:

> Can you fix this, please? **MAKE NO MISTAKES**

And it did! I was honestly quite impressed with how quickly an LLM managed to recover both tracks, especially considering how little time I had left.

But I have to say that Claude was also being a bit mysterious about the whole thing. I had the 2 WAV files on my Mac and I still had absolutely no idea how the hell they got there!

The one bit I did understand was that Claude had asked me to create a **disk image**, i.e. a byte-for-byte copy of the entire SD card saved as a single file on my Mac. I had to run that command myself (more on how that works in a bit).

Now, here's what puzzled me. The SD card looked empty in Finder. When I mounted the disk image, it looked just as empty. So how on earth did Claude manage to get 2 WAV files out of it?! 🤔

I had to go back and ask Claude a few times to give me the full breakdown of what it had done, including the commands, their output and the code it had written along the way.

![Anakin, with the Claude Code logo on his forehead, says “I got both WAV files back.” Padmé asks “You used a recovery tool, right?” Anakin stares silently. “RIGHT?!”](./you-used-a-recovery-tool-right.jpg)

It turns out there's quite a bit to learn here about how macOS deals with storage devices and how a filesystem like FAT32 works. At least, there was for me! So let's go through the whole thing together.

> **In a rush?** If your SD card looks empty too, don't format it or try to repair it. Start by [identifying the disk](#can-my-mac-see-the-sd-card), then [make a copy of the entire card](#how-do-you-copy-files-you-cant-see) so you can investigate without risking the original.

## Can my Mac see the SD card?

You might be thinking _"You just told me you could see the card and it was empty!"_ Well, by the time I got Claude involved, the Mac couldn't even see the card anymore...

### Listing the disks with `diskutil list`

```bash
diskutil list external
```

If you have ever used the Disk Utility app on macOS, `diskutil` is pretty much the command-line equivalent. The `list` subcommand lists the disks that macOS knows about and, for each disk, its partitions. With `external` we are restricting the list to external disks.

In my case there was nothing there. You can also drop `external` to get the full list, including your internal disk and any virtual disks. This is quite handy if you are not sure which one is your SD card. Compare the output before and after plugging it in and see what shows up.

### Inspecting the card readers with `system_profiler`

```bash
system_profiler SPCardReaderDataType SPUSBDataType
```

`system_profiler` gives you a ridiculous amount of information about the hardware and software on your Mac. Here we are asking for just 2 sections of the report: the card reader and the devices connected over USB.

Why do we care about USB? Well, I had 2 SD card readers available to me: the one built into the Mac and one on a USB hub. macOS could see both readers, but neither was reporting a card. The link speed on the built-in one was `Off`.

> Depending on your version of macOS, the USB section might be called `SPUSBHostDataType`. You can use `system_profiler -listDataTypes` to print the list of section names available on your machine.

I moved the card to the built-in reader and, lo and behold, this time the card showed up!

### What's the difference between `disk4` and `disk4s1`?

Here's a simplified version of what you would see in the output of `diskutil list` for a card like mine:

```text
/dev/disk4 (external, physical):
   #:                       TYPE NAME          SIZE       IDENTIFIER
   0:     FDisk_partition_scheme              *31.3 GB    disk4
   1:                 DOS_FAT_32 NO NAME       31.3 GB    disk4s1
```

There are 2 things here that look suspiciously similar in size:

- `/dev/disk4` represents the **entire device**, i.e. the SD card. The very beginning of this particular disk contains a partition table that tells us which portions of the disk are allocated to which partitions.
- `/dev/disk4s1` is the **first partition** (the `s` stands for _slice_). In this case there's only one partition and it takes up pretty much the entire card. This is where our FAT32 filesystem lives.

When macOS _mounts_ the filesystem, it makes its content available at a particular path. In my case this was `/Volumes/NO NAME` (a very appropriate name, as we'll find out later on 😜).

So what's the practical difference? Let's say I want to read the first 512 bytes of the SD card. If I read from `/dev/disk4`, I get the sector containing the partition table. If I read from `/dev/disk4s1`, I skip straight to the beginning of the partition and get the FAT32 boot sector instead.

And `/Volumes/NO NAME`? That's a directory! When I open it in Finder, I'm asking macOS to interpret all those bytes for me and show me the files and folders it finds.

### Getting more information with `diskutil info`

```bash
diskutil info /dev/disk4s1
```

`info` gives us details about a specific disk or partition. Since we are interested in the filesystem, we are passing the identifier of the partition. You can also pass the mount point (`"/Volumes/NO NAME"`) if the volume is mounted.

Here's an example of what the output might look like (I've left out quite a few fields and rounded the numbers for readability):

```text
   Device Identifier:         disk4s1
   Device Node:               /dev/disk4s1
   Part of Whole:             disk4

   Volume Name:               NO NAME
   Mounted:                   Yes
   Mount Point:               /Volumes/NO NAME

   File System Personality:   MS-DOS FAT32

   Volume Total Space:        31.26 GB
   Volume Used Space:         470 MB
   Volume Free Space:         30.79 GB

   Volume Read-Only:          Yes
```

As you can see, macOS had mounted the volume read-only. But have a look at `Volume Used Space`...

Wait a second... That's almost **half a GB** of used space on an empty SD card!

Just for the fun of it, let's do the maths. How much space would we expect our recording to take up? Assuming we are recording uncompressed audio at 44.1 kHz and 16 bits per sample, for each microphone we have 44,100 samples per second, each taking up 2 bytes. So, for 44 minutes and 2 microphones:

```text
44,100 × 2 × 60 × 44 × 2 = 465,696,000 bytes
```

Of course, we can't tell what's taking up that space just by looking at these numbers, but that's pretty damn close, isn't it?

### Listing hidden files with `ls`

```bash
ls -la "/Volumes/NO NAME"
```

`ls` lists the content of a directory. `-l` gives us the long listing format (permissions, owner, size, etc.) and `-a` asks for _all_ the entries, including the ones starting with a dot that you wouldn't normally see in Finder. The quotes are there because we have a space in the path.

Other than `.` and `..`, the only thing showing up was `.Spotlight-V100`, a directory used by Spotlight to index the content of the volume.

Now, there's a little nuance to that word _all_. `ls` will happily show you all the entries **the filesystem driver gives it**. We'll come back to this in a moment.

## How do you copy files you can't see?

If we were to drag and drop the content of the card into a folder on my Mac we'd end up copying... well, nothing! But what if we copied the entire device, byte by byte, without even looking at the filesystem?

This was probably the most useful suggestion I got from Claude. As soon as I had that copy I could give the card back and spend as much time as I wanted trying to get the audio out of it.

Also, if you find yourself in a similar situation, the last thing you want to do is to start experimenting with the only copy of your data. Don't format or try to repair the card. If the device keeps disconnecting or you get read errors, stop. The following assumes you can reliably read the card.

### Unmounting a disk with `diskutil unmountDisk`

My card was already mounted read-only. If you are following along, before taking a copy I'd suggest unmounting all the volumes on the card:

```bash
diskutil unmountDisk /dev/disk4
```

This is a distinction I never really had to care about before. If you now look for `/Volumes/NO NAME` it won't be there anymore. But `/dev/disk4` is still there and we can read from it! We have unmounted the filesystems so that applications can't keep changing files while we copy the disk. We haven't _ejected_ the disk.

### Creating a disk image with `dd`

This is the command Claude asked me to run myself as it required elevated privileges.

> **Please don't blindly copy and paste this command!** `disk4` was my SD card. Double-check the identifier on your machine, even if you just unplugged the card and plugged it back in. Make sure the output is a **new file on a different disk** with enough room for the entire card. If you get `if` and `of` the wrong way around you could end up overwriting the very disk you are trying to recover!

```bash
sudo dd if=/dev/rdisk4 of="$HOME/zoom-h6-card.img" bs=4m status=progress
```

There's quite a bit going on in this one-liner, so let's break it down:

- `sudo` allows us to run the command as the superuser. We need permission to read the disk directly.
- `dd` copies data from an input to an output, one block at a time. It doesn't need to know anything about partitions, FAT32 or WAV files.
- `if` stands for _input file_. Yes, we can use a device as a file! And, if you are wondering where that extra `r` came from, `/dev/rdisk4` is the _raw_ interface to the same disk as `/dev/disk4`. It bypasses the block device buffer cache and can be significantly faster for this kind of sequential read.
- `of` stands for _output file_. In this case we are writing a regular file called `zoom-h6-card.img` in my home directory. If the file already exists, `dd` will truncate it.
- `bs` stands for _block size_. On macOS `4m` means 4 MiB (4 × 1,024 × 1,024 bytes) at a time. This is how much data we are asking `dd` to copy in one go. It has nothing to do with how FAT32 organises the data on the card.
- `status=progress` periodically tells us how much data we have copied so far. Quite useful when you have to give the card back in less than an hour!

The copy took a few minutes.

<details class="rabbit">
<summary>What does <code>dd</code> stand for?</summary>

By the way, at this point I got curious about where the name `dd` came from. I had used it before but somehow I had never questioned the name... Here's what I found!

Apparently there's a story that, since the command can _copy and convert_ data, it was originally called `cc`. But `cc` was already taken by the C compiler, so they just moved one letter down the alphabet and called it `dd`. Sounds plausible, right?

Well, someone asked about this on Usenet back in 2004 and [Dennis Ritchie himself replied](https://groups.google.com/g/alt.folklore.computers/c/HAWoZ8g-xYk/m/HDUVxwTVLKAJ): _"Spurious. dd was always named after JCL dd cards."_

In IBM's Job Control Language (JCL), `DD` stands for _Data Definition_. You'd use a `DD` statement to tell the system, for instance, which file a program should read from or write to.

And, in case you are wondering, yes, we're talking about actual punched cards! Can you spot `DDNAME` and `DD` in the top left corner?

![Yellow Brown Boveri punch card with printed guides for JCL EXEC and DD statements. DDNAME and DD appear just below STEPNAME and EXEC.](./brown-boveri-jcl-card.jpg)

<small>Scan from <a href="https://homepage.cs.uiowa.edu/~dwjones/cards/collection/i-jcl.shtml#BrownBoveri">Douglas W. Jones's collection of control cards</a> at the University of Iowa. This side has guides for <code>EXEC</code> and <code>DD</code> statements. The holes you see were actually punched from the <a href="https://homepage.cs.uiowa.edu/~dwjones/cards/collection/i-job.shtml#BrownBoveri">other side</a>!</small>

If you have a look at [the source code of `dd` in Version 5 Unix](https://www.tuhs.org/cgi-bin/utree.pl?file=V5/usr/source/s1/dd.c), you'll see that the rather unusual `if=` and `of=` syntax was already there in 1974!

Personally, given how easy it is to mix up `if` and `of`, I think the nickname _Disk Destroyer_ is a lot easier to remember! 😅

</details>

### Checking the size of the image with `stat`

```bash
stat -f '%z' "$HOME/zoom-h6-card.img"
```

`stat` gives you metadata about a file. On macOS you can use `-f` to specify the format of the output and `%z` to print just the file size in bytes.

In my case the image was **31,268,536,320 bytes**, exactly the size of the physical disk reported by `diskutil info /dev/disk4`. That's a useful sanity check after `dd` completes without errors. If you were expecting a file of about 470 MB, remember we have also copied all the _free space_!

### Ejecting the SD card with `diskutil eject`

```bash
diskutil eject /dev/disk4
```

At this point we can tell macOS we are done with the physical device. Unlike `unmountDisk`, `eject` also takes the disk offline. Once the command succeeds we can safely remove the card from the reader.

## How do we check the filesystem on a disk image?

### Attaching a disk image with `hdiutil attach`

```bash
hdiutil attach -readonly -nomount \
  -imagekey diskimage-class=CRawDiskImage \
  "$HOME/zoom-h6-card.img"
```

If you have ever installed an application on a Mac by double-clicking on a `.dmg` file, you have already seen what happens when macOS attaches a disk image and mounts the volumes it finds in it.

`hdiutil` allows us to work with disk images from the command line and, in this particular case, we want to do only the first half of the job:

- `attach` makes the file available to macOS as a virtual disk.
- `-readonly` prevents writes to the image through that disk.
- `-nomount` tells macOS not to mount the filesystems it finds on the disk.
- `-imagekey diskimage-class=CRawDiskImage` tells `hdiutil` to treat the file as a raw sequence of disk sectors, which is exactly what `dd` produced.

Here's what the output might look like:

```text
/dev/disk6              FDisk_partition_scheme
/dev/disk6s1            DOS_FAT_32
```

Look familiar? `/dev/disk6` is the entire virtual disk and `/dev/disk6s1` is its first partition. These are the equivalents of `/dev/disk4` and `/dev/disk4s1`, only this time all the data is coming from `zoom-h6-card.img` on my Mac!

If you're following along, use the identifiers printed by `hdiutil` on your Mac for the next few commands.

Notice also that there's no `/Volumes/NO NAME` next to the partition. That's the effect of `-nomount`: we can already read from the virtual disk, but we can't browse its files in Finder yet.

### Checking FAT32 with `fsck_msdos`

```bash
fsck_msdos -n /dev/rdisk6s1
```

`fsck` stands for _filesystem consistency check_. There are different implementations for different filesystems. `fsck_msdos` is the one that knows how to check FAT filesystems (including FAT32). The `-n` flag tells it to answer _no_ when asked to make repairs.

Note that, this time around, we are using the raw device for the **partition on the image**. If we were to start reading from the beginning of `rdisk6` we'd be looking at a partition table, not a FAT32 filesystem.

Here's the output:

```text
** Phase 1 - Preparing FAT
** Phase 2 - Checking Directories
** Phase 3 - Checking for Orphan Clusters
Warning: 165 files, 30063712 KiB free (939491 clusters)
```

Sorry, how many files?! **165**?!

Admittedly, I have no idea how many files Spotlight had created in its own directory. But the interesting thing here is that `fsck_msdos` could walk the directories and didn't report any orphan clusters (chunks of space marked as allocated that it couldn't associate with a file or directory).

### Mounting the copy with `diskutil mount`

```bash
diskutil mount readOnly /dev/disk6s1
```

`mount` makes the filesystem on this partition accessible through a directory under `/Volumes`. `readOnly` tells macOS not to allow writes through the mount (in our case we had already attached the entire image as read-only).

So, could we see the audio files now? Nope! Just `.Spotlight-V100` again. We copied the disk byte by byte and then asked the same macOS FAT driver to interpret the very same bytes. Why would we get a different result?

But hang on a second... `fsck_msdos` was able to read directories before we even _mounted_ the filesystem. How did it do that? And, more importantly, could we do the same?

### Detaching the image with `hdiutil detach`

Remember why we attached the image in the first place? We wanted to give `fsck_msdos` a device it could read from (`/dev/rdisk6s1`). But if we are going to write our own code to read those bytes, we can just open `zoom-h6-card.img` like any other file!

So we might as well clean up the virtual disk before we move on:

```bash
hdiutil detach /dev/disk6
```

This unmounts the volume and removes the virtual disk and its partitions. The `.img` file stays exactly where it is. We could have left the image attached and the code below would have worked just the same.

## Let's implement a little bit of FAT32 in Python

At this point I was half expecting Claude to pull yet another obscure macOS command out of its hat. Surely there was a way to mount the image and get macOS to read the directories the same way `fsck_msdos` had done, right? Then I could just open Finder, drag the 2 WAV files over to my Mac and call it a day!

Well, Claude seemed to have a different (and much wilder, if you ask me) approach in mind... It wrote a Python script to read the FAT32 filesystem directly from the disk image!

This is the bit that impressed me the most. I don't know about you, but if you had asked me to do that, I would have probably started looking for a library. It turns out that, if all you want to do is to read a couple of files and you know a few things about the layout of your disk, you can get away with surprisingly little code.

Let's rework that script a bit so we can explore one directory at a time. If you want to follow along, put the following Python snippets in the same file, in order. This is very specific to my card (MBR, 512-byte disk sectors, FAT32 on the first partition). **It's definitely not a general-purpose data recovery tool!**

### Where does the filesystem start?

```python
import mmap
import struct
import sys

with open(sys.argv[1], 'rb') as image:
    disk = mmap.mmap(image.fileno(), 0, access=mmap.ACCESS_READ)


def u16(data, offset):
    return struct.unpack_from('<H', data, offset)[0]


def u32(data, offset):
    return struct.unpack_from('<I', data, offset)[0]


partition = u32(disk, 446 + 8) * 512
boot = disk[partition:partition + 512]

bytes_per_sector = u16(boot, 11)
sectors_per_cluster = boot[13]
reserved_sectors = u16(boot, 14)
number_of_fats = boot[16]
sectors_per_fat = u32(boot, 36)
root = u32(boot, 44)
```

Ok, where the hell are all these magic numbers coming from?! 😅

For convenience we are using [`mmap`](https://docs.python.org/3/library/mmap.html) so we can access portions of the file as if it was a big array of bytes without having to load 31 GB into memory. `u16` and `u32` read an unsigned 16-bit or 32-bit integer at a given offset. The `<` in the format string tells Python that the numbers are stored in _little-endian_ order (least significant byte first).

Remember that we copied the entire card? The first sector contains the [Master Boot Record (MBR)](https://en.wikipedia.org/wiki/Master_boot_record). Let's break down how we use it to figure out where our FAT32 filesystem starts:

| Code                 | What are we doing?                                                                                                |
| -------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `446`                | Start at byte offset 446 in the MBR, where the first partition entry begins.                                      |
| `+ 8`                | Skip 8 bytes into that entry. We are now at byte offset 454.                                                      |
| `u32(disk, 446 + 8)` | Read the next 4 bytes to get the first sector number of the partition.                                            |
| `* 512`              | Multiply by the number of bytes per sector on this card to get the **byte offset** of the partition in the image. |

There we find the FAT32 **boot sector** which, amongst other things, describes the layout of the filesystem. If you look at section 3 of the [Microsoft FAT specification (PDF)](https://academy.cba.mit.edu/classes/networking_communications/SD/FAT.pdf) you'll find a very convenient table with the offsets and the sizes of all these fields.

Incidentally, the first version of the script that Claude wrote didn't find anything either! It was reading the location of the root directory at offset `36` (the size of one FAT in sectors) instead of `44`. Once it fixed that, things got a lot more interesting.

### What's a cluster and what's a FAT?

On my card each sector was 512 bytes and the filesystem grouped 64 sectors together to form a **cluster**. So the smallest unit of space that FAT32 could allocate to a file was 32 KiB (512 × 64 = 32,768 bytes).

Let's say I want to store a file that's 33 KiB. I'll need 2 clusters. Now, what happens if I have a bit of free space at the beginning of the disk and a bit at the end? Do I need to move stuff around to make sure I can fit the 2 clusters one after the other?

Thankfully not! The 2 clusters can be pretty much anywhere. We just need to know where the first one is and, given the first one, how to find the next one.

This is where the **File Allocation Table** (FAT) comes into play. It's essentially an array indexed by cluster number. For instance, if our file starts at cluster 42, we can look at position 42 in the FAT and we might find the number 123. We then look at position 123 and find a special value that tells us we have reached the end of the file.

Yes, it's a linked list! Remember when you had to implement one of those at university and you thought you'd never use one in real life?! 😜

```python
cluster_size = bytes_per_sector * sectors_per_cluster
fat_start = partition + reserved_sectors * bytes_per_sector
fat_size = sectors_per_fat * bytes_per_sector
data_start = fat_start + number_of_fats * fat_size


def chain(cluster):
    seen = set()
    limit = min(fat_size // 4, 0x0FFFFFF0)
    while cluster < 0x0FFFFFF8:
        if not 2 <= cluster < limit or cluster in seen:
            raise ValueError(f'Invalid cluster chain at {cluster}')
        seen.add(cluster)
        yield cluster
        cluster = u32(disk, fat_start + cluster * 4) & 0x0FFFFFFF


def read_cluster(cluster):
    start = data_start + (cluster - 2) * cluster_size
    return disk[start:start + cluster_size]
```

The first FAT starts immediately after the reserved sectors (which include the boot sector). There can be multiple copies of the FAT, so we need to skip all of them to get to the data. Here we are reading the first copy.

Each FAT32 entry takes up 4 bytes, hence the `cluster * 4`. Only the lower 28 bits are used for the cluster number, so we mask out the top 4 bits. Values from `0x0FFFFFF8` to `0x0FFFFFFF` indicate the end of the chain. We also keep track of the clusters we have already visited so we don't end up in an infinite loop if there's a cycle.

Finally, why `cluster - 2`? Clusters 0 and 1 are reserved, so the very first cluster in the data area is cluster 2. On my card that's also where the root directory happened to start.

### What's in a directory?

A directory is also stored as a chain of clusters. The only difference, as far as we are concerned, is that we know how to interpret the content of those clusters: it's a sequence of 32-byte entries.

If you ever had to deal with MS-DOS you might remember that file names used to be quite short. You had 8 characters for the name and 3 for the extension. The first 11 bytes of a directory entry are still used for this so-called _8.3_ name. For instance, `FOO.TXT` would be stored as `b'FOO     TXT'`. Note the padding and the lack of a dot.

But, wait a second, how do we store a file called `ZOOM0001_Tr1.WAV` then?

Long file names are split into chunks and stored in additional 32-byte entries immediately _before_ the entry containing the short name. These entries have a special attribute (`0x0F`) and each one can store 13 UTF-16 code units spread across 3 different fields. The chunks appear in reverse order, which is why we prepend each one to `long_name` in the following snippet. If you are curious about this rather peculiar layout, have a look at section 7 of the FAT specification.

```python
def entries(directory):
    long_name = b''
    for cluster in chain(directory):
        data = read_cluster(cluster)
        for i in range(0, len(data), 32):
            entry = data[i:i + 32]
            if entry[0] == 0:  # no more entries
                return
            if entry[0] == 0xE5:  # deleted entry
                long_name = b''
                continue

            attr = entry[11]
            if attr == 0x0F:
                chunk = entry[1:11] + entry[14:26] + entry[28:32]
                long_name = chunk + long_name
                continue

            name = long_name.decode('utf-16le').split('\0')[0]
            long_name = b''
            if not name:
                base = entry[:8].rstrip(b' ')
                ext = entry[8:11].rstrip(b' ')
                name = (base + (b'.' + ext if ext else b'')).decode('latin1')
            if name in ('.', '..') or attr & 0x08:  # skip volume labels too
                continue

            first = (u16(entry, 20) << 16) | u16(entry, 26)
            size = u32(entry, 28)
            yield name, first, size, entry


for name, first, size, entry in entries(root):
    print(repr(name), first, size, entry[:12].hex(' '))
```

Most of the code here is actually dealing with file names! Once we have figured out the name, we just need to read the first cluster number (split across 2 fields of 2 bytes each) and the file size in bytes.

Let's save what we have so far as `recover.py` and run it:

```bash
python3 recover.py "$HOME/zoom-h6-card.img"
```

`python3` runs our script and passes the path to the disk image as its first argument (`sys.argv[1]`). All you need is Python 3.8 or newer. We are using only the standard library.

Ignoring the Spotlight directory, here's the interesting entry in the root directory:

```text
'' 3 0 20 20 20 20 20 20 20 20 20 20 20 10
```

The first 3 columns are the name, the first cluster and the size. The rest is a hex dump of the first 12 bytes of the entry. Can you spot the problem?

We have a directory (attribute `0x10`) starting at cluster 3. A size of 0 is normal for a FAT32 directory. What's a lot less normal is that the first 11 bytes are all `0x20`, i.e. **11 spaces**! And there's no long file name associated with this entry. Once we remove the padding we are left with... an empty string!

![Scooby-Doo meme. Fred says “Let's see who nearly cost us our podcast...” and unmasks “Filesystem corruption” to reveal “11 bloody spaces”.](./eleven-bloody-spaces.jpg)

From the FAT specification:

> DIR_Name[0] cannot equal 0x20 (in other words, names cannot start with a space character).

I have no idea how we ended up with that directory in the first place. What I do know is that the Zoom H6 was perfectly happy to read it, while on my Mac the directory didn't show up at all. And, of course, if you can't see a directory, you can't see any of the files or subdirectories inside it either!

But now we know something very useful about this directory. **We know it starts at cluster 3**. Do we actually need a name to read it? 😏

```python
for name, first, size, entry in entries(3):
    print(repr(name), first, size)
```

If we append these 2 lines to our script and run it again, we get:

```text
'ZOOM0001' 4 0
```

Let's do the same for cluster 4:

```python
for name, first, size, entry in entries(4):
    print(repr(name), first, size)
```

```text
'ZOOM0001.hprj' 5 10582
'ZOOM0001_Tr1.WAV' 6 232619776
'ZOOM0001_Tr3.WAV' 7 232619776
```

There you go! Our 2 audio tracks and the Zoom project file! 🎉

## Recovering the WAV files from the FAT32 disk image

Have another look at those last 2 lines. The first WAV file starts at cluster 6 and the second one starts at cluster 7. If we were to jump to cluster 6 and read 232,619,776 consecutive bytes we'd end up reading the beginning of the _other microphone's recording_ after just 32 KiB!

Good thing we went through the trouble of implementing that `chain` function, right?

```python
files = [
    ('ZOOM0001.hprj', 5, 10582),
    ('ZOOM0001_Tr1.WAV', 6, 232619776),
    ('ZOOM0001_Tr3.WAV', 7, 232619776),
]

for name, first, size in files:
    clusters = list(chain(first))
    expected = (size + cluster_size - 1) // cluster_size
    if len(clusters) != expected:
        raise ValueError(f'Unexpected number of clusters for {name}')

    remaining = size
    with open(name, 'xb') as output:
        for cluster in clusters:
            chunk = read_cluster(cluster)[:remaining]
            remaining -= output.write(chunk)
    if remaining:
        raise ValueError(f'Incomplete file: {name}')
```

Here I have hardcoded the names, starting clusters and sizes we just found. These numbers are specific to my recording. If you append this last snippet and run the script again on the same image, it will create the 3 files in the current directory (`xb` opens a binary file for writing and fails if it already exists).

For each WAV file we expect 7,099 clusters. We need all 32,768 bytes from each of the first 7,098 clusters but only 32,512 bytes from the last one. That's why we keep track of how many bytes we still have to write.

## Did we actually get our podcast back?

### Inspecting an audio file with `afinfo`

```bash
afinfo ZOOM0001_Tr1.WAV
```

Another little utility that comes with macOS! `afinfo` reads an audio file and gives you information about its format, sample rate, number of channels, duration, etc.

Running it on both files reported mono WAV files, 44.1 kHz, 16 bits per sample and a duration of 2,637 seconds. That's **43 minutes and 57 seconds**!

Now, you could have a perfectly valid WAV file containing 44 minutes of absolute silence. Claude went as far as sampling one second of audio at 10%, 30%, 50%, 70% and 90% of each track and calculating the [root mean square](https://en.wikipedia.org/wiki/Root_mean_square) of the samples to get an idea of the signal level.

| Track      |   10% |   30% |   50% |   70% |   90% |
| ---------- | ----: | ----: | ----: | ----: | ----: |
| Tr1 (dBFS) | -25.7 | -25.8 | -29.2 | -35.6 | -30.9 |
| Tr3 (dBFS) | -45.5 | -23.2 | -24.4 | -31.5 | -26.4 |

These values are expressed in decibels relative to full scale (dBFS). The closer to 0, the louder the signal. So we knew we had some audio at various points in both tracks. Of course, this still doesn't tell us whether we are listening to Will talking about Middy or 44 minutes of background noise!

### Playing the recording with `afplay`

Now that we have the WAV files on our Mac, we could just open them in QuickTime Player, VLC or our favourite media player and have a listen.

But, since we've been nerdy enough to do everything from the command line so far, why spoil the fun now?! 🤓

```bash
afplay ZOOM0001_Tr1.WAV
```

`afplay` plays the file through your Mac's audio output. You can stop it with `Ctrl+C` and do the same with the other track. Or, if you have 44 minutes to spare, you can listen to one half of a conversation about Middy! 😅

## Closing thoughts

A few years ago I wrote an article called [JavaScript, low-level or AI?](/javascript-low-level-or-ai/) where I was wondering whether, by using more and more generative AI, we would end up caring less and less about the low-level details of how things work.

Well, I asked an LLM to copy 2 files for me and here I am reading the FAT32 specification! 😅

![Gru's plan: Go to AWS re:Invent. Learn a ton about AWS and the cloud. Learn how FAT32 works. Gru looks back at the last slide in disbelief: Learn how FAT32 works?!](./the-plan-learn-how-fat32-works.jpg)

I could have happily stopped once I got the files back. I am glad I insisted on getting Claude to explain all the steps, though. It took me a lot longer to understand what it had done than it took Claude to do it, but I think next time I'll know where to start.

Now I am quite curious. Have you ever seen anything like this, especially if you own a Zoom H6? Do you have any idea how we might have ended up with those 11 spaces? If you do, please let me know [in the comments below](#comments)!

And, Will, it was an absolute pleasure to finally meet you in person. Next time let's bring our own SD cards and use some backup recording devices! 😅

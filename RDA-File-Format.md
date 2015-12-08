**Note:** This document is work in progress. Some things are missing. See the [TODO](#todo) section below.

--------

**Note:** This is not a specification of the format. Rather, it is the collected knowledge that we found out reverse-engineering the format.

An RDA file is a container format for multiple files.
It consists of a fixed size header and variable-sized chained blocks.
Each block contains a number of files. File information contains the full path, the size, and a timestamp.<br/>
RDA supports encryption with a fixed key, and zlib compression. These options can be enabled per block.

All numbers are stored in little-endian byte order.

## Versions

There are two versions of the format that differ in the size of some of the data fields:

* Version 2.0 is used by Anno 1404 and 2070.
* Version 2.2 is used by Anno 2205.<br />
  Some of the fields in this version are larger than in the pervious version. Also the format of the header is slightly different. Version 2.2 also uses a different seed for the encryption algorithm.

The file version can be identified by the magic string at the beginning of the file.

## Format

An RDA file consists of a fixed-size header and a variable number of blocks:

| Offset<br/>V2.0 / V2.2 | Size<br/>V2.0 / V2.2 | Field             |
| ---------------------- | -------------------- | ----------------- |
| 0                      | 1048 / 792           | [header](#header) |
| 1048 / 792             | (variable)           | [blocks](#blocks) |

While in theory it would be possible to create an empty RDA file (header only, first block offset == file size), there is no such RDA file in the Anno games, so it is unknown if the loader supports this.

### Header

The header consists of

* a fixed string that identifies the file format and the RDA version,
* a fixed number of unknown bytes,
* the offset of the first block info.

| Offset<br/>V2.0 / V2.2 | Size<br/>V2.0 / V2.2 | Field                      |
| ---------------------- | -------------------- | -------------------------- |
| 0                      | 36 / 18              | [magic](#magic)            |
| 36 / 18                | 1008 / 766           | unknown (always 0?)        |
| 1044 / 784             | 4 / 8                | first block header pointer |

#### Magic

For RDA version 2.0 *magic* is always the UTF-16 representation of `Resource File V2.0`, or, in hexadecimal representation:<br/>
  `52 00 65 00 73 00 6F 00 75 00 72 00 63 00 65 00 20 00 46 00 69 00 6C 00 65 00 20 00 56 00 32 00 2E 00 30 00`

For RDA version 2.2 *magic* is always the UTF-8 representation of `Resource File V2.2`, or, in hexadecimal representation:<br/>
  `52 65 73 6F 75 72 63 65 20 46 69 6C 65 20 56 32 2E 32`

### Blocks

A block consists of the file data, then the file headers, and then the block header.<br/>
Uncompressed file data can be of arbitrary size. A single uncompressed file header is of fixed size, but there can be an arbitrary number of files per block. A block header is of fixed size.

Blocks are stored as a linked list, more precisely, block headers are a linked list:<br/>
The offset to the first block header is stored at the end of the file header. Each subsequent block header contains the offset to the next block header form the start of the file, and so on. The last block header points to the offset just after the end of the file (offset = file size).

| Field                                                  | Size<br/>V2.0 / V2.2 |
| ------------------------------------------------------ | -------------------- |
| [file 1 data](#file-data)                              | (variable)           |
| file 2 data                                            | (variable)           |
| ...                                                    | (variable)           |
| file n data                                            | (variable)           |
| [file 1 header](#file-header)                          | 540 / 560            |
| file 2 header                                          | 540 / 560            |
| ...                                                    | 540 / 560            |
| file n header                                          | 540 / 560            |
| optional [memory resident info](#memory-resident-info) | 8 / 16               |
| [block header](#block-header)                          | 20 / 32              |

If the header specifies that the data is encrypted and/or compressed, all file headers are encrypted and/or compressed as a contiguous data range.

If the header specifies that the data is memory-resident, there is one actual field right before the header.
In this case, all file data is also encrypted and/or compressed as a contiguous data range if the respective flags are set.

#### Block Header

The block header contains information about the compression and encryption status of the block, number of files, the size of all file headers with and without compression, and the offset to the next block header:

| Offset<br/>V2.0 / V2.2 | Size<br/>V2.0 / V2.2 | Field                         |
| ---------------------- | -------------------- | ----------------------------- |
| 0                      | 4                    | flags                         |
| 4                      | 4                    | number of files               |
| 8                      | 4 / 8                | compressed file header size   |
| 12 / 16                | 4 / 8                | uncompressed file header size |
| 16 / 24                | 4 / 8                | offset of next block header   |

##### Flags

The flags field is a bitmask. The following bits are known:

* `0001`: the block is compressed
* `0010`: the block is encrypted
* `0100`: the block is memory-resident
* `1000`: the block is deleted. Such a block should not contain any files.

##### File Header Offsets

The first file header is located `compressed file header size` bytes before the start of the block.
If the block is memory-resident, the start of the file headers is shifted by the length of the [memory resident info](#memory-resident-info).
I.e. the absolute offset in the RDA file is `block offset - compressed file header size - memory resident info size`.

#### Memory-Resident Info

If the block header specifies that the data is memory-resident, there is one actual field right before the header. It consists of the compressed and uncompressed size of the contiguous memory-resident file data section.

| Offset<br/>V2.0 / V2.2 | Size<br/>V2.0 / V2.2 | Field             |
| ---------------------- | -------------------- | ----------------- |
| 0                      | 4 / 8                | compressed size   |
| 4 / 8                  | 4 / 8                | uncompressed size |

#### File Header

The file header contains the file's full path, the offset of its data section, the file's compressed and uncompressed size, a file modification timestamp, and a few bytes with unknown purpose:

| Offset<br/>V2.0 / V2.2 | Size<br/>V2.0 / V2.2 | Field                  |
| ---------------------- | -------------------- | ---------------------- |
| 0                      | 520                  | file path              |
| 520                    | 4 / 8                | data offset            |
| 524 / 528              | 4 / 8                | compressed file size   |
| 528 / 536              | 4 / 8                | uncompressed file size |
| 532 / 544              | 4 / 8                | timestamp              |
| 536 / 552              | 4 / 8                | unknown (always 0?)    |

The file path is a null-terminated string with 2 bytes per character. All unused bytes after the end of the string should be 0.

#### File Data

The file data is located before all file headers.

If the file's block is not memory-resident, the absolute offset of the data of an individual file is stored in its file header. If the flags are enabled for the file's block, the data is encrypted and/or compressed for each file individually.

If the file's block is memory resident, the data of all files is compressed and/or encrypted as a contiguous data range. The range begins right before the file headers, and its size is specified by the block's memory-resident info field.<br/>
The data offset of each file is relative to the start of the block's decrypted and decompressed data section.

# TODO

Not yet documented:

* Compression
* Encryption
# [Wiki Homepage](https://github.com/brennanyama/LoRaCommunicationProtocol/wiki)

The purpose of this repository is to document a standardized communication protocol over LoRa radio for robot communication. When sending data over a bandwith-limited wireless connection, it is important to minimize redundant information. A standardized communication protocol describes the information contained in each byte of a data packet, which reduces the need for redundant information like deliminating bytes and human-readable exposition.

Notes:
* This protocol defines a _packet_ as a block of data (in bytes) sent across a network and an _epoch_ as a block of data greater than a single packet, requiring that the block of data be broken into multiple packets and sent separately.
* If you see a number, assume that it is described as a base10 integer. If used, binary numbers will be preceeded with `b` and hexidecimal numbers will be preceeded with `0x`. e.g. `30` = `b11110` = `0x1E`.

## Packet Type Quick Reference

Click the links for a detailed description of the packet type. 

| ID | Description | byte0 | byte1 | byte2 | byte3 | byte4 | byte5 | byte6 | byte7 | byte8 | byte9 | link |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| 00 | pingRequest | 00 |
| 01 | pingResponse | 01 | recRssi |




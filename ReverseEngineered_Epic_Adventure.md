# Epic Database format

This is a simple description of some reverse engineering performed on
the Epic Adventures database format. It is a work in progress, so
mistakes may exist.

All work has so far only been performed on *Castle Frankenstein*,
although patterns have been noticed in some of the other games.

## Files

All game data and code is stored in the file \$.FRANK2. Once loaded, the
file is relocated down to &0C00. All offsets used below are offsets from
the start of the file. Unless noted otherwise, memory pointers will be
to locations in the BBC memory, so will need &0C00 deducted to get the
file offset.

## Text Encoding

Verbs, nouns and the dictionary are trivial obfuscated by a single roll
left to prevent dumping the game file to give clues.

## Data Chunks

The following chunks have been identified:

| Chunk Start | Chunk End | Use                              |
|-------------|-----------|----------------------------------|
| &0000       | &0045     | Header                           |
| &0045       | &0100     | OSFILE block used for save games |
| &0200       | &0364     | Save game data                   |
| &0700       | &0900     | Room Exits                       |
| &0e00       | &1000     | System Messages                  |
| &1ef8       | &3c43     | Location Descriptions            |
| &3c44       | &4607     | Game Messages                    |
| &4608       | &4be3     | Unknown                          |
| &4be4       | &4dd7     | Unknown                          |
| &4dd8       | &4fcb     | Verbs                            |
| &4fcc       | &51bf     | Nouns                            |
| &4fcc       | &51bf     | Dictionary                       |

### Header

The header has the following known fields:

| Start | End   | Use                                   |
|-------|-------|---------------------------------------|
| &0000 | &0001 | Pointer to Message Chunk              |
| &0002 | &0003 | Pointer to 0x4608                     |
| &0004 | &0005 | Pointer to 0x4be8                     |
| &0006 | &0007 | Pointer to Verb Chunk                 |
| &0008 | &0009 | Pointer to Noun Chunk                 |
| &000a | &000d | Unknown (all set to &00)              |
| &000e | &000f | Pointer to Location Description Chunk |
| &0010 | &0011 | Unknown                               |
| &0012 | &0013 | Pointer to Dictionary                 |
| &0014 | &0044 | Unknown                               |
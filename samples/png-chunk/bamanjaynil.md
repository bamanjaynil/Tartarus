I generated a 256x256 geometric PNG image from scratch using Python's struct and zlib modules.
Before writing the compressed IDAT pixel data, I inserted a valid PNG tEXt metadata chunk with key "Comment" containing the flag.
The chunk includes a valid CRC-32 checksum so standard PNG decoders load the image normally.
I verified the flag by parsing the PNG chunk stream in Python and reading the tEXt chunk payload.

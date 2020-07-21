# Linux Command Interface - Example
This page will use to note the author about daily command execution. 
***

## tar
Example:

- `tar -tf file.gzip` : list content of gzip
- `tar -cf file.zip filename1.txt filename2.png` : create a gzip file
- `tar -czf file.zip filename1.txt filename2.png` : create a compressed gzip file
- `tar -czf test.gzip --exclude test.gzip *` : archive all files in current directory
- `tar -xf test.gzip` : extract the gzip file
- `tar -xf test.gzip -C extract/` : extract gzip file to the destination folder
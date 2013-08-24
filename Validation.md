Things to validate:

* Filenames are in order
* Filenames are NFC UTF-8
* Filenames don't contain `/` or `.` or `..`

* File regions in a data block don't overlap or run off the end
* File regions in a data block completely consume the block

* Hash of files retrieved from a data block match what's in the index

* Number of blocks matches what is in the band footer 

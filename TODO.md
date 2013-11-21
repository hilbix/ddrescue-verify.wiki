Some issues while developing:

* <strike>Need to verify, that MD5 sum calculated is indeed correct.<strike>
* Implement `-c` such that it is `0xPOS-0xLENGTH`
* <strike>Output `0xPOS-0xLENGTH` on the progress</strike>
* <strike>Make sure, that output of verification pass can be re-used by `ddrescue` again<strike>
* Better annotation of verify output, such that read errors etc. are readable in caught the output on stdout
* Add rounding, to round the start of a checksum block.  And obey the skip size if a fragment becomes smaller (at the beginning, never at the end) due to rounding.
* Add margins to stay some offset away from faulted areas.
  * Shall skip be applied before or after margins?  Probably before.
  * Shall rounding be applied before or after margins?  Probably before, too.
  * Implement two different margins for start and end.
* Output all options at the starting comment.
  * Perhaps add the date, and some other easy to gather forensic, like hostname etc. too.
* Remove progress monitor (output a NL) if ready.

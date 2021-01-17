## pev 0.81 (January 11, 2021)

Totally unexpected new release mainly to help package maintainers update their binaries.

**New features**

* peldd: new tool to check library dependencies from PE files - [5988ec3](https://github.com/merces/pev/commit/5988ec3e529d2ff995e2e875eac23066b056478d)
* peres: be able to extract and restore icons from resources - [465cd8b](https://github.com/merces/pev/commit/465cd8b1e93a3c08c0a216dcf2be32d2385fc86d)
* peres: print both file and product versions - [097aa54](https://github.com/merces/pev/commit/097aa547a7a2ece973e28343f94cb346e3b2a52f)

**Improvements**

* Added support for OpenSSL 1.1 - [53eb494](https://github.com/merces/pev/commit/53eb494baf2b1132d27f73da079f4226157f6381), [98f5f22](https://github.com/merces/pev/commit/98f5f22f91f02821be1604bbce61efb45f7e3696), [3fc1d6a](https://github.com/merces/pev/commit/3fc1d6ac863cfb596e8e9263e03871aec8c00d22)
* peres: New resources directory parser, which has been moved to [libpe](https://github.com/merces/libpe) - [7bbe21e](https://github.com/merces/pev/commit/7bbe21e1ebd98a60434dd051c6a0a3ff347267fa)
* readpe: exported function now displays Address and Name - [1c281cc](https://github.com/merces/pev/commit/1c281cc58c6fcb92fdd0b10fb2fa6a74cb3084af)
* readpe: imported function now displays Hint and Name - [79eb2f4](https://github.com/merces/pev/commit/79eb2f42c29b2dda9e036944995c2925b5339454)
* readpe: section output renamed and rearranged according to PE specification - [b1225c3](https://github.com/merces/pev/commit/b1225c3e6a83689cb0c508498403fd72f425bd88)

**Fixes**

* output/json: properly escape controle codes - [7bf8408](https://github.com/merces/pev/commit/7bf84087b0fe0be504868fecd84a9baa53e58c0c)
* pehash: multiple security fixes - [6bdd07c](https://github.com/merces/pev/commit/6bdd07c8d851a0d7ef384954bf2086803af33df7), [2554a25](https://github.com/merces/pev/commit/2554a2594c84934d9e248bc1659b4182886f1010), [6b35131](https://github.com/merces/pev/commit/6b351318bb1da44a0177a5d7f5a8b3985be9a159), [7d2a3ab](https://github.com/merces/pev/commit/7d2a3ab1111870a51e3a6f24277eb67114ee67c5)
* fix multiple memory leaks [c5ef893](https://github.com/merces/pev/commit/c5ef893a6041d09c2281d3efd48d25b53a6c5d4e), [339ce93](https://github.com/merces/pev/commit/339ce93c0da738b36ccf948318c1f31c6f0266e2), [36b64dc](https://github.com/merces/pev/commit/36b64dcb91c707cab5435c491d68d0fc7660523e) 
* plugins: fix readdir bug - [d1632ef](https://github.com/merces/pev/commit/d1632ef4ff5705fa3819e29b37c0ccef85e6d62a)
* readpe: check if timestamp is valid - [8197055](https://github.com/merces/pev/commit/8197055a4bf9b896bed9dbd0529c3af06a555d5e)
* pepack: remove bad packer signatures - [9b12602](https://github.com/merces/pev/commit/9b126028bfb5b3977163f5584faca0cdd771a6dc), [c3a184d](https://github.com/merces/pev/commit/c3a184da28f585b395bebfdb82ea17417ea472b5)
* readpe: fixed ordinal to name resolution in print_exports - [228dcc4](https://github.com/merces/pev/commit/228dcc43f9039f7791706db67b0c80d3d6654e90)
* output/json: fix invalid JSON output - [9c08465](https://github.com/merces/pev/commit/9c0846517442e6cfada0fd8133cddf7c0548f727)
* readpe: non-existent and/or non-mapped characteristic names were causing invalid JSON output - [aacb2aa](https://github.com/merces/pev/commit/aacb2aafda622955ac03b012ae763c89c98b74a2)
* readpe: fix output of section size. Large values were printed as negative due to the improper format specifier - [01286d0](https://github.com/merces/pev/commit/01286d04aca76536372ea173c824875846b5691b)
* readpe: properly read section names - [e137329](https://github.com/merces/pev/commit/e1373299b15ffbd1f542a875b55057f4c20da20b)
* packaging: fix ZIP file creation using newer versions of Cygwin - [eecc98d](https://github.com/merces/pev/commit/eecc98d56196b4c266964cdd831360508e261b1d)
* fix binary garbage on stderr when open() fails - [#111](https://github.com/merces/pev/issues/111)


## pev 0.80 (January 7, 2017)
* Now the -V switch is used by all pev programs to show their version numbers.
* pehash: Now the hash of the whole file is shown by default (-c option).
* pestr: --net option removed (we may readd this in the future). This also removed PCRE dependency.
* udis86 updated to version 1.7.2.
* Basic plugins support.
* cpload: new tool for CPL file debugging (Windows only).
* Fixed: pestr: unable to handle too big strings.
* Fixed: valid XML and HTML output formats ([@jseidl](https://github.com/jseidl)).
* pehash: Import Hash (imphash) support for both Mandiant and pefile's implementation.
* peres: output the PE File Version with -v option.
* Support for pev.conf configuration file.
* readpe can now read virtual import descriptors.

## pev 0.70 (December 26, 2013)
 * libpe: rewritten, now using mmap ([@jweyrich](https://github.com/jweyrich)).
 * pestr: added countries domains suffixes.
 * readpe and peres: output enhancements ([@jweyrich](https://github.com/jweyrich)).
 + pehash: sections and headers hash calculation ([@jweyrich](https://github.com/jweyrich)).
 + pehash: ssdeep fuzzy hash calculation.
 + pehash: support for new digest hashes like sha512, ripemd160 and more.
 + peres: added new tool to analyze/extract PE resources ([@marcelomf](https://github.com/marcelomf)).
 + pescan: cpl malware detection.
 + pescan: undocumented anti-disassembly fpu trick detection.
 + pesec: show and extract cerfiticates from digitally signed binaries ([@jweyrich](https://github.com/jweyrich)).

## pev 0.60 (October 31, 2012)
* pedis: -F/--function option replaced by -r/--rva.
* added manpages for all tools.
* pedis: added -m/--mode option to set disassembly mode (16, 32 or 64-bit).
* pedis: added -n option to limit number of disassembled instructions.
* pedis: added options to disassembly entrypoint and raw fille offset.
* pedis: disassemble bytes number specified by -n option.
* pehash: new tool to calculate PE file hashes ([@jseidl](https://github.com/jseidl)).
* pepack: added PEiD signature search ([@ipax](https://github.com/ipax)).
* pescan: added -f/--format option to format output.
* pescan: added section, imagebase and timestamp analysis.
* readpe: added --exports option to show exported functions.
* pedis: fixed address representation in calls and jump instructions.

## pev 0.50 (June 25, 2012)
* Improved pev tools Makefile ([@gabrielnb](https://github.com/gabrielnb)).
* MEW packer detection in packid ([@rrbranco](https://github.com/rrbranco)).
* pev now is a collection of binaries and a library to work with PE executables.
* libpe: xmalloc trick and fixes ([@rrbranco](https://github.com/rrbranco)).
* Output in monospaced text and csv in most programs.
* pedis: disassemble functions and sections (Tiago Zaniquelli).
* pepack: detect fake EP (Wagner Barongello).
* pescan: new tool to search for suspicious things in PE files including TLS callbacks.
* pesec: find security features in PE files.
* readpe can now show imported functions with --imports or -i switch.
* readpe: show PE headers and sections information (most of obsolete pev binary).
* Released libpe 1.0 to support our programs.
* rva2ofs and ofs2rva: convert from rva to raw file offset and vice-versa.
* Fixed erroneuous ord numbers in functions imported without name.
* Fixed two bugs with fake TLS callbacks in petls (thanks to Qualys guys for reporting).

## pev 0.40 (August 7, 2011)
* Compatible with PE/COFF specification v8.2.
* Date format in COFF header similar to RFC 2822.
* Improved function to get machine type (Gabriel Duarte).
* Added "-r" option to show resource items at first level.
* Added more human-readable fields, like subsystem and section characteristics.
* Added TLS callback functions detection in every PE section.
* ASLR and DEP identification.
* PE32+ support. Now pev can handle 64-bits executables.
* Variable data directories support (no more fixed to 16).

## pev 0.31 (May 11, 2011)
* Added characteristics flags in COFF output.
* Added human-readable machine types in COFF output.
* Fixed compilation in OS X (@[gustavorobertux](https://github.com/gustavorobertux)).
* Fixed warning with Linux 32-bits boxes when compiling.

## pev 0.30 (February 20, 2011)
* Improved memory usage.
* Now pev shows the Product Version with option "-p".
* Added option "-a" to show all information.
* Added option "-c" to show the COFF header.
* Added option "-d" to show the DOS header.
* Added option "-o" to show the Option (PE) header.
* Added option "-s" to show executable sections.
 
## pev 0.22 (January 9, 2011)
* Improved Makefile.
* Added manpage.

## pev 0.2 (December 26, 2011)

The xmas time where I decided to parse the PE structure instead of searching stuff through the whole binary.

* Improved search algorithm.
* Fixed bug compiling in MS-Windows platform.

## pev 0.1 (December 12, 2010)
   Initial release by Eduardo Fernandes, Fernando Mercês, Francivan Bezerra and Thiago Moraes.
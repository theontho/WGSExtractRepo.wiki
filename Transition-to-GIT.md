Mostly a page for explaining the old to new development structure.  So Randy can find things that have been moved and/or renamed.

* **./** Top level user scripts per platform moved into "installer_scripts/" sub-folder. {install**_xxx.yy**, uninstall**_xxx.yy**, WGSExtract**.yy**, Library**.yy**} where:
  * **_xxx** is either windows (cygwin64), windows-msys, ubuntu, linux (micromamba), macos (MacPorts) ormacos_brew (homebrew). 
  * **.yy** is either .bat (windows Batch), .sh (Linux or Unix BASH script) or .command (MacOS BASH script that gatekeeper likes). 
Both Intel and Arm CPU architectures supported in all cases.  If common script for an OS, the **_xxx** may be dropped. THe install and uninstall along with scripts/zABCDEF scripts were in the installer package. The user WGSExtract and Library were in the program package.

* program/ and scripts/ as before except README or similar .txt unformatted text files moved to docs/ and changed to markdown (.md) format.

| Old File / Folder | New GIT File / Folder |
| --- | --- |
| scripts/00README_WGSEv4_scripts.txt | docs/scripts_readme.md |
| scripts/make_release.txt | docs/release_process.md |
| Betav4_Release_notes.txt | docs/CHANGELOG.md |
| 00README_WGSEv4.txt | _lost?_ |
| open_source_licenses/ | docs/open_source_licenses/ |
| release.json and latest_release_aaaa.json | release.json |
| reference/00README.txt | docs/reference_lib_readme.md |
| reference/00README_genomes.txt (installed at reference/genomes/00README.txt) | docs/genome_readme.md |
| reference/Betav4_Release_notes.txt | _lost?_ |
| reference/seed_genomes.csv (in package program, installed at reference/genomes/genomes.csv) | base_reference/seed_genomes.csv |
| WGS Extract Users Manual (google docs) | docs/WGS_Extract_Manual_Alphav4.md, docs/images/ |

Note that the conversion of the manual from google docs did not retain any images / screenshots nor most of the formatting. For example, tables were converted to MD tables but not properly rendered by the GITHUb site.

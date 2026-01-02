Mostly a page for explaining the old to new development structure.  So Randy can find things that have been moved and/or renamed.

* **./** Top level user scripts per platform moved into "installer_scripts/" sub-folder. {install**_xxx.yy**, uninstall**_xxx.yy**, WGSExtract**.yy**, Library**.yy**} where:
  * **_xxx** is either windows (cygwin64), windows-msys, ubuntu, linux (micromamba), macos (MacPorts) ormacos_brew (homebrew). 
  * **.yy** is either .bat (windows Batch), .sh (Linux or Unix BASH script) or .command (MacOS BASH script that gatekeeper likes). 
Both Intel and Arm CPU architectures supported in all cases.  If common script for an OS, the **_xxx** may be dropped. THe install and uninstall along with scripts/zABCDEF scripts were in the installer package. The user WGSExtract and Library were in the program package.

* program/ and scripts/ as before except README or similar .txt unformatted text files moved to docs/ and changed to markdown (.md) format.

| Old File / Folder | New File / Folder |
| scripts/00README_WGSEv4_scripts.txt | docs/scripts_readme.md |
| scripts/make_release.txt | docs/release_process.md |
| Betav4_Release_notes.txt | docs/CHANGELOG.md |
| open_source_licenses/ | docs/open_source_licenses/ |
| release.json and latest_release_aaaa.json | release.json |
| 00READNE_WGSEv4.txt | docs/
| WGS Extract Users Manual (google docs) | docs/WGS Extract Manual.md |

(note: Github is not rendering MD tables like it is claimed to do.)

Note that the conversion of the manual from google docs did not retain any images / screenshots nor all the formatting. For example, tables were converted to MD tables but not rendered by thi GITHUb site.

Mostly a page for explaining the old to new development structure.  So Randy can find things that have been moved and/or renamed.

* **./** Top level user scripts per platform moved into "installer_scripts/" sub-folder. {install**_xxx.yy**, uninstall**_xxx.yy**, WGSExtract**.yy**, Library**.yy**} where:
  * **_xxx** is either windows (cygwin64), windows-msys, ubuntu, linux (micromamba), macos (MacPorts) or macos_brew (homebrew). 
  * **.yy** is either .bat (windows Batch), .sh (Linux or Unix BASH script) or .command (MacOS BASH script that gatekeeper likes). 
Both Intel and Arm CPU architectures supported in all cases.  If common script for an OS, the **_xxx** may be dropped. THe install and uninstall along with scripts/zABCDEF scripts were in the installer package. The user WGSExtract and Library scripts were in the separate program package. There is only one Uninstall for both Windows versions.

* program/ and scripts/ as before except README or similar .txt unformatted text files moved to docs/ and changed to markdown (.md) format.

| Old File / Folder | New GIT File / Folder |
| --- | --- |
| Betav4_Release_notes.txt | docs/CHANGELOG.md |
| 00README_WGSEv4.txt | _lost?_ |
| release.json and latest_release_aaaa.json | release.json |
| WGSExtract{,_linux,_ubuntu}{.bat.sh.command} | installer_scripts/* |
| Library{,_linux,_ubuntu}{.bat.sh.command} | installer_scripts/* |
| scripts/00README_WGSEv4_scripts.txt | docs/scripts_readme.md, scripts/README.md |
| scripts/make_release.txt | docs/release_process.md |
| program/LICENSE.txt | LICENSE.txt |
| open_source_licenses/ | docs/open_source_licenses/ |
| reference/00README.txt | docs/reference_lib_readme.md |
| reference/00README_genomes.txt (installed at reference/genomes/00README.txt) | docs/genome_readme.md |
| reference/Betav4_Release_notes.txt | _lost?_ |
| reference/seed_genomes.csv (in package program, installed at reference/genomes/genomes.csv) | base_reference/seed_genomes.csv |
| {program_package_patch}/hg38ToHg19.over.chain.gz* | base_reference/hg38ToHg19.over.chain.gz* |
| WGS Extract Users Manual (google docs) | docs/WGS_Extract_Manual_Alphav4.md, docs/images/ |

Note that the conversion of the manual from google docs did not retain any images / screenshots nor much of the formatting. For example, tables were converted to MD-like tables but not properly rendered by the GITHUb site. Hard breaks in tables were not properly incorporated.  We redid the conversion using a better tool but it still has many issues. Likely this will not be a part of the github nor release as enough formatting is just not available.

The following items are added for a number of reasons. First, the DEVelopment environment to allow developers to directly work with a GIThub checked-out repository and check it back in; without change.  Second, for sandbox work by Mac on converting shell scripts to python, etc.

Files for Development environment (should be working):
| New GIT File / Folder | Notes |
| --- | --- |
| dev/, dev.py, docs/development.md | New Develop and Release Support |
| base_reference/ | To include patches in release |
| README.md | New git general description |
| Aptfile, Brewfile | New installer app lists for Ubuntu and Homebrew |
| pyproject.toml , .gitattributes,<br> .gitignore, .python-version | misc support configs |

With the above, dev.py is meant to mimic creating the release package currently provided by make_release.sh sans only using one package for the installer and program combined.

Other files added for WIP efforts:
| New GIT File / Folder | Notes |
| --- | --- |
| sandbox/python_scripts/ | WIP Python of Shell scripts |
| sandbox/install_testing/ | ? |
| tests/, docs/vm_test_readme.md | ? |

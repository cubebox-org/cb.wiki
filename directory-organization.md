```
-------------------------------------------
      CubeBox Directory Organization
-------------------------------------------

Hard drive
    ├ boot                          - Boot files
    | ├ EFI                         - EFI files
    | ├ grub                        - GRUB Bootloader files
    | ├ resources                   - Resources like logos, animations, fonts etc.
    | ├ compiled                    - Compiled kernel and loader
    ├ mount                         - Mount Directories
    ├ home                          - User Folders
    ├ system                        - System files
      ├ data                        - Data
      ├ de                          - Desktop environment
      ├ docs                        - Saved documentations + help files
      ├ drivers                     - hardware drivers
      | ├ graphics                  - graphic drivers
      | ├ cpu                       - CPU drivers
      | ├ net                       - network drivers
      | ├ filesystems               - filesystems
      | ├ hwc                       - hardware communication drivers
      | ├ memory                    - memory drivers
      | ├ custom+oem                - custom and OEM drivers
      ├ drvmgr                      - driver manager service
      ├ globalization               - language files
      ├ autoexecs                   - autoexecute scripts
      ├ lpi                         - LPI utitly
      ├ icu                         - ICU utitly
      |├ icu                        - ICU utitly
      |├ reproduction               - Reproduction utitly
      ├
```
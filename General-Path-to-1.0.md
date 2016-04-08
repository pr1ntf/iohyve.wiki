#Road Map to iohyve 1.0 Release

###0.7.4 Goals
- ~~Fix #111 `ifconfig -l` issue after adding multiple tap support.~~
- ~~Add `export` feature to play nice with other managers.~~
- `iohyve wipe` function to securely erase `zvol's` 

###0.7.5 Goals
- Allow user to provide custom `grub.cfg` and `device.map` files. (`os=custom`)
- Allow for `autogrub=yes` to be used for `iohyve` to use per-defined and hardcoded ways to boot. ("heredoc")
- Document `autogrub` and `os=custom`
- Provide documentation to convert.
- Release `UPDATING` documentation

###0.7.7 Goals
- Fix `grub-bhyve` guests not starting on boot. 
- Introduce `.defaults` dataset so we can start to set guest properties and creation time.
- Add `import` function that feeds off the .defaults if no `properties.ucl` exists. 
- Standardize isofetch, isocp, isorename, fwfetch, fwcp, fwrename etc... (Document UPDATING)
- Ability for guests to be "templates" (cannot be started or deleted)

###0.7.9 Goals 
- Add support for multiple `bridge` interfaces. 
- Better `UEFI` support (more disks + passthrough?)
- Allow `iohyve` datasets to live wherever the user wants them. Ex: `/mnt/iohyve`

###0.8 Goals
- NETMAP VALE Switch support for at least one "virtual switch"

###0.9 Goals
- Cleanup  how we list things again (list vs. info etc...)?
- Suggestions?
- Separate functions into libraries?
- Ability to add libraries to `iocage` libraries?

###1.0 Goals
- If you like it you should put a ring on it. 
- Interactive mode?
- `ncurses` type front end?
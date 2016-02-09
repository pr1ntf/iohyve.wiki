#Road Map to iohyve 1.0 Release

###0.7.5 Goals (Submit to Ports)
- Allow user to provide custom `grub.cfg` and `device.map` files. (`os=custom`)
- Allow for `autogrub=yes` to be used for `iohyve` to use per-defined and hardcoded ways to boot. ("heredoc")
- Document `autogrub` and `os=custom`
- Provide documentation to convert.
- Release `UPDATING` documentation

###0.8 Goals (Submit to Ports)
- Fix `grub-bhyve` guests not starting on boot. 
- Introduce `.defaults` dataset so we can start to set guest properties and creation time.
- Better `UEFI` support (more disks + passthrough?)
- Standardize isofetch, isocp, isorename, fwfetch, fwcp, fwrename etc... (Document UPDATING)

###0.8.1 Goals
- Ability to have guests behind a `NAT` provided by `pf`
- Attach `NAT` to the hardcoded `bridge0` device.
- Guests can still use public IP space. 
- `iohyve` will provide a function to add guests to the `NAT` and setup port forwarding as well.

###0.8.3 Goals
- Ability for `iohyve` to utilize multiple bridges and interfaces. 
- Ability for multiple `NAT's` (one `bridge` for a `NAT`)
- Ability for `NAT` and `bridge <-> interface` connection to be setup in the `iohyve setup` function

###0.8.5 Goals (Submit to Ports)
- ~~Properly document how to setup `rc.conf` and `pf.conf` without the use of the `iohyve setup` function for those who like to roll their own.~~ In wiki.
- `iohyve wipe` function to securely erase `zvol's`
- Ability for guests to be "templates" (cannot be started or deleted) 

###0.9 Goals (Submit to Ports)
- Cleanup  how we list things again (list vs. info etc...)?
- Suggestions?
- Separate functions into libraries?
- Ability to add libraries to `iocage` libraries?

###1.0 Goals
- If you like it you should put a ring on it. 
- Interactive mode?
- `ncurses` type front end?
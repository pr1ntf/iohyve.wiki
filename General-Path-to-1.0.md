#Road Map to iohyve 1.0 Release

###0.7.5 Goals (Submit to Ports)
- Utilize `grub-bhyve` custom `grub.cfg` feature. Like `loader=grubcfg`
- Transition away from `autogrub` (include function to transition) 
- Keep `os` feature (include template grub.cfg files)
- Fix `grub-bhyve` guests not starting on boot. 

###0.8 Goals (Submit to Ports)
- Remove `autogrub` completely from `iohyve`
- 3 loaders: `loader=bhyveload`, `loader=grubcfg`, and `loader=uefi`
- Include `grub.cfg` templates for OpenBSD, NetBSD, Debian, Ubuntu, CentOS, Arch, and even FreeBSD guests.
- Better `UEFI` support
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
- Introduce `.defaults` dataset so we can start to set guest properties and creation time. 

###0.9 Goals (Submit to Ports)
- Cleanup  how we list things again (list vs. info etc...)?
- Suggestions?
- Separate functions into libraries?
- Ability to add libraries to `iocage` libraries?

###1.0 Goals
- If you like it you should put a ring on it. 
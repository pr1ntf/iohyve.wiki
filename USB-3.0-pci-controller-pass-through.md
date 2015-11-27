1 Determine the bus/slot/function of the device that you want to pass through with 'pciconf -vl'
My device was

    xhci1@pci0:8:0:0:	class=0x0c0330 card=0x34831106 chip=0x34831106 rev=0x01 hdr=0x00
        vendor     = 'VIA Technologies, Inc.'
        class      = serial bus
        subclass   = USB

2 Disable the xhci driver in the FreeBSD kernel
Now we must compile a custom kernel without xhci driver

    # cd /usr/src/sys/amd64/conf
    # cp GENERIC MYKERNEL
    # ee MYKERNEL

Find and change lines as below

    include GENERIC
    ident MYKERNEL
    #device		xhci			# XHCI PCI->USB interface (USB 3.0)

Save and exit

    # cd /usr/src
    # make buildkernel KERNCONF=MYKERNEL
    # make installkernel KERNCONF=MYKERNEL
    # reboot

Now after the reboot'pciconf -vl' must return

    none@pci0:8:0:0:	class=0x0c0330 card=0x34831106 chip=0x34831106 rev=0x01 hdr=0x00
        vendor     = 'VIA Technologies, Inc.'
        class      = serial bus
        subclass   = USB


 
So now the device is ready for the pass through 


    # ee /boot/loader.conf

add this line

    pptdevs="8/0/0"

save, exit, reboot 
and again 

    # pciconf -vl

Now the output should be :

    ppt1@pci0:8:0:0:	class=0x0c0330 card=0x34831106 chip=0x34831106 rev=0x01 hdr=0x00
        vendor     = 'VIA Technologies, Inc.'
        class      = serial bus
        subclass   = USB

3 Now you can pass the device as a normal iohyve pci pass through

    # iohyve set bsd(linux)guest pcidev:1=passthru,8/0/0

That's all!
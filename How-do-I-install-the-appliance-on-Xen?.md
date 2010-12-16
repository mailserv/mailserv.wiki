
The only officially tested and support virtualisation platform is VMware. There has been reports on successful installations both on Xen and on Microsoft Hyper-V. Conversions from the VMware vmdk or ovf install may be troublesome though and you may have to use the ISO image. 

The following is a reported successful deployment using Xen:

Here is my Xen configuration. I have the disk on an iSCSI target, the disk is reachable on /devlinks/filer2.mailserver1 which is a link to my iSCSI target. But could be any lvm volume locally as well.

    name = "vs06_mail"
    builder = "hvm" 
    memory = "512"
    disk = [ 'phy:/devlinks/filer2.mailserver1,ioemu:hda,w', ]
    boot = 'dc'
    vif = [ 'type=ioemu, model=pcnet, mac=00:16:3e:61:0d:1b, bridge=xenbr1', ]
    device_model = "/usr/lib64/xen/bin/qemu-dm"
    kernel = "/usr/lib/xen/boot/hvmloader"
    apic=0
    acpi=0
    pae=0  
    vcpus=1

    vfb = [ 'type=vnc,vncdisplay=6,vnclisten=0.0.0.0' ]

    sdl=0
    vnc = 1

    usb = 1
    usbdevice = 'mouse'  
    keymap = 'de'
    serial = 'pty' # enable serial console

    on_reboot = 'restart'
    on_crash = 'restart'
    on_shutdown = 'destroy'

To boot up via CD replace the disk line by

    disk = [ 'phy:/devlinks/filer2.mailserver1,ioemu:hda,w', 'file:/mnt/backup/install48.iso,hdc:cdrom,r', ]

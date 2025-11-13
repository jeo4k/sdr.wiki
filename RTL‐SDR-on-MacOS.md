# Setup

* installed gnuradio; it works in MacOS, but ...
* The rte-sdr.com usb stick (dab-t+dab+fm+sdr) isn't supported in MacOS
* So look into running gnuradio from a linux docker container
* Installed docker.  There's still an issues with seeing the the USB device in the container.
* Found there's a usbip package to allow this: https://github.com/jiegec/usbip

After installing usbip, follow the instructions here: https://docs.docker.com/desktop/features/usbip/

In a separate window, run the command:

    jamesoconnor@James-MacBook-Air usbip % env RUST_LOG=info cargo run --example host
    Compiling usbip v0.7.1 (/Users/jamesoconnor/usbip)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.25s
    Running `target/debug/examples/host`

Then in the docker container first need to grant access:

    root@8852fc8fd869:/# nsenter -t 1 -m

Next in the docker container list the available devices:

    root@8852fc8fd869:/# usbip list -r host.docker.internal
    Exportable USB devices
    ======================
     - host.docker.internal
      0-8-0: QinHeng Electronics : unknown product (1a86:55d4)
           : /sys/bus/0/8/0
           : Communications / unknown subclass / unknown protocol (02/00/00)
           :  0 - Communications / Abstract (modem) / AT-commands (v.25ter) (02/02/01)
           :  1 - CDC Data / Unused / unknown protocol (0a/00/00)

     0-10-0: Realtek Semiconductor Corp. : RTL2838 DVB-T (0bda:2838)
           : /sys/bus/0/10/0
           : (Defined at Interface level) (00/00/00)
           :  0 - Vendor Specific Class / Vendor Specific Subclass / Vendor Specific Protocol (ff/ff/ff)
           :  1 - Vendor Specific Class / Vendor Specific Subclass / Vendor Specific Protocol (ff/ff/ff)

     0-13-0: VIA Labs, Inc. : unknown product (2109:0102)
           : /sys/bus/0/13/0
           : Billboard / unknown subclass / unknown protocol (11/00/00)
           :  0 - Billboard / unknown subclass / unknown protocol (11/00/00)

     0-12-0: Realtek Semiconductor Corp. : unknown product (0bda:4ef0)
           : /sys/bus/0/12/0
           : (Defined at Interface level) (00/00/00)
           :  0 - Human Interface Device / No Subclass / None (03/00/00)

     0-11-0: Logitech, Inc. : Unifying Receiver (046d:c52b)
           : /sys/bus/0/11/0
           : (Defined at Interface level) (00/00/00)
           :  0 - Human Interface Device / Boot Interface Subclass / Keyboard (03/01/01)
           :  1 - Human Interface Device / Boot Interface Subclass / Mouse (03/01/02)
           :  2 - Human Interface Device / No Subclass / None (03/00/00)

      0-9-0: Logitech, Inc. : DELL Laser Mouse (046d:c063)
           : /sys/bus/0/9/0
           : (Defined at Interface level) (00/00/00)
           :  0 - Human Interface Device / Boot Interface Subclass / Mouse (03/01/02)

      0-7-0: Genesys Logic, Inc. : SD Card Reader and Writer (05e3:0749)
           : /sys/bus/0/7/0
           : (Defined at Interface level) (00/00/00)
           :  0 - Mass Storage / SCSI / Bulk-Only (08/06/50)

      0-6-0: Genesys Logic, Inc. : Hub (05e3:0608)
           : /sys/bus/0/6/0
           : Hub / Unused / Single TT (09/00/01)
           :  0 - Hub / Unused / Full speed (or root) hub (09/00/00)

      0-5-0: Genesys Logic, Inc. : Hub (05e3:0610)
           : /sys/bus/0/5/0
           : Hub / Unused / Single TT (09/00/01)
           :  0 - Hub / Unused / Full speed (or root) hub (09/00/00)

      0-4-0: Genesys Logic, Inc. : Hub (05e3:0626)
           : /sys/bus/0/4/0
           : Hub / Unused / unknown protocol (09/00/03)
           :  0 - Hub / Unused / Full speed (or root) hub (09/00/00)

      0-3-0: Realtek Semiconductor Corp. : RTL8153 Gigabit Ethernet Adapter (0bda:8153)
           : /sys/bus/0/3/0
           : (Defined at Interface level) (00/00/00)
           :  0 - Communications / Ethernet Networking / unknown protocol (02/06/00)
           :  1 - CDC Data / Unused / unknown protocol (0a/00/00)

      0-2-0: Genesys Logic, Inc. : Hub (05e3:0610)
           : /sys/bus/0/2/0
           : Hub / Unused / Single TT (09/00/01)
           :  0 - Hub / Unused / Full speed (or root) hub (09/00/00)

      0-1-0: Genesys Logic, Inc. : Hub (05e3:0626)
           : /sys/bus/0/1/0
           : Hub / Unused / unknown protocol (09/00/03)
           :  0 - Hub / Unused / Full speed (or root) hub (09/00/00)

And attach the desired device:

    root@8852fc8fd869:/# usbip attach -r host.docker.internal -b 0-10-0
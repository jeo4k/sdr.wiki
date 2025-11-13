# RTL-SDR on MacOS

* installed gnuradio; it works in MacOS, but ...
* The rte-sdr.com usb stick (dab-t+dab+fm+sdr) isn't supported in MacOS
* So look into running gnuradio from a linux docker container
* Installed docker.  There's still an issues with seeing the the USB device in the container.
* Found there's a usbip package to allow this: https://github.com/jiegec/usbip

After installing usbip, follow the instructions here: https://docs.docker.com/desktop/features/usbip/

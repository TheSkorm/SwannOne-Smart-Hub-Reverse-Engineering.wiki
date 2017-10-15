- nmap scanning the box (both UDP and TCP)
- port mirror and wireshark comms
- MITM the XMPP communication (needs client PEM and cert)
- interrupting the boot process to get into u-boot menu (I think this doesn't have uboot) using break key
  - I also wired up a relay to my FTDI DTR signal to a relay to power the cycle and then [scripted](https://gist.github.com/TheSkorm/8f3c315b7faa1db5d033df12df07763a) pressing keys and checking if the boot loader was interrupted by looking for the `Linux version` header
- trying to compile u-boot to boot off NAND - I was kind of just trying to guess the offsets at this stage
- trying to load new image via ymodem after SPL load
- trying to get SPL to boot off usb (lacking documentation)
- trying to get networking working on u-boot spl
- plugging things into the usb port
- magic sysreq
- trying the password from /etc/passwd directly - it's actually DES crypt'd 
- connecting the serial to a terminal server on port 23 and leaving it on the internet and wait for someone else to hack it
- asking for GPL sources
- unecrypting firmware

Once I had root things that failed
--
- reverse engineering how the private key is stored by decompiling in IDA - was easier just to dump memory of processes that had the cert in it.

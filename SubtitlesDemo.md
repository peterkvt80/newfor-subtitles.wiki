Generate teletext subtitles from a subrip subtitles file.
# Overview
A Raspberry Pi running a standard install of vbit2 can run teletext directly into a television. vbit2 has a network port which can accept commands. The Newfor-subtitles project can take a pre-prepared subtitles file and play it out into that command port.

# Requirements
* TV that supports analogue teletext
* Raspberry Pi Linux computer with vbit2 installed.
* Host PC with Processing3 installed and the Newfor-subtitles code.
# vbit2
Find the vbit2 project on Github and install it on the Raspberry Pi as directed by the Wiki. You should be able to view teletext services on the TV. You'll need to add an extra file to unlock the command port. Wherever your vbit.conf ended up, add this extra file called vbit.conf.override.
```
enable_command_port=true
command_port=5570
```
Then to test that you got it right, use netcat. (If you don't have it, install with sudo apt install netcat)
On the Raspberry Pi type
```
nc 127.0.0.1 5570
Y
```
It should reply with "VBIT620 Text Generator v2.4.10" if it is working.
No do an ifconfig command to find out what the IP address of the Raspberry Pi is.



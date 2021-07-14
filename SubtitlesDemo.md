Generate teletext subtitles from a subrip subtitles file.
# Overview
A Raspberry Pi running a standard install of vbit2 can run teletext directly into a television. vbit2 has a network port which can accept commands. The Newfor-subtitles project can take a pre-prepared subtitles file and play it out into that command port.

# Requirements
* TV that supports analogue teletext
* Raspberry Pi Linux computer with vbit2 installed.
* Host PC with Processing3 installed and the Newfor-subtitles code.
# vbit2
Find the vbit2 project on Github and install it on the Raspberry Pi as directed by the Wiki. You should be able to view teletext services on the TV. You'll need to add an extra file to unlock the command port. Wherever your vbit.conf ended up, add this extra file called vbit.conf.override. Don't forget to add a blank line t the end or it won't work.
```
enable_command_port=true
command_port=5570

```
Then to test that you got it right, use netcat. (If you don't have it, install with sudo apt install netcat)
On the Raspberry Pi type.
```
nc -v 127.0.0.1 5570
Y
```
It should reply with the version string "VBIT620 Text Generator v2.4.10". If it exited immediately then it could not make a connection.
Now do an ifconfig command to find out what the IP address of the Raspberry Pi is.

# Installing the subtitle client
Go to https://processing.org/download/ and install Processing3 on your PC.

Get the code for newfor-subtitles. I recommend cloning it into a suitable folder.
You'll end up with a "newfor-subtitles" folder. You need to rename this to "newfor" because that is how Java works.

Next you have to edit newfor.xml. The IP address of your Raspberry Pi is needed now. Change the value in <piaddress> to that IP address.
```
<newfor>
	<piaddress>127.0.0.1</piaddress>
	<piport>5570</piport>
	<filename>/home/peterk/dev/newfor/kat.srt</filename>
</newfor>
```
Now start Processing3 and load and run the newfor sketch and it should work.



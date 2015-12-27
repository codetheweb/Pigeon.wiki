Either SSH into your board or connect a monitor if the board supports it.  Most likely, there is a tutorial available online to setup SSH for your specific board.  Here are some tutorials for common boards:
- [Raspberry Pi](https://www.raspberrypi.org/documentation/remote-access/ssh/)
- [Beagle Bone](https://learn.adafruit.com/ssh-to-beaglebone-black-over-usb/overview)
- [C.H.I.P.](http://getchip.github.io/chipdocs/#ssh)

Once you have a command line prompt, run `curl http://git.io/vE3qX -L | sudo sh`.  That's it.

To access Pigeon, type in the IP address supplied at the end of the install script into your browser.

The script has only been tested on the Raspberry Pi, but it should work on most Linux systems.  If you run into trouble, take a look at the script - it's pretty simple.  Otherwise, open an [Issue](https://github.com/codetheweb/Pigeon/issues).
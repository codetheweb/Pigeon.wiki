Using a UPS is highly recommend.  It gives your single board computer enough time to shut down properly, without which it could become corrupted.

Boards that run off 5 volts will work with pretty much any external batteries made for smartphones that can charge themselves and provide energy to your board at the same time.  An example would be TeckNet's [Power Bank](http://www.amazon.com/dp/B00FBD3MVA/).  Make sure that it can output at least 1 amp.

To use the battery, install [UPSD](http://raspi-ups.appspot.com/en/software.jsp).  Then execute `sudo echo "sudo shutdown now" > /usr/lib/upsd/power_outage`.
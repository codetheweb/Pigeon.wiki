Overclocking, memory splitting, and changing the hostname will all be done in the built-in configuration tool.  To use it, run `sudo raspi-config`.

![Raspberry Pi Config - main screen](http://i.imgur.com/CKMELbR.png)

## Overclock
Select option 8, and choose an overclocking profile.  *Turbo* can sometimes corrupt SD cards, so make your selection with caution.

## Memory Split
From the main screen, select option 9, then A3.  *I haven't tested GRIP on the Raspberry Pi yet, so I don't know what the optimal split is.*  If GRIP takes advantage of the GPU, 128 or 256 should be good.  Otherwise, most of the memory should go to the CPU (so 16 or 32).

## Hostname
From the main screen, select option 9, then A2.  I like to change it to `vision`, so when I'm on our team's network I can just type [vision.local](vision.local) to access the settings.


There are 3 things I need in order to add support for a new device. Should you provide them to me, nMAC should soon work on your device.

1. **Your device's name and model.**

1. **The location of your MAC file.** This is the trickiest point to find as it can completely vary by device. The file is usually stored under persistent, system partitions where it will stay unaltered across re-installs and resets.

3. **The content of your MAC file.** It is easiest if you just send me your MAC file, but make sure you mask/replace your MAC address first
***
! I have to know how to modify the file to change your MAC. Also, in order to make things safe, I create a RegEx pattern that must perfectly match the user's MAC file before any action is taken.
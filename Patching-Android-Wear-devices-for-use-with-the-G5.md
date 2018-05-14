There are some bugs present on most Android Wear smartwatches which prevent them working correctly with the G5.

The only way we could find to fix this problem was to modify the rom of the watch itself. Each watch seen so far requires slightly different handling and so individual guides and packages have been produced to perform the task for each type of smartwatch.

The procedure involves unlocking the bootloader of the watch and applying a patch to the firmware/rom using a custom recovery app. __This isn't trivial and will almost certainly invalidate the watch manufacturer's warranty, but it appears to solve the problem well.__ 

To make the process as easy as possible, all of the required files and a **PDF guide** are bundled together in a zip file called a "care pack"

Watches supported so far, click to download the care pack:

* [Asus Zenwatch 2 (models WI501Q & WI502Q) care pack ZIP download](https://drive.google.com/open?id=1Gk_Fbi98AkjLmSBTmVJ7_pq9dy7xF7Ld)
* [Asus Zenwatch 3 (model WI503Q) care pack ZIP download](https://drive.google.com/open?id=1SjIUQ5A6Gsa6dHOxjFF09vzOS8UCA0-T)
* [Huawei Watch care pack ZIP download](https://drive.google.com/open?id=1zYUDeJr2Xp__aZhQwVzTK6fbwTH8ErgT)
* [LG G Watch (model W100) care pack ZIP download](https://drive.google.com/open?id=1z2ovSF66V_k7H49Wi_VHuBqPi0_2xpwk)
* [Polar M600 Nougat 7.1 watch care pack ZIP download](https://drive.google.com/open?id=1kuwtUWlqOfn41o3ArFU4V4SMlg5WfmUd)
* [Polar M600 Oreo 8.0 watch care pack ZIP download](https://drive.google.com/open?id=15Rk9sXvYMlGHRTknR6NlvNdx73uuDsBg)
* [Huawei Watch 2 care pack ZIP download](https://drive.google.com/open?id=1vls9Vh1tRqAwSpqcHG71EvWhfuooDhn3)

After patching you probably should uninstall / reinstall the xDrip wear watch face to ensure it can fully take advantage of demigod mode.

Any problems, first try rebooting the watch then use the Disconnect/Reset system menu option to reset the watch if that doesn't correct it.

If you get prompted for a manufacturer upgrade and install it then it will undo the patches and there is unlikely to be a patch for the newly upgraded version. If the pop-up is annoying, please contact jamorham and I can find a way to disable it for you.

***

[_patch technical information_](https://gist.github.com/jamorham/8f57dcf0821e0327e22fbe7041bd738f)
There is, I think, also a very simple and easy way. I’ m under the impression that the above, with added color schemes and all is way more complicated than how I got it working. I will describe it here for you and hopefully everyone can easily understand and reproduce that, just from reading it.

First of all, I have two Novation Launchpads NOVLPD01. They were first released in 2009 and appeared *not* to be 'class compliant'  (which means they don’ t work under Linux; someone built a driver for it however, https://sourceforge.net/projects/drivernovationl , but that did not work for me, having the latest Ubuntu Studio version and I would probably have to go back to a very old Ubuntu release (I tried several releases, but I could not get it working); also only releases based on Debian are supported by that driver). I was confused by that, because the latest Novation (2019), the MKII, is class compliant, as stated on the website (https://novationmusic.com/launch/launchpad). Also the older S version, which was released next after the NOVLPD01, is class compliant; https://d2xhy469pqj8rc.cloudfront.net/sites/default/files/novation/downloads/4700/launchpad-s-prm.pdf

Anyway, not getting it to work under Ubuntu studio, was enough reason for me to switch to Windows 10 pro. 
Here you can download the Windows 10 driver for the NOVLPD01: https://customer.novationmusic.com/support/downloads?brand=Novation&product_by_type=481&download_type=all

Now, there are a couple of things important to get the Launchpad working with GO, including the Led’s. 

1. In GO a sound driver has to be selected an working fine.
2. The Novation has to be selected, not only as Input MIDI device (standardly checked), but  as Output MIDI device as well (standardly switched off). Of course they have to be connected and recognized by GO). 

How to make the 2nd setting? Make sure the Novation(s) ar checked! (otherwise the Led' s won' t burn for sure; they have to receive a MIDI signal for that and so, seen from GO, they have to be set as Output device as well...)

![](https://www.hymnody.net/Pictures/NovationSetAsMidiOutput.png
)

Now go to the console overview of GO, which shows the organ and the stops. Then right click on one of the stops. Then hit a key on the Launchpad (the button you want to correspond with the stop on the screen).

![](https://www.hymnody.net/Pictures/setting%20stops.png
)

Originally it says, at 'Event' 9x Note, but that should be changed to ' 9x Note  **On Toggle**'

Now go to the Send tab. Then at 'Devices:', select the MIDI Out device name (with number) that matches the Launchpad you' re setting right now. Then make the settings like this:

![](http://www.hymnody.net/Pictures/SentTab.png
)

The number should be taken over from the Receive tab at DATA and match with it exactly; in this case no. 16.

Now here it also is important that **at ‘Event’ the following is chosen: 9 x Note**  (This makes sure the light can switch both on and off; if only on or off is selected, it would stay resp. on or off; that is not what one wants.)

If it is setup like this, the lights will turn on (bright yellow) if the registration is pulled/on and turn off when turned off. This also works vice versa. When it is turned on on the screen, the corresponding button on the Launchpad also lights up.

Don' t forget to export the settings and name them after the organ-sample and the used MIDI console (I have a 3 keboard stack and a single MIDI keyboard at my other screens; all on one same PC). That is done in File, Eport Settings. It should be something like this. Most important thing is it is saved and recognizable (keep in mind that you may store more settings for different consoles from more samplesets):

![](http://www.hymnody.net/Pictures/exported%20settings.png
)

![](http://www.hymnody.net/Pictures/WorkingLaunchpad.jpeg
)

Look how the yellow lights above (mid left) correspond to what can be seen on screen (Right  Jamb)

For anyone who gets curious how my console looks: Here is how I built it: 
https://www.hymnody.net/Pictures/HowIbuiltMyVPO.pdf
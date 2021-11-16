A physical console is nicest to play when it has motorised drawstops or tablets. This short note shows how I configured a organ to have its virtual stops controlled by MIDI messages from the external hardware and how to send messages to the hardware if the virtual stops are altered by combination pistons of on-screen clicks.

The screen-shots involve a little cheating as my testing hardware stops are actually interfaced on the same computer as GO so the MIDI wires are software ones implemented by the LoopBe utility ([https://nerds.de/en/loopbe1.html](https://nerds.de/en/loopbe1.html)).

In the Audio/Midi menu choos Midi & Audio Settings and the MIDI Devices tab

![MIDIPorts.png](https://sourceforge.net/p/ourorgan/wiki/Controlling%20stops%20with%20external%20controls/attachment/MIDIPorts.png)

Click the* MIDI-Output-Device...*  button. This dialog will appear

![OutputDevImage.png](https://sourceforge.net/p/ourorgan/wiki/Controlling%20stops%20with%20external%20controls/attachment/OutputDevImage.png)

Select the MIDI device which relates to your physical stops and click OK. Click OK to close the Midi & Audio Settings dialog.

Next, one by one, you configure your stops associating a virtual stop with MIDI messages to and from the real one. Right click a virtual stop. The following dialog will appear with the *Receive* tab selected

![RightClickedStopBlnk.png](https://sourceforge.net/p/ourorgan/wiki/Controlling%20stops%20with%20external%20controls/attachment/RightClickedStopBlnk.png)

Click *Listen for Event* and operate the physical stop. The fields of the dialog will be filled in corresponding to the channel/note etc. used by the hardware so you will get something like

![RightClickedStop.png](https://sourceforge.net/p/ourorgan/wiki/Controlling%20stops%20with%20external%20controls/attachment/RightClickedStop.png)

Now move to the *Send* tab. This will initially be blank or greyed out (or perhaps have an old configuration!)

![RightClickedSendBlnk.png](https://sourceforge.net/p/ourorgan/wiki/Controlling%20stops%20with%20external%20controls/attachment/RightClickedSendBlnk.png)

Click the *Copy current receive event* button. The dialog will populate with numbers that are the same as the automatic detection put into the Receive tab.

![RightClickedSendSet.png](https://sourceforge.net/p/ourorgan/wiki/Controlling%20stops%20with%20external%20controls/attachment/RightClickedSendSet.png)

Click OK. Now test that clicking the virtual stop changes the real one and using the real one changes the virtual stop.

Repeat right-clicking all the virtual stops that you wish to control with real ones.

Don't forget to Save the organ or all your work will be lost (without warning) on shutdown.

This page will become redundant when the Help file is updated to describe the *MIDI Output Device* and *Copy current receive event* buttons.

Hope this helps someone else.
 
Published by John Prentice under the GPLv2 or later (12 April 2019)

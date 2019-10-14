# Keyboard Monitoring

In this tutorial, we will use IRPMon to monitor keyboard events in order to discover how Windows handles keyboard at the level of the Keyboard Class Driver (**kbdclass.sys**).

The Keyboard Class Driver is registered as an upper filter for the Keyboard device setup class which means it gets notified whenever a new keyboard is connected to the computer regardless of the connecting interface. Since the main goal of the driver is presenting an unified keyboard interface to upper layers of the operating system, it never misses a chance to attach to and monitor events emitted by the newly connected device.

We will use IRPMon to monitor how the upper layers of the system communicate with **kbdclass.sys** to obtain information about user`s keyboard activity. This can be seen as key logging, an activity usually performed by malware. However, nobody ever claimed that IRPmon can be used only to accomplish clearly nice things only. In addition, **kbdclass.sys** is not a good place for keyloggers, if their authors need accurate results.

Since keyboards play an important role in communication between the user and her machine, it would be best to have at least two of these devices connected and use IRPMon to monitor only one of them. This way, we will be still able to work with the machine even if something goes wrong with the keyboard being monitored. Probably the best option is to use a laptop with an extra USB keyboard attached to it.

To start monitoring keyboard events, we need to run IRPMon, select the **Select Driver / Device...** menu item and search for the **kbdclass** driver (**\Driver\kbdclass**) in the list of drivers we may monitor. In my case, we see that the driver has placed its two devices into two device stacks. In more precise terms, the **\Device\KeyboardClass0** represents the main keyboard of my laptop that is displayed as connected via the good old PS/2 interface, and the **\Device\Keyboardclass1** device represents the extra USB keyboard. As mentioned above, we will go for the PS/2 keyboard, so we mark it as hooked and press OK to start the job.

Now, lets press a key X on the PS/2 keyboard. We can see that **kbdclass** is queried for keyboard events by an IRP_MJ_READ IRP. An interesting fact is that the driver pends an incomming IRP until a keyboard event occurs. That explains why the last event reported by IRPMon is an incomming read IRP - this IRP waits for a keyboard event in the future. 

Also, such theory explains why the events reported during the first X press differ from those reported for the second one. When the X key was pressed for the first time, **kbdclass** just completed a pending IRP. Since this IRP arrived to the driver way before IRPMon started its actions, the tool does not see its completion. However, it sees a new read IRP sent by the kernel to receive future event, which is a release of the X key. 

As we can see, key press and key releases are treated as distinct events. That allows the software to easily detect when multiple keys are pressed at once. The hardware (the PS/2 interface at least) reports these events as distinct too.

There exist some documentation around **kbdclass**. It is also possible to find its source code inside the Windows Driver Development Kit (DDK). Examination of the code reveals an interesting thing - as a reaction to an IRP_MJ_READ request, the driver does not send any IRPs down the device stack. It actually performs no action at all. So, how it gets notified when the user hits a key? 

We can either extract this information from the **kbdclass** source code, deduce it from the documentation, or use IRPMon to monitor what the driver does early after attaching to a newly connected keyboard device. We can accomplish this by monitoring requests to the driver we see just below **kbdclass**. Since we are interested in monitoring of a device that does not exist yet, we need to instruct IRPMon to monitor requests sent to devices not known to the tool. This can be accomplished by simply checking the New devices menu item as Figure below shows.

As for connecting a new keyboard to the machine, we have two options: disconnect and reconnect the USB keyboard (which means we needd to monitor the **kbdhid** driver), or disable and re-enable the PS/2 keyboard device in the Device Manager. I decided to use the latter approach. 

After connecting the keyboard (or enabling it in the Device Manager), we may se quite a lot of requests detected by IRPMon. Most of them are rleated to the fact that keyboards are Plug&Play (PnP) devices and the system uses these requests to retrieve their various details. For our case, only the `IOCTL_INTERNAL_KEYBOARD_CONNECT` request is interesting. We can even look into documentation to see what it actually does.

The **kbdclass.sys** driver actually uses the request to register itself as a driver responsible for receiving keyboard events from the hardware. When an event occurs, the hardware driver gathers details about it and calls the callback provided by **kbdclass**. This way, **kbdclass** gets informed on anyhting related to keyboard.

similar approach can be taken to research how the Mouse Class Driver (**mouclass.sys**) does its job. It works more or less the same way - by far the biggest difference is that it works with mice, not keyboards.

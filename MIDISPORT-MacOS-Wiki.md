Welcome to the [midisport-macos](https://github.com/leighsmith/midisport-macos) wiki!

In addition to the [README.md](https://github.com/leighsmith/midisport-macos/blob/master/README.md) file, this page is intended to indicate the current status of the project. Since the audience for this document and software can be expected to range from musicians looking for a solution to continuing support for their hardware, through to developers looking for software details, the goal of this wiki is to be of a more readable nature to end users, with developers addressed by the README in greater detail.

At the moment, there are three main issues preventing the driver being usable to non-developer users:

1. [Different drivers are created when the firmware is downloaded](https://github.com/leighsmith/midisport-macos/issues/3). Multiple versions of the device appear in Audio MIDI Setup.app, and the connections between drivers and devices in Audio MIDI Setup.app don't stay matching to the enabled driver. This is the major issue which prevents use of the driver for music production.
2. [An updated packaging utility to produce an easily installable driver is needed](https://github.com/leighsmith/midisport-macos/issues/1). Without this, knowledge of Xcode and development systems is needed to test the software. 
3. Support for the multiple other MIDISPORT compatible devices M-Audio produced. Further support needs to be added with testing.

Some of these issues already have bug tracking issue pages created, so all discussion can be found there, in detail. 


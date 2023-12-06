This repo contains Windows software for the ancient Diamond Rio 500 MP3 player. If you still have this little gem and don't want to toss it, you've come to the right place.

![Diamond Rio 500](http://i352.photobucket.com/albums/r341/ladipro/41KNTRWRMXL.jpg)

## Driver
As far as I know, no 64-bit Windows driver has ever been released for this device. Worry not, the driver is available for download [here](https://github.com/ladipro/rio500/releases/tag/1.0.0). It is based on the Generic USB Driver DDK sample, the magic is really just in the way IOCTLs are passed down to IOCTL_INTERNAL_USB_SUBMIT_URB, which was figured out by reverse engineering the original x86 driver.

The driver works on Windows 7, 8, and 10. Unfortunately, since the driver is unsigned, you will have to enable "test mode" by running

`
bcdedit /set TESTSIGNING ON
`

or follow one of the alternative ways to enable loading of test signed drivers described [here](https://www.raymond.cc/blog/loading-unsigned-drivers-in-windows-7-and-vista-64-bit-x64/).

## File management software
The original piece of garbage shipped with the device is not worth any attention and probably won't work anymore anyway. I am planning to build something reasonable and put it here. In the interim, please use RioFXP, available for download here:

[http://duncanthrax.net/riofxp/](http://duncanthrax.net/riofxp/)

This software works on all modern Windows operating systems, both 32-bit and 64-bit. One caveat though. There is a bug in how the COM object enumerates USB devices. If you can't get RioFXP to connect to the Rio, tweak CRio500::OpenDriver() to look for a device with "vid_0841" in the name. Or ping me and I'll help you.

### Work in progress

What if I told you... :-)

![Shell extension teaser](http://i352.photobucket.com/albums/r341/ladipro/teaser2.png)

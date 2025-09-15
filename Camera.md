### Description:
Our system makes use of a camera attached to a 4mm lens and an infrared filter. Each camera connects to a local computer via USB3 and produces an .mp4 video file every 4 hours (recording time is adjustable). We record/output at a scaled resolution of 640x512 at 30 fps. 

The Digital Homecage system has a perpetually lit infrared(IR) LED backlight behind a translucent acrylic plexiglass panel (1/4” x 13.5” x 24”), which diffuses the IR light, allowing for even illumination. The wavelength of the infrared light falls below the detection threshold for mice, allowing for continuous recording, even in dark hours. 

There are 3 possibilities for recording video data: 

1) Video Only (Using Bandicam Video Recorder)
2) Video With Frame Times Captured via Software (Using Streampix8 with the Timestamp Logger Custom Module)
3) Video With Frame Timestamps Captured via Software and Hardware (Using an Intan RHD USB interface board; For precise electrophysiology alignment)

We will use HomeCageScan (a commercial rodent behavioral analysis software), which uses .mp4 files, to analyze our recorded videos. 

***

### Components:

1. [Camera: CABR133, 1280 x 1024 1/2" Monochrome CMOS USB3 Camera Basler Ace U acA1300-200um;](https://machinevisionstore.com/Catalog/Details/970) Camera Software/Camera Settings
2. [Lens: LSBR200, 1/2.5" 4 mm 5 MegaPixel Lens, Basler C125-0418-5M](https://machinevisionstore.com/Catalog/Details/1461)
3. [IR filter: FRMS208, NIR Bandpass Filter, 46.0 mm Thread Midwest Optical Filters](https://machinevisionstore.com/catalog/details/5896)
4. [Lens adapter for IR filter: LSBR903, Filter Adapter for Basler Lens](https://machinevisionstore.com/Catalog/Details/1467)
5. [Data and power cable for camera: CABR133](https://www.edmundoptics.com/p/usb-30-locking-cable-3m-length/29172/)
6. Camera stand: 3D printed.  URL: TBD

***

# Diagrams(Pins are important for timestamping frames for ephys/behavior coupling):

![Basler Ace acA1300-200um Pin and Line ](https://user-images.githubusercontent.com/83973317/207491280-e0e9d699-4c69-4da8-9912-59d71e78a25f.png)

**Images needed**

### 3-D Print files for camera tripod:



### General Software/Drivers needed (More specific instructions below):

### 1) DOWNLOAD BASLER PYLON FIRST:

a) Download Basler Pylon v.6.2 from here: [https://www.baslerweb.com/en/downloads/software-downloads/software-pylon-6-2-0-windows/](https://www.baslerweb.com/en/downloads/software-downloads/software-pylon-6-2-0-windows/)

b) Download Basler Pylon runtime from here: [https://www.baslerweb.com/en/downloads/software-downloads/runtime-pylon-6-2-0-windows/](https://www.baslerweb.com/en/downloads/software-downloads/runtime-pylon-6-2-0-windows/)

**For video recording WITHOUT electrophysiology (Option 1, aka you're not recording the time of each frame):**

Purchase the full version of Bandicam video recording software (~$45; 1 license per camera): [https://www.bandicam.com/](https://www.bandicam.com/)

**For video recording WITH electrophysiology (Option 2 or Option 3, aka recording timestamp of each frame via software or via software and hardware, respectively):**

Purchase Streampix8 (~$1495; 4 (or maybe even more) cameras per license/computer.)

# VIDEO RECORDING SETUP, DO THIS FIRST:

Do this before installing Bandicam (If you're ok with recording video but no frame timestamps ) OR Streampix (Where every frame on a recorded video can be timestamped via coupling a GPIO line on the camera to a digital in channel on INTAN RHD USB Interface):

Cameras must be properly set up with Basler Pylon before they can be used with Bandicam or streampix. If you fail to do this, you will have SEVERE AND EXPERIMENT RUINING camera issues when cameras are unplugged/camera computer power is cycled. 

1) Follow steps 1 and 2 in the ["1) DOWNLOAD BASLER PYLON FIRST:"](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Setting-up-Streampix) found in the "Setting up Streampix" section of the wiki to install the correct version of Basler Pylon.

NOTE: PYLON is extremely annoying with regards to how it handles mouse scroll wheel inputs. You could change settings without even noticing while scrolling down a page. DO NOT USE MOUSE SCROLL WHEEL WHILE CHANGING PYLON SETTINGS.

Another annoyance with pylon is that the camera must be toggled open to change settings, but the camera must NOT be continuously shooting.
Toggle Open means the camera is active/on in basler pylon. Continuously Shooting means capturing or "seeing" new frames. If you move your hand in front of the camera, you'll see it when the camera is Continuously Shooting. 
To change camera settings. Toggle the camera OPEM with the pylon gui (top left button, under file usually), but DO NOT select Continuous Shooting (Video Camera Button).
After you change the settings you want, you can enable Continuous Shooting to see the changes you made. 
[SEE THESE VIDEOS MADE BY LEZIO](https://drive.google.com/drive/folders/1UsHu8wqjX_w_g1SUQhUc7NcvFjpvGYbF?usp=sharing). WALK THROUGH THE VIDEOS IN NUMBERED ORDER (Most of the settings shown in these vids are correct)

Overview: We'll change the camera settings below, but that will only change the settings currently. If the camera is unplugged or the camera PC power is unplugged, it will reset to factory default settings. So after changing settings to what you want, we will then save the settings in a User Set (a configuration containing the settings we want) and then select this new User Set as the default User Set, so that this new user set is loaded by default if the camera is turned off/on or becomes unplugged.

Camera Settings to change (only change the settings mentioned here, and change them to the values mentioned here. Some settings wont be changed at all. Also, some versions of pylon have settings moved to other tabs :():

NOTE: You will have to manually change these setting for each camera. Complete all the steps below for one camera, then move to the next one. 

### 1) Image format Control Tab in pylon: 
Binning Horizontal Mode: Average<br/>
Binning Horizontal: 2<br/>
Binning Vertical Mode: Average<br/>
Binning Vertical: 2<br/>
This will should change the resolution (width and height in image format control) to 640x512. If the resolution is not at 640x512, grab the width and height sliders and drag them all the way to the right.
If you can't change the binning modes, make sure you DON'T have Continuous Shot active.

### 2) Acquistion Control Tab in pylon:
Shutter Mode: Global<br/>
Exposure Auto: Off<br/>
Exposure Mode: Timed<br/>
Exposure Time: 5000.0us (This changes the sensor exposure, but you will have to also play with the lens exposure so that it looks "right" with the box lid close. Err on the side of too bright, vs. not bright enough. The lens exposure is hard to standardize across all the boxes.)<br/>
Sensor Readout Mode: Normal<br/>
Enable Acquisition: Check this Box/Select this box<br/>
Acquisition Frame Rate: 30 (it will change to slightly above 30)

### 3) Digital I/O control Tab in pylon:
Line selector: Line 4<br/>
Line mode: Output<br/>
Line Source: Exposure Active<br/>
Line Inverter: Box is CHECKED<br/>

### 4) User Set Control Tab in pylon: Allows you to save these settings, as well as control the default settings that the camera loads when it's unplugged/re-plugged.
To save the changes I made above to User Set 1 FOR THIS CAMERA ONLY.
1) User Set Selector: User Set 1<br/>
2) User Set Default: User Set 1<br/>
3) User Set Save: Execute<br/>
4) User Set Load: Execute<br/>

# To install and activate Streampix:

1) Download Streampix USB dongle driver as described in ["2) DOWNLOAD STREAMPIX:"](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Setting-up-Streampix) found in the "Setting up Streampix" section of the wiki to properly download Streampix8.

2) Follow Step c in link above during installation to install Streampix8 with "Timestamp Logger" custom module (for software recording frame times for option 2 and 3).

3) Follow instructions [here](https://www.norpix.com/support/wibu.php) to activate the USB dongle key and streampix software. Streampix license MUST be activated before you can actually see the camera feed on streampix software:

4) Then, follow Lezio Bueno's tutorials on setting up the streampix environment: [https://drive.google.com/drive/folders/1UsHu8wqjX_w_g1SUQhUc7NcvFjpvGYbF?usp=sharing](https://drive.google.com/drive/folders/1UsHu8wqjX_w_g1SUQhUc7NcvFjpvGYbF?usp=sharing)

A copy of the manual for streampix8 can be found here: https://www.ads-img.co.jp/wp-content/uploads/StreamPix.pdf
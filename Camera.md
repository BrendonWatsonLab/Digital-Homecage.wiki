## Description:
Our system makes use of a camera attached to a 4mm lens and an infrared filter. Each camera connects to a local computer via USB3 and produces an .MKV video file every 4 hours. Currently, we use a custom version of Open Broadcast Software (OBS) to record/output at a scaled resolution of 640x512 at 30 fps.

The Digital Homecage system has a perpetually lit infrared(IR) LED backlight behind a translucent acrylic plexiglass panel (1/4” x 13.5” x 24”), which diffuses the IR light, allowing for even illumination. The wavelength of the infrared light falls below the detection threshold for mice, allowing for continuous recording, even in dark hours. The .mkv video files are ultimately converted to .mp4 files on BB-Overseer via HandBrakeBatchBeast (HBBB).

Note: .mkv files are much larger in size than .mp4 files. However, the .mkv format allows for some playback of corrupted files, which .mp4 does not support.

We will use HomeCageScan (a commercial rodent behavioral analysis software), which uses .mp4 files, to analyze our recorded videos. So we have to convert the original .mkv video files to .mp4.


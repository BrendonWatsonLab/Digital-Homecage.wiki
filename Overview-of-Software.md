## Acquisition software: 
- **Arduino Software: [Food_hopper_pho](https://github.com/BrendonWatsonLab/Food_hopper_pho)** - triggers food/water dispense based on beambreaks
- **LabJack Software V1 (No longer supported): [phoBehavioralBoxLabjackController](https://github.com/BrendonWatsonLab/phoBehavioralBoxLabjackController)** - records food/water beambreak and dispense events.  Also records running wheel and keeps light on 12 hours per day
- **LabJack Software V2: [FVSLJ](https://github.com/BrendonWatsonLab/FVSLJEdits)** - a revamped Python-based version of our V1 software. This makes data acquisition continuous instead of only recording state changes. 

## Video software:
- **Bandicam** - Acquisition every 4 hours using WindowsTaskScheduler
- **NorPix: StreamPix** - Acquisition every hour using an external synchronizing pulse using RaspberryPi and crontab
    - [StreamPix Setup](https://github.com/BrendonWatsonLab/Digital-Homecage/wiki/Setting-up-Streampix)
    - [RaspberryPi Synchronization](https://github.com/BrendonWatsonLab/RaspberryPiCode)
- **HandBrakeBatchBeast** - Converts acquired videos to **.mp4** for Homecage scan
- **HomeCageScan**: Purchased from Cleversys
    - [How-to guide](https://docs.google.com/document/d/1BIsjZtNsuMaOq5ziumMQjYdiXtC4-UafzV4GktJ9SPc/edit?tab=t.0#heading=h.lfh58akjula0)
    - [How-to video](https://drive.google.com/file/d/17uHlfRMXB4aqPDGcPiSfxbNadX51Lk2n/view?usp=drive_link)

## Wrangling code:
- [Overview/Description of approach](https://docs.google.com/document/d/1YgRCg7dPEeg8C5bJquGabKxEmyOUOG_D/edit?pli=1)
- **Links to intake code**
- **Quantificaiton and plotting**

## All DHC software can be found in the DigitalHomecageSoftware repository:
[DigitalHomecageSoftware](https://github.com/BrendonWatsonLab/DigitalHomeCageSoftware)
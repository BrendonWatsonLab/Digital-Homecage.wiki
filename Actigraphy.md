<details>
<summary> Actigraphy Generates: </summary>
<br> 
dsfas


</details>



The actigraphy code can be found [here](https://github.com/BrendonWatsonLab/Actigraphy). As of 5/14/2023, use the master branch.

Actigraphy requires Matlab and the [develop branch of PhoWatsonCommonMatlab](https://github.com/BrendonWatsonLab/PhoWatsonCommonMatlab/tree/develop) to be downloaded as well.


***


### How to run Actigraphy:
(as of 5.14.23)

1. Open Matlab. Navigate to ActigraphyRun.m

2. Change FoundVideoFilesPath to the where FoundVideoFiles.mat should be saved.<br>
     (More details about FoundVideoFiles.mat and the other variables and functions used in actigraphy can be found below)
     <details>
     <summary> Example: </summary>
     <br> If you want FoundVideoFiles.mat to be saved in C:\Documents\Experiment01\Cohort01:

     ```matlab
     FoundVideoFilesPath = 'C:\Documents\Experiment01\Cohort01';
     ```
</details>

3. Change BBParenthPath such that it is the folder which contains all other BB folders.</br>
     <details>
     <summary> Example: </summary>
     <br>

     If C:\Documents\Experiment01\Cohort01\Videos contains videos for each Behavioral Box/Digital Homecage in individual folders like so:</br>

     BB01</br>

     BB02</br>

     BB03</br>

     ```matlab
     GeneralOutputsPath = 'C:\Documents\Experiment01\Cohort01\Videos';
     ```
</details>

4. Change GeneralOutputsPath to where the tables, plots, and merged_actigraphy folders should be saved.</br>
     <details>
     <summary> Example: </summary>
     <br> If you want tables and plots C:\Documents\Experiment01\Cohort01\Actigraphy Results:

     ```matlab
     GeneralOutputsPath = 'C:\Documents\Experiment01\Cohort01\Actigraphy Results';
     ```
</details>

5. TODO: Doublecheck if there is hardcoded video folder location in BatchAnalyzeVideos.m<br>

6. In the Command Window at the bottom of the screen, type in:<br>

```matlab
     ActigraphyRun
```

7. Wait. Actigraphy should take approx 1hr to generate actigraphy for 4hrs of video. 

***

### Summary of Actigraphy Steps:


<details>
<summary>1) BatchProcessVideoFileAnalyzer.m</summary>
<br>

> BatchProcessVideoFileAnalyzer.m iterates over .mp4 video files produced by the Digital Homecages, and creates an output FoundVideoFiles.mat data file containing a list of video files and metadata about them. Next, it uses this list of found video files to loop through them and compute actigraphy data for each of them. This data is saved out to a video-specific actigraphy file (meaning 1 per video) in the actigraphy directory/bbID folder. It tries not to over-write previous results, and it stores a list of the videos that have been processed in a variable named all_videos_output_data stored within FoundVideoFiles.mat.<br>
Estimated Runtime: ~1hr per 4hr video

</details>

<details>
<summary>2) CombineActigraphyOutputResults.m </summary>
<br>

> CombineActigraphyOutputResults.m loops over the per-video actigraphy produced in the previous stage to produce a concatenated actigraphy file named "MergedBoxActigraphyData_BB00.mat", where 00 is the BBID. The result will be one actigraphy file per box/Digital Homecage. The structure of the output is similar to the form of the FoundVideoFiles.mat in terms of its variables, which it was inspired by.
The current boxes included in processing can be changed by setting the corresponding entry in "current_included_bbIDs" to true or false.<br>
Estimated Runtime: <10 minutes per box.
</details>

<details>
<summary>3) ProduceActigraphyFinalOutputTable.m</summary>
<br>

> Loads the raw actigraphy data vectors from the concatenated file produced in the previous step, and builts a MATLAB "timetable" structure from them to allow for efficient binning and processing of data. It optionally saves out a MergedBoxActigraphyData_BB00_Timetables.mat file just in case you don't want to repeat this step for multiple analysis. The runtime of this step is fairly low compared to the others though. Finally, it bins and analyzes the timetable and produces the final plots for variables of interest.<br>
Estimated Runtime: <5 minutes per box.
</details>

<details>
<summary>4) ProduceActigraphyFinalPutputPlots.m</summary>
<br>

> Loads the binned timetable files produced in the previous step, and plots them.<br>
Estimated Runtime: <1 minute per box.
</details>


***

Main Run of Actigraphy in BatchAnalyzeVideo.m:

Here is what the **first** frame of an example video would look like, as captured by the camera. (imshow(readFrame(v,'native')):<br>
<img src="https://github.com/BrendonWatsonLab/Digital-Homecage/assets/83973317/c0cb1797-16b4-4a54-a157-5d7f8070e2d2" width="637" height="510"/><br>

In the main run of BatchAnalyzeVideo.m, we invert the image:
```matlab
curr_greyscale_frame = imcomplement(rgb2gray(readFrame(v, 'native')));
```
<img src="https://github.com/BrendonWatsonLab/Digital-Homecage/assets/83973317/6c602309-4b6e-4478-8c19-19c0c0f9c1f0" width="638" height="509"/><br>
Next, we set this frame #1 as the previous frame so when we iterate to the next frame, we can calculate the number of pixels that change between frame #1 and frame #2<br>

NOTE: MATLAB's readFrame reads the next available frame.

Next, we read frame #2 and get the inverted image. 

Then we calculate the absolute value of the difference between the current greyscale frame and the previous greyscale frame. 
```matlab
inter_frame_change = abs(curr_greyscale_frame - prev_greyscale_frame);
```
To get the number of pixels that had a >1 change in pixel value between the previous frame and current frame (aka the number of pixels that changed >1 pixel value, regardless of the magnitude of those changes):

```matlab
results.num_changed_pixels(i) = sum((inter_frame_change > 1),'all');
```

To get the total change in pixels between the previous frame and current frame (aka the mangitude in change in pixel values between the current frame and previous frame)
```matlab
results.total_sum_changed_pixel_value(i) = sum(inter_frame_change,'all');
```

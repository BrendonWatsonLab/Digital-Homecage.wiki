# Actigraphy

The actigraphy code can be found [here](https://github.com/BrendonWatsonLab/Actigraphy). As of 5/14/2023, use the master branch.

Actigraphy requires the [develop branch of PhoWatsonCommonMatlab](https://github.com/BrendonWatsonLab/PhoWatsonCommonMatlab/tree/develop) to be downloaded as well.

***

Actigraphy Steps:


<details>
<summary>1) BatchProcessVideoFileAnalyzer.m</summary>
<br>
BatchProcessVideoFileAnalyzer.m iterates over .mp4 video files produced by the behavioral box project, and creates an output  FoundVideoFiles.mat data file containing a list of video files and metadata about them. Next, it uses this list of found video files to loop through them and compute actigraphy data for each of them. This data is saved out to a video-specific actigraphy file (meaning 1 per video) in the actigraphy directory/bbID folder. It tries not to over-write previous results, and it stores a list of the videos that have been processed in a variable named all_videos_output_data stored in FoundVideoFiles.mat

Estimated Runtime: ~1hr per 4hr video

</details>
</details>
<details>
<summary>2) CombineActigraphyOutputResults.m
<br>
</details>
</details>
<details>
<summary>3) ProduceActigraphyFinalOutputTable.m
<br>
</details>
</details>
<details>
<summary>4) ProduceActigraphyFinalPutputPlots.m
<br>
</details>
</details>


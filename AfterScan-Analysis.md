AfterScanAnalysis is a small utility to determine the quality of a given execution of AfterScan. Quality is determined by the number of frames which, when stabilized, can be shifted so that the cropping area is fully populated with the source image (no black areas). Ideally such frames should be 100% of the total.

For AfterScanAnalysis to work correctly, Afterscan has to be started with the '-c' command line parameter, which will generate a CSV file for each project with the information required by AfterScanAnalisys to display the quality info.

The filename of each generated CSV file contains, among other useful info,  the percentage of frames for which not enough rows exist in order to perform a successful stabilization.
<p align="center">
<img src="https://github.com/user-attachments/assets/9baa3c9f-bd13-48db-955e-77388771183c" width="400" />
</p>

With this information, we can select in AfterScanAnalysis CSV files (one at a time) with an abnormal percentage (> 1%), and a graph will be shown displaying a timeline with columns indicating frames where pixel rows are missing at the top or at the bottom. If none or very few frames are missing pixel rows, the graph will appear to be empty, If too many columns are visible, it is a good indication the the quality of the capture was not good (too many frames shifted too much deviated from the optimal position). The graph below corresponds to a bad capture (too many frames with missing pixel rows). Such captures could be fixed by either reducing the crop area (so that the missing pixel rows are no longer required) or, in the worst cases, capturing the film again taking care that the required scanner parameters are well tuned to guarantee frames are well positioned.
<p align="center">
<img src="https://user-images.githubusercontent.com/98735354/204648249-e9e0adfd-312c-4ce6-a2d1-6f860f0f3aca.png" width="400" />
</p>


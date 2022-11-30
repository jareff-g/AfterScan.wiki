AfterScanAnalysis is a small utility to determine the quality of a given execution of AfterScan. Quality is determined by the number of frames which, when stabilized, can be shifted so that the cropping area is fully populated with the source image (no black areas). Ideally such frames should be 100% of the total
For it to work correctly, Afterscan has to be run in debug mode ('-l debug') so that a debug file with the required information is generated.
The process encompasses two steps:
- First, a log file has to be selected (AfterScan splits log files per day, to facilitate analysis). Once the log file is selected, the data contained in it is analyzed, and one or several csv files generated with the data required to display the quality info. At least one csv file is generated per project (source folder), but more than one can result in AfterScan has been executed more than once (even partially) for that project. A summary is displayed showing how many frames are missing pixel rows for each run, together with the frame range analyzed. The last line in the example below shows a quite acceptable ratio, with only 203 frames missing pixel rows out of more then 30,000 processed.
<p align="center">
<img src="https://user-images.githubusercontent.com/98735354/204647283-ae1c3c93-c3c6-4ce5-a6d8-9a8611362ca8.png" width="400" />
</p>



- Second, one of the csv files generated should be selected. After the processing is completed, a graph will be shown displaying a timeline with columns indicating frames where pixel rows are missing at the top or at the bottom. If none or very few frames are missing pixel rows, the graph will appear to be empty, If too many columns are visible, it is a good indication the the quality of the capture was not good (too many frames shifted too much deviated from the optimal position). The graph below corresponds to a bad capture (too many frames with missing pixel rows). Such captures could be fixed by either reducing the crop area (so that the missing pixel rows are no longer required) or, in the worst cases, capturing the film again taking care that the required scanner parameters are well tuned to guarantee frames are well positioned.
<p align="center">
<img src="https://user-images.githubusercontent.com/98735354/204648249-e9e0adfd-312c-4ce6-a2d1-6f860f0f3aca.png" width="400" />
</p>


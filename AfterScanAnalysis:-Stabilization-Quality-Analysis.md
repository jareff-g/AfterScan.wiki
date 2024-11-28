Due to fact the T-Scann8 scanner pulls the film by friction, not using the sprocket holes, each captured frame are not in the same exact position as the others. Frames are stopped for capture using an UV led and photo-transistor combination to detect when the sprocket hole is at the right position to make sure the whole frame is captured. However this position is not 100% consistent for each and every frame.

To help evaluating the overall quality of a given film capture AfterScan, the post-processing tool, detected when a given frame is too badly misaligned (the full frame is not visible in the capture) as to perform a correct stabilization, increasing a counter (and the percentage of the total frames) displayed in the UI (in the option 'Alert when image is out of bounds', example below is an extreme case where 83% of the frames were totally out of sync). 

<p align="center">
<img src="https://github.com/user-attachments/assets/98bb3a84-5e8b-4986-a9c1-ca5d886dc804" width="400" />
</p>

This information can also be persisted to a CSV file by usign the '-c' command line option when starting AfterScan. The CSV file can be used later by the AfterScanAnalysis tool in order to provide more details about the distribution of the 'too-misaligned' frames.

The filename of each generated CSV file contains the following info: date/time of the stabilization, project name, total number of frames, percentage of 'too-misaligned' frames and the average frame match level (as displayed in AfterScan for each frame).

<p align="center">
<img src="https://github.com/user-attachments/assets/9baa3c9f-bd13-48db-955e-77388771183c" width="400" />
</p>

After starting AfterScanAnalysis, we can select one of the CSV files showing a percentage above zero to find out where the 'too-misaligned' frames are. A graph will be shown displaying a timeline with columns indicating frames where too many pixel rows of a frame are missing at the top or at the bottom. If very few frames are missing pixel rows, the graph will appear to be empty. If too many bars are visible, it is already a good indication the the quality of the capture was not so good. The sample graph below corresponds to a bad capture. 

<p align="center">
<img src="https://user-images.githubusercontent.com/98735354/204648249-e9e0adfd-312c-4ce6-a2d1-6f860f0f3aca.png" width="400" />
</p>

If you have such a bad captures, it can be fixed in a number of ways:
- Reducing the crop area so that the missing pixel rows are no longer required
- Using the 'fake fill' option (not really a fix, just tries to hide the defect by using part of the previous or next image)
- Capturing the film again after cleaning the capstan and roller-ping (soap and water) and double checking the scanner parameters are correct

Cleaning the capstan/roller pinch usually gives very good results. Also remember that the capstan and roller-pinch should fit very tightly together so that the film cannot slip (you should not be able to pull the film by hand).

### Description of the user interface elements
<p align="center">
<img src="https://github.com/user-attachments/assets/85f644c9-cb28-428e-9f58-8709ffb34c3b" width="800" />
</p>

* **Current Frame**: Displays the sequential number of the frame being processed (number extracted from the filename also displayed, as 'global'). Slider allow to manually select a specific frame in case processing should start in a frame other then the first (selection can be fine-tuned with the keyboard arrow keys, just use the mouse to set the focus on the slider). Also displays (film time) the timestamp of the frame in the film being scanned
* **Start button**: Start/Stop frame processing
* **Exit button**: Terminates application
* **Status line**: When generating frames or encoding video, progress is displayed here.
* **Folder selection**: Allows to select source folder (where frames from scanner are stored) and target folder (where new stabilized and cropped frames, and video if selected, will be stored) Folders need to be different since frame files might have the same name.
* **Frame post-processing**:
  * **Super 8 / Regular 8**: Selects film type in order to perform stabilization using the specific template for the format (different hole positions). AfterScan will try to automatically detect the film type
  * **Encode all frames**: By default, AfterScan starts processing with the first frame (lowest sequential number), until the last one. If this option is deselected, two edit boxes will be enabled below to allow encoding a specific range
  * **Frame range**: When the option to encode all frames is not selected, a specific frame range to encode can be specified here. Double clicking on one of these two values will display in the preview window the image corresponding to frame number entered in the edit box or, if it is empty, will enter the frame number currently selected in the 'Current Frame' box.
  * **Rotate image**: Allows performing a slight (-5º to +5º) rotation of the input image, in case the output of the scanner is not perfectly aligned.
  * **Stabilize**: Aligns position of all frames taking the sprocket hole as reference. Since T-Scann 8 drags the film by friction (vs pulling the film using the sprocket holes, as done by projectors and other scanners) positioning cannot be 100% perfect, so stabilization is required in order to avoid generating a jumpy video. 
slower than the previous one, but can help in some specific cases
    * **Custom hole template**: In case good stabilization is not possible with the default templates generated for S8/R8, a user-defined template can be created for each film by using this option (which is strongly recommended).
    * **Low contrast helper**: When defining a custom template for a film with low contrast frames, the resulting template can be totally black. In such cases this option should be used (both when defining the template and when stabilizing the frames).
  * **Crop**: Before this option can be selected a crop area must be defined by using the ‘Image crop area’ button to the right. This allows to select the region of the original frame that will be included in the frame produced by AfterScan, so that unwanted parts of the film (sprocket hole, dirt in the borders) can be removed in the target.
    * **4:3**: Enforce 4:3 aspect ratio when drawing the crop area rectangle
    * **16:9**: Enforce 16:9 aspect ratio when drawing the crop area rectangle
    * **Define crop area**: Define rectangle to crop source image to
  * **Sharpen**: Performs gaussian sharpening on the output images. Code taken from cpixip on Kinograph forum ([here](https://forums.kinograph.cc/t/in-defense-of-hdr-and-4k-8mm-super8/2026/24))
  * **Denoise**: Performs cleanup of each frame by using the fastNlMeansDenoisingColored method in OpenCV. This option will have a big impact in encoding speed.
  * **Frame completion options**:  Even if the current version of ALT-Scann8 is quite good at capturing each frame at the right position, if might happen that a frame is captured by the scanner way too far from a centered position; in such case part of the frame will be off after stabilization. This can be managed in three ways:
    * **No frame fill**: The missing part of the frame will be left empty (black)
    * **Fake fill**: Will try to complete the missing part of the frame by using lower/upper part of the previous/next frame (contained within the same image as current frame). Not perfect, but it can hide the defect quite well
    * **Dumb fill**: The bottom/top row of pixels will be extended to the edge of the frame. Better then the first option, but worse than the previous one (fake fill)
  * **Alert when image out of bounds**: If enabled, will beep once for each frame that requires to be completed by one of the previous three methods. Useful to realize in real time in case there are too many, which usually means the movie was not properly scanned (due to wrong ALT-Scann8 parameters, or dirty rollers) and scan needs to be repeated. Also the checkbox label will show how many frames in this case have been detected so far, as well as the current percentage
  * **Video**: When selected, AfterScan will generate a video once all the frames have been processed.
    * Please note that video is generated by FFmpeg, that should have been previously installed in the system, and accessible by AfterScan via the system path.
  * **Skip frame regeneration**: Just what it says, if frames were already generated in a previous session, selecting this option will jump directly to the video generation part.
  * **Target**: A specific folder for AfterScan to write the generated video can be specified here
  * **Filename**: A name for the video file can be stated here. If left empty, AfterScan will generate one, with a timestamp on it.
  * **FPS**: Specifies the frames per second of the original film (18 FPS usually for Super 8)
  * **Video generation quality**: Allows to decide whether we want to have the best quality, or a fast processing. By default, medium is selected.
  * **Resolution**: The resolution of the video to be generated can be specified in this field
* **Extra options**: Displays the sequential number of the frame being processed (number extracted from the filename also displayed, as * 
  * **Display template troubleshooting info**: Opens a popup window should template technical info, updated in real time as frame encoding goes on. It also highlights the template being used (left), the search area after thresholding (on the right) and, in the center between them, the same search area in color, stabilized, with the detected template highlighted by a rectangle (green if match quality is good, orange if average, red if bad)

**Job list**: This feature allows to aggregate several films so that the can be processed at once, unattended. You can add the current settings to the job list by clicking on the **'Add job button'**. Once you have your list completed, clicking on **'Process jobs'** will start the batch processing. Ongoing jobs are highlighted in blue, completed jobs highlighted in green. **'Delete job'** and **'Rerun job'** perform the implicit action each. Note that during job processing there are no warning pop-ups displayed. If existing files need to be overwritten, they will be, no questions asked
  * **Key navigation**:
    * **'U'**: Move selected entry one position up
    * **'D'**: Move selected entry one position down
    * **'Del'**: Delete selected entry
    * **'Return'**: Load selected entry in UI fields (to allow edition). Double click or Enter key also work
  * **Suspend on**: Computer will go in suspend mode on task completion (only tested in Linux, feedback on Windows and Mac is welcome!). Three options available:
    * **No suspend**: Computer will stay on after all tasks are completed
    * **Batch completion**: Computer will go on suspend mode once all jobs in the list are completed
    * **Job completion**:  Computer will go on suspend mode once current job is completed. Batch is also cancelled, will not automatically restart after coming back from suspend mode (but can be restarted manually for the remaining jobs to complete)
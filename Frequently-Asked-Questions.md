Table of Contents:
* [Question 1](https://github.com/jareff-g/AfterScan/wiki/Frequently-Asked-Questions#question-1): Which other components (python or otherwise) are required to run AfterScan?
* [Question 2](https://github.com/jareff-g/AfterScan/wiki/Frequently-Asked-Questions#question-2): What is the effect of the fill modes (no fill, dumb, fake) listed at the bottom of the Frame post-processing area?
* [Question 3](https://github.com/jareff-g/AfterScan/wiki/Frequently-Asked-Questions#question-3): After encoding a big reel (diameter > 7.5cm), I see some fragments are not correctly stabilized/cropped. What can I do to solve this?
* [Question 4](https://github.com/jareff-g/AfterScan/wiki/Frequently-Asked-Questions#question-4): Starting with AfterScan 1.9.0, the stabilization is not working as before. Is there any way to have the same behavior as before 1.9.0?
***
#### <a name="question-1"></a> Question 1

**Q:** Which other components (python or otherwise) are required to run AfterScan?

**A:** In order to run AfterScan you need to install, at least (there might be others), the following components (these are the package names in Linux, in Windows or MacOS might be different):
  * python3-tk
  * python3-pil.imagetk 
  * python3-numpy
  * python3-matplotlib
  * python3-opencv
  * python3-psutil
  * ffmpeg
***
#### <a name="question-2"></a> Question 2

**Q:** What is the effect of the fill modes (no fill, dumb, fake) listed at the bottom of the Frame post-processing area?

**A:** When scanning a film, no matter how careful we are, there are always some frames that are badly captured: The frame is not completely inside the captured image, as we can see in this sample:
<p align="left">
<img src="https://github.com/jareff-g/AfterScan/assets/98735354/4b27604f-e07c-4b07-a11e-4fe9652ca4f1" width="400" />
</p>
 The issue is that after stabilization, there will be a missing fragment of the frame, and those three modes give us the choice to decide what to do with the missing part. The sample selected is, by chance, an ideal use case, since the two 'real' fill options (dumb and fake) give actually good results. If instead of sky the missing part would have some other content, the result of the 'dumb' option would be mush worse. 

  * **No frame fill**: This one if the simplest option, and the only choice in early versions of AfterScan. The missing fragment is simply left as-is, black
<p align="left">
<img src="https://github.com/jareff-g/AfterScan/assets/98735354/c6b27d14-ac8f-4d73-af42-787a4082ec48" width="400" />
</p>

  * **Dumb fill**: In this case the missing part of the frame is simply filled with the colors of the last pixel row before the missing part. Not very nice, but better than black
<p align="left">
<img src="https://github.com/jareff-g/AfterScan/assets/98735354/d7454932-e783-4dd5-a0f9-459cb526ccc5" width="400" />
</p>

  * **Fake fill**: This option is normally the best choice, despite it's name. The missing part of the image is filled with the fragment in the same position on the next/previous frame, which appears in the same capture. Most of the time this will cheat the viewer (despite being 'fake') as two images in sequence are quite similar, most of the time. In some cases (change of scene in the misaligned capture, small cropping selection) will not work, but worth to try.
<p align="left">
<img src="https://github.com/jareff-g/AfterScan/assets/98735354/0b9d5828-cdf1-4c08-8624-b0c53da5709c" width="400" />
</p>

***
#### <a name="question-3"></a> Question 3

**Q:** After encoding a big reel (diameter > 7.5cm), I see some fragments are not correctly stabilized/cropped. What can I do to solve this?

**A:** Big reels are usually the result of joining several individual films, shot at different times, maybe with different cameras. In these cases (specially if different cameras were used) the position of the sprocket holes relative to the image frame will most likely be slightly different. Since that sprocket hole is the reference used to stabilize the collection of frames, if the relative position is not the same for all the stabilization and cropping will be affected. To prevent this problem, **the solution is to encode each film separately by unchecking 'Encode all frames' and selecting the start/end frames for each fragment)** so that you can have specific cropping rectangles for each. That should avoid the problem
***
#### <a name="question-4"></a> Question 4

**Q:** Starting with AfterScan 1.9.0, the stabilization is not working as before. Is there any way to have the same behavior as before 1.9.0?

**A:** Yes, it is possible. Using the command line option '-e' you cna get back the 'Custom hole template' button that will allow you to define a custom template to match the holes of your film, same as before. However, the recommended solution (as it is the one that will be maintained) is to use the automatic stabilization proposed by default, as it should work than the 'custom template' alternative. Possible reasons why it does not work include:
  * Not having copied the new templates required by this version (Pattern.R8.jpg, Pattern.S8.jpg, Pattern_BW.jpg, Pattern_WB.jpg, Pattern_Corner_TR.jpg). You can download them from the same AfterScan Gitub project where you are right now, reading this wiki.
  * Film being scanned not leaving enough space for the sprocket holes. If you cannot clearly see the sprocket holes in the frames you have scanned, chances are AfterScan won't see them either, causing the stabilization to fail. Below you have two examples of acceptable and not acceptable captures:
<div style="display: inline-block; text-align: center;">
  <img src="https://github.com/jareff-g/AfterScan/assets/98735354/d3f546f7-131b-4d19-94ba-172467c079f2" width="400" />
  <p>Correct capture: Sprocket hole visible (hole width should not be less than this)</p>
</div>

<div style="display: inline-block; text-align: center;">
  <img src="https://github.com/jareff-g/AfterScan/assets/98735354/0e689438-673b-4140-b070-8d3191120004" width="400" />
  <p>Incorrect capture: Sprocket hole barely visible</p>
</div>

***
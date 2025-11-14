### Stabilization method used by AfterScan
In order to have all frames aligned so that a steady video can be generated from them, Afterscan shifts each frame so that the sprocket hole (holes, in case of Regular 8) falls in the same location. This is achieved via OpenCV template matching feature, using a default template for each film, Super 8 and Regular 8, which can be selected using the ad-hoc radio buttons:
<p align="center">
<img src="https://user-images.githubusercontent.com/98735354/202651265-446dbd16-0fc7-4eec-a59a-04045687afc3.png" width="400" />
</p>

However, due to the different circumstances of each capture, it can happen that the default templates do not work well in certain cases. To cover that case, AfterScan allows to create a customized template for each project, based in the actual scanned frames. 

Also, since there will always be a few borderline cases that AfterScan will not be able to handle (frames with extreme over-exposition is usually the case), an integrated tool (FrameSync Viewer) has been added to allow manually editing them. You can see the details [here](https://github.com/jareff-g/AfterScan/wiki/FrameSync-Viewer). Real time pattern matching is also displayed by this tool, in case you are interested.

### How to define a custom template
1. In AfterScan, select a clean frame: Holes clearly visible, containing entire film frame (the white film leader is usually a good place to do this):
<p align="center">
<img src="https://github.com/user-attachments/assets/5ceec1ad-65c2-44ad-a140-79ff890cd1de" width="400" />
</p>

2. To define the 'template area', where template will be searched, click on 'Settings' and enter in 'Left stripe width %' the section on the left of the screen where template will be searched for. It is important to keep this area as small as possible, to avoid noise from clear areas in the image, and as well to optimize processing speed. Default value is 25%, bu tin this particulas case 15% should be enough:
<p align="center">
<img src="https://github.com/user-attachments/assets/dfcaab87-65a8-4bc5-96af-25bb37c35b79" width="300" />
</p>

3. Click on the 'Define custom template' button

4. The template search area, as just defined in the settings, will be highlighted in black and white, to allow us determining if the frame is adequate to select a clean template (no white areas except for the sprocket holes). If it is, you can draw a rectangle (using the mouse) selecting the sprocket hole (or holes for regular 8). In some cases selecting a fragment of the hole (top or bottom corner) might work better:
<p align="center">
<img src="https://github.com/user-attachments/assets/409be90b-a5cc-4503-9dfe-488aca91d31f" height="300" />
</p>

5. Once you are happy with the selection, press the enter key: The selected template will be saved to be used to stabilize the frames in this film. If your film does not have a white leader, select a frame with goot contrast. Otherwise you might end up with a template that will not allow aftr scan to perform the stabilization task. This is an example of a bad choice for a template:
<p align="center">
<img src="https://github.com/user-attachments/assets/735cfbd0-ff17-4502-94ce-8685c7345c60" height="300" />
</p>

### How to troubleshoot a custom template
By enabling the 'Display template troubleshooting info' in the 'Extra options' area in the bottom right of AfterScan, a popup window will appear displaying some template-related technical info, as well as the template being used and the image fragment where the template has been detected:

<p align="center">
<img src="https://github.com/jareff-g/AfterScan/assets/98735354/523bff5e-7f13-48f1-bcc9-46db8011403c" height="400" />
</p>

Also, in the preview image of the current frame, the area where AfterScan searched for the template is highlighted in white, and the detected template in green. 

<p align="center">
<img src="https://github.com/jareff-g/AfterScan/assets/98735354/dc90ca05-e2b0-4d4f-b441-5e7e744873a1" height="400" />
</p>

With this option activated while you perform a test run of the encoding you can have a better idea of the efficiency of the custom template you have defined.




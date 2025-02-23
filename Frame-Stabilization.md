### Stabilization method used by AfterScan
In order to have all frames aligned so that a steady video can be generated from them, Afterscan shifts each frame so that the hole (holes, in case of Regular 8) falls in the same location. This is achieved via OpenCV template matching feature, using a default template for each film, Super 8 and Regular 8, which can be selected using the ad-hoc radio buttons:
<p align="center">
<img src="https://user-images.githubusercontent.com/98735354/202651265-446dbd16-0fc7-4eec-a59a-04045687afc3.png" width="400" />
</p>

However, due to the different circumstances of each capture, it can happen that the default templates do not work well in certain cases. To cover that case, AfterScan allows to create a customized template for each project, based in the actual scanned frames. 

## Update 23rd Feb 2025
As of AfterScan version 1.20, integrated templates for 8mm and Super 8 work pretty decently, so **using custom templates is no longer the recommended option**. Also in that version a lot of work has been done in the stabilization area, making it much stronger than in previous versions. But since there will be always a few borderline cases that AfterScan will not be able to handle (frames with extreme over-exposition is usually the case), an integrated tool (FrameSync Viewer) has been added to allow manually editing them. You can see the details [here](https://github.com/jareff-g/AfterScan/wiki/FrameSync-Viewer).

### How to define a custom template
1. In AfterScan, select a clean frame: Holes clearly visible, containing entire film frame:
<p align="center">
<img src="https://user-images.githubusercontent.com/98735354/202642174-1225d036-8f6e-4f8d-be05-6774bf892ef3.jpg" width="400" />
</p>

2. Click on the 'Define custom hole template' button
3. In the pop-up window that appears, select a rectangle where the top and bottom are aligned with the film frame. Right side should include the right side of the holes, plus a margin of a 10/20 pixels, left side should leave a similar margin from the left side of the image:
<p align="center">
<img src="https://user-images.githubusercontent.com/98735354/202644350-85845568-1117-46a5-8766-1c945bceca33.png" height="300" />
</p>

   - Detail of selection starting at frame edge:  <img align="center" src="https://user-images.githubusercontent.com/98735354/204122142-32f31343-53c4-4c53-aeb8-5347f9a92566.png" height="300" />

4. Once you are happy with the selection, press the enter key: The generated template will be displayed. If it looks good (all black except the hole, or holes, in white), close the template image window by pressing any key; You can now proceed to crop the image. Otherwise (all image is black or white, or holes are not clearly visible), you can try again (after dismissing the template image by pressing any key) modifying the value of the stabilization threshold

  - Good template: <img align="center" src="https://user-images.githubusercontent.com/98735354/202645509-c9f7325d-8daf-4cf5-9d99-7292fcce235c.png" height="200" />

   - Bad templates: <img align="center" src="https://user-images.githubusercontent.com/98735354/202645850-8d9e47c3-c6e3-4e9c-ad52-ea9450c13ba0.png" height="200" /> <img align="center" src="https://user-images.githubusercontent.com/98735354/202646088-f886538f-49c3-49f6-a920-bc26106a748b.png" height="200" /> <img align="center" src="https://user-images.githubusercontent.com/98735354/202647360-ca87a430-95d4-49dd-946b-8395079b1368.png" height="200" />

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




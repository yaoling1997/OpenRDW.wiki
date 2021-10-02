To save a screenshot of current game view, the shotcut is S key, and the picture will be saved in `../Project Root/Experiment Results/../Screenshots`. You can change the _**Super Size**_ parameter on _**Statistics Logger**_ panel to get higher resolution of the screenshot.



To record the video of walking simulation, check _**Global Configuration**_ -> _**Analysis**_ -> _**Export Video**_ box. 

![If Export Video](https://github.com/yaoling1997/OpenRDW/blob/main/Figures/Analysis/Analysis%20Export%20Video.png?raw=true)

You can set the frame rate of the video on _**Statistics Logger**_ panel. 

![Statistics Logger](https://github.com/yaoling1997/OpenRDW/blob/main/Figures/Analysis/video%20export.png?raw=true)

When running, temporary pictures of Camera.current will be saved in `../Project Root/Experiment Results/../TmpPictures` and the video in mp4 format will be converted by ffmpeg and saved in `../Project Root/Experiment Results/../Videos`.

You can also use the [Recorder](https://docs.unity3d.com/Packages/com.unity.recorder@2.5/manual/index.html) (a Unity package) to record videos. Go to Window->General->Recorder->Recorder Window and record the game view or specified camera by Add Recorder. For more details, you can refer to this [video tutorial](https://www.youtube.com/watch?v=VqW-Fg5VafQ).

![Unity Recorder](https://github.com/yaoling1997/OpenRDW/blob/main/Figures/Analysis/recorder%20window.png?raw=true)

OpenRDW can also export high quality images of walking paths. To enable this feature, you can check the _**Global Configuration**_ -> _**Analysis**_ -> _**Export Image**_ box. The image will be exported to the `../Project Root/Experiment Results/../Graphs` directory.

<p align="center">
  <img src="https://github.com/yaoling1997/OpenRDW/blob/main/Figures/Analysis/image.png?raw=true" width = "600" height = "600" alt="Exported Image"/>
</p>

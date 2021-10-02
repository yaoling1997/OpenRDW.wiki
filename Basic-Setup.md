This section introduces how to setup OpenRDW project locally, this project is developed using Unity 2019.4.8f1. You can clone this project locally by using the link [https://github.com/yaoling1997/OpenRDW.git](https://github.com/yaoling1997/OpenRDW.git), then open the _**OpenRDW Scene**_.

First, find the _**OpenRDW**_ gameobject. On _**Global Configuration**_, you can set the common parameters relative to several sections like Experiment, Avatar and Tracking Space.<br/> 
In the _**Experiment**_ section, `Movement Controller` decides how to control the avatars' real movement (from keyboard, HMD or autopilot by waypoints). You can load a pre-prepared command file by checking the `Load From Txt` box. Otherwise the experiment configuration set by the UI panel will be used.<br/> In the _**Avatar**_ section, the `Avatar Num` controls the number of avtars used in the experiment. If you only want to test single user redirection, just set this value to 1. 
<br/> In the _**Tracking Space**_ section, the `Tracking Space Choice` controls the shape of the physical tracking space, you can also load custom tracking space from local txt file by setting this value to `File Path` and fill in the `Tracking Space File Path` slot. The `ObstacleType` controls which type of obstacle distribution will be adopted. The `Square Width` controls the side length of `Square` tracking space.
<br/> In the _**Path**_ section, the `Draw Real Trail` and the `Draw Virtual Trail` control whether show the real and virtual trail respectively. The `Trail Visual Time` decides how long the the path trail will be reserved.
<br/> In the _**Analysis**_ section, the `Export Image` and `Export Video` control whether to export the image or the video of the walking process. 
<br/> Also, you can check the `Passive Haptics` box for passive haptics simulation. The `Physical Target Transforms` are physical targets for passive haptics tasks.

The _**Statistics Logger**_ mainly controls the parameters relative to data exporing. The `Sampling Frequency` controls the sampling rate of experimental data sampling. Besides, you can also set the exported image resolution and video frame rate, etc.

Then you can find the child gameobject _**Redirected Avatar**_, the _**Redirector Choice**_ decides the type of subtle redirection controller and the _**Resetter Choice**_  decides the type of overt redirection controller. The _**Path Seed Choice**_ decides the distribution of waypoints.

When the configuration is set properly, you can simply press the editor's _**Play**_ button to run the experiment, the statistic results will be automatically saved in `../Project Root/Experiment Results` directory after all experiments.

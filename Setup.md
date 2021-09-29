This section introduces how to setup OpenRDW project locally, this project is developed using Unity 2019.4.8f1.<br/>
First, you can clone this project locally by using the link [https://github.com/yaoling1997/OpenRDW.git](https://github.com/yaoling1997/OpenRDW.git), then open the _**OpenRDW Scene**_.

On _**Global Configuration**_, you can set the common parameters relative to several sections like Experiment, Avatar and Tracking Space.<br/> 
In the _**Experiment**_ section, `Movement Controller` decides how to control the avatars' real movement (from keyboard, HMD or autopilot by waypoints). You can load a pre-prepared command file by checking the `If Load From Txt` box. Otherwise the experiment configuration set by the UI panel will be used.<br/> In the _**Avatar**_ section, the `Avatar Num` controls the number of avtars used in the experiment. If you only want to test single user redirection, just set this value to 1. 
<br/> In the _**Tracking Space**_ section, the `Tracking Space Choice` controls the shape of the physical tracking space, you can also load custom tracking space from local txt file by setting this value to `File Path` and fill in the `Tracking Space File Path` slot. The `ObstacleType` controls which type of obstacle distribution will be adopted. The `Square Width` controls the side length of `Square` tracking space.
<br/> In the _**Path**_ section, the `Draw Real Trail` and the `Draw Virtual Trail` control whether show the real and virtual trail respectively. The `Trail Visual Time` decides how long the the path trail will be reserved.
<br/> In the _**Analysis**_ section, the `If Export Image` and `If Export Video` control whether to export the image or the video of the walking process. 
<br/> Also, you can check the `If Passive Haptics` box for passive haptics simulation. The `Physical Target Transforms` are physical targets for passive haptics tasks.



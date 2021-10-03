OpenRDW can load single or multiple command files for fast batch testing, you can refer to the example command files and modify them according to your needs.

### Usage

`NewUser`: Create a new avatar(if it is not the first, the copy of the previous avatar\'s setting will be applied)

`Redirector = Value`: The subtle redirection controller of this avatar, <br/>
Value == Null: The no redirection method;<br/>
Value == S2C: The [Steer-to-Center](http://www.cs.ucf.edu/courses/cap6121/spr19/readings/hodgson.pdf) method which steers the avatar to the center of the tracking space;<br/>
Value == S2O: The [Steer-to-Orbit](http://www.cs.ucf.edu/courses/cap6121/spr19/readings/hodgson.pdf) method which steers the avatar in a central orbit with a fixed radius;<br/>
Value == ZigZag: The [ZigZag](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.132.4818&rep=rep1&type=pdf) method can use translation, rotation and curvature gains to fold a sawtooth-shaped virtual path into a back-and-forth pattern;<br/>
Value == ThomasAPF: The APF based method implemented according to [A general reactive algorithm for redirected walking using artificial potential functions](https://illusioneering.cs.umn.edu/papers/thomas-vr2019.pdf);<br/>
Value == MessingerAPF: The APF based method implemented according to [Effects of tracking area shape and size on artificial potential field redirected walking](https://www.cs.purdue.edu/cgvlab/courses/490590VR/notes/VRLocomotion/MultiuserRedirectedWalking/TrackingAreaShapeSizeEffects2019.pdf);<br/>
Value == DynamicAPF: The APF based method implemented according to [Dynamic artificial potential fields for multi-user redirected walking](https://ieeexplore.ieee.org/abstract/document/9089569);<br/>
Value == DeepLearning: The reinforcement-learning based method implemented according to [A steering algorithm for redirected walking using reinforcement learning](https://tabithapeck.com/wp-content/uploads/2020/04/tvcg-strauss-2973060-x.pdf).<br/>
Value == PassiveHapticAPF: The APF based passive haptic method implemented according to [A general reactive algorithm for redirected walking using artificial potential functions](http://www.jeraldthomas.com/files/thomas2019general.pdf).<br/>

`Resetter = Value`: The overt redirection controller of this avatar, <br/>
Value == Null: The no redirection method, the avatar will stop when a collision is triggered;<br/>
Value == TwoOneTurn: The [2:1-Turn](https://www.cs.purdue.edu/cgvlab/courses/490590VR/notes/VRLocomotion/ExploringLargeVEsWilliamsAPGV2007.pdf) method which requires the user to physically turn 180◦ while in the IVE a 360◦ rotation is performed;<br/>
Value == APF: The [Artificial Potential Field
Resetting (APF-R)](https://www.cs.purdue.edu/cgvlab/courses/490590VR/notes/VRLocomotion/MultiuserRedirectedWalking/APFRedirectedWalking2019.pdf) method which  makes the user rotate towards the total force vector calculated by APF redirectors in the real world while the user turns 360◦ in the IVE.<br/>

`PathSeedChoice = Value`: The distribution of waypoints, <br/>
Value == RandomTurn: The Random Turn path which consists of successive straight line segments whose lengths are varied from 2m to 8m, and connected with randomized turn angles;<br/>
Value == 90Turn: The 90° Turn path similarly generated to the Random Turn, except that the turn angles are forced to be −90◦ or 90◦;<br/>
Value == StraightLine: The Straight Line path where all waypoints are evenly distributed on a straight line;<br/>
Value == Sawtooth: The Sawtooth path which simulates the user walking in a sawtooth pattern, where the rotations are 140◦ clockwise and counterclockwise in turn towards the next waypoint after 5m walking distance;<br/>
Value == Circle: The Circle path which represents circular walking trajectory;<br/>
Value == FigureEight: The Figure Eight path which simulates a user walking along a figure of eight which consists of two tangent circles with the same
size;<br/>
Value == FilePath: Load the custom walking path from a local file indicated by `WaypointsFilePath`;<br/>
Value == RealUserPath: Load the real user walking path from a local file, the dynamic walking speed will be calculated according to the `waypoints file` and the `sampling intervals file`.<br/>

`WaypointsFilePath = Value`: The file path of waypoints<br/>

`SamplingIntervalsFilePath = Value`: The file path of Sampling Intervals<br/>

`TrackingSpaceChoice = Value`: The type of tracking space,<br/>
Value == Rectangle: The shape varied tracking space in rectangle shape;<br/>
Value == Trapezoid: The shape varied tracking space in trapezoid shape;<br/>
Value == Triangle: The shape varied tracking space in triangle shape;<br/>
Value == Cross: The shape varied tracking space in cross shape;<br/>
Value == L_shape: The shape varied tracking space in L_shape shape;<br/>
Value == T_shape: The shape varied tracking space in T_shape shape;<br/>
Value == Square: The size varied tracking space in square shape;<br/>
Value == FilePath: Load the custom tracking space from `TrackingSpaceFilePath`.<br/>

`ObstacleType = Value`: The type of obstacle distribution in shape varied tracking space,<br/>
Value == 0: No obstacles;<br/>
Value == 1: Single obstacle;<br/>
Value == 2: Multiple obstacles.<br/>

`SquareWidth = Value`: The side length of size varied tracking space<br/>

`TrackingSpaceFilePath = Value`: The file path of the custom tracking space<br/>

`InitialConfiguration = Value`: The initial position(x,y) and direction(u,v) of the avatar, Value == x,y,u,v<br/>

`Max_Trans_Gain = Value`: Translation gains(dilate)<br/>

`Min_Trans_Gain = Value`: Translation gains(compress)<br/>

`Max_Rot_Gain = Value`: Rotation gains(dilate)<br/>

`Min_Rot_Gain = Value`: Rotation gains(compress)<br/>

`Curvature_Radius = Value`: Curvature radius<br/>

`Reset_Trigger_Buffer = Value`: The buffer width used to trigger a reset<br/>

`End`: Indicate this is the end of a experiment trial<br/>
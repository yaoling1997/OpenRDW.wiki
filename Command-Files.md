OpenRDW can load single or multiple command files for fast batch testing, you can refer to the example command files and modify them according to your needs.

### Usage

`NewUser`: Create a new avatar(if it is not the first, the copy of the previous avatar\'s setting will be applied)

`Redirector = Value`: The subtle redirection controller of this avatar, <br/>
Value == Null: the no redirection method;<br/>
Value == S2C: the [Steer-to-Center](http://www.cs.ucf.edu/courses/cap6121/spr19/readings/hodgson.pdf) method which steers the avatar to the center of the tracking space;<br/>
Value == S2O: the [Steer-to-Orbit](http://www.cs.ucf.edu/courses/cap6121/spr19/readings/hodgson.pdf) method which steers the avatar in a central orbit with a fixed radius;<br/>
Value == ZigZag: the [ZigZag](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.132.4818&rep=rep1&type=pdf) method can use translation, rotation and curvature gains to fold a sawtooth-shaped virtual path into a back-and-forth pattern;<br/>
Value == ThomasAPF: the APF based method implemented according to [A general reactive algorithm for redirected walking using artificial potential functions](https://illusioneering.cs.umn.edu/papers/thomas-vr2019.pdf);<br/>
Value == MessingerAPF: the APF based method implemented according to [Effects of tracking area shape and size on artificial potential field redirected walking](https://www.cs.purdue.edu/cgvlab/courses/490590VR/notes/VRLocomotion/MultiuserRedirectedWalking/TrackingAreaShapeSizeEffects2019.pdf);<br/>
Value == DynamicAPF: the APF based method implemented according to [Dynamic artificial potential fields for multi-user redirected walking](https://ieeexplore.ieee.org/abstract/document/9089569);<br/>
Value == DeepLearning: the reinforcement-learning based method implemented according to [A steering algorithm for redirected walking using reinforcement learning](https://tabithapeck.com/wp-content/uploads/2020/04/tvcg-strauss-2973060-x.pdf).<br/>

`Resetter = Value`: The overt redirection controller of this avatar, <br/>
Value == Null: the no redirection method, the avatar will stop when a collision is triggered;<br/>
Value == TwoOneTurn: the [2:1-Turn](https://www.cs.purdue.edu/cgvlab/courses/490590VR/notes/VRLocomotion/ExploringLargeVEsWilliamsAPGV2007.pdf) method which requires the user to physically turn 180◦ while in the IVE a 360◦ rotation is performed;<br/>
Value == APF: the [Artificial Potential Field
Resetting (APF-R)](https://www.cs.purdue.edu/cgvlab/courses/490590VR/notes/VRLocomotion/MultiuserRedirectedWalking/APFRedirectedWalking2019.pdf) method which  makes the user rotate towards the total force vector calculated by APF redirectors in the real world while the user turns 360◦ in the IVE.<br/>

`PathSeedChoice = Value`: The distribution of waypoints, <br/>
Value == RandomTurn: the Random Turn path which consists of successive straight line segments whose lengths are varied from 2m to 8m, and connected with randomized turn angles;<br/>
Value == 90Turn: the 90° Turn path similarly generated to the Random Turn, except that the turn angles are forced to be −90◦ or 90◦;<br/>
Value == StraightLine: the Straight Line path where all waypoints are evenly distributed on a straight line;<br/>
Value == Sawtooth: the Sawtooth path which simulates the user walking in a sawtooth pattern, where the rotations are 140◦ clockwise and counterclockwise in turn towards the next waypoint after 5m walking distance;<br/>
Value == Circle: the Circle path which represents circular walking trajectory;<br/>
Value == FigureEight: the Figure Eight path which simulates a user walking along a figure of eight which consists of two tangent circles with the same
size;<br/>
Value == FilePath: load the custom walking path from a local file indicated by `WaypointsFilePath`;<br/>
Value == RealUserPath: load the real user walking path from a local file, the dynamic walking speed will be calculated according to the `waypoints file` and the `sampling intervals file`.<br/>
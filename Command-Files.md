OpenRDW can load single or multiple command files for fast batch testing, you can refer to the example command files and modify them according to your needs.

### Usage

`NewUser`: Create a new avatar(if it is not the first, the copy of the previous avatar\'s setting will be applied)

`Redirector = Value`: The subtle redirection controller of this avatar, <br/>
Value == Null: the no redirection method<br/>
Value == S2C: the [Steer-to-Center](http://www.cs.ucf.edu/courses/cap6121/spr19/readings/hodgson.pdf) method which steers the avatar to the center of the tracking space<br/>
Value == S2O: the [Steer-to-Orbit](http://www.cs.ucf.edu/courses/cap6121/spr19/readings/hodgson.pdf) method which steers the avatar in a central orbit with a fixed radius<br/>
Value == ZigZag: the [ZigZag](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.132.4818&rep=rep1&type=pdf) method can use translation, rotation and curvature gains to fold a sawtooth-shaped virtual path into a back-and-forth pattern<br/>
Value == ThomasAPF: the APF based method implemented according to [A general reactive algorithm for redirected walking using artificial potential functions](https://illusioneering.cs.umn.edu/papers/thomas-vr2019.pdf)<br/>
Value == MessingerAPF: the APF based method implemented according to [Effects of tracking area shape and size on artificial potential field redirected walking](https://www.cs.purdue.edu/cgvlab/courses/490590VR/notes/VRLocomotion/MultiuserRedirectedWalking/TrackingAreaShapeSizeEffects2019.pdf)<br/>
Value == DynamicAPF: the APF based method implemented according to [Dynamic artificial potential fields for multi-user redirected walking](https://ieeexplore.ieee.org/abstract/document/9089569)<br/>
Value == DeepLearning: the reinforcement-learning based method implemented according to [A steering algorithm for redirected walking using reinforcement learning](https://tabithapeck.com/wp-content/uploads/2020/04/tvcg-strauss-2973060-x.pdf)<br/>
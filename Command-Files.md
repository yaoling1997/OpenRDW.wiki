OpenRDW can load single or multiple command files for fast batch testing, you can refer to the example command files and modify them according to your needs.

### Usage

`NewUser`: Create a new avatar(if it is not the first, the copy of the previous avatar\'s setting will be applied)

`Redirector = Value`: The subtle redirection controller of this avatar, <br/>
Value == Null: the no redirection method<br/>
Value == S2C: the [Steer-to-Center](http://www.cs.ucf.edu/courses/cap6121/spr19/readings/hodgson.pdf) method which steers the avatar to the center of the tracking space<br/>
Value == S2O: the [Steer-to-Orbit](http://www.cs.ucf.edu/courses/cap6121/spr19/readings/hodgson.pdf) method which steers the avatar in a central orbit with a fixed radius<br/>
Value == ZigZag: the [ZigZag](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.132.4818&rep=rep1&type=pdf) method can use translation, rotation and curvature gains to fold a sawtooth-shaped virtual path into a back-and-forth pattern<br/>
Value == ThomasAPF: the Steer-to-Center method which steers the avatar to the center of the tracking space<br/>
Value == MessingerAPF: the Steer-to-Center method which steers the avatar to the center of the tracking space<br/>
Value == DynamicAPF: the Steer-to-Center method which steers the avatar to the center of the tracking space<br/>
Value == DeepLearning: the Steer-to-Center method which steers the avatar to the center of the tracking space<br/>
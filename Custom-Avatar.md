To add custom humanoid avatar model, you need to drag your model to the Assets Folder(like Assets->OpenRDW->Avatars->Models), then switch to Inspector->Rig and set the Animation Type to Humanoid.

![](https://github.com/yaoling1997/OpenRDW/blob/main/Figures/avatar/model%20setting.png?raw=true)

Then drag it to the **Avatar Prefabs** slot and change **Avatar Prefab Id**.

![](https://github.com/yaoling1997/OpenRDW/blob/main/Figures/avatar/DragModel.gif?raw=true)

You can also replace the default walking animation with your custom animation clips in `AvatarAnimationController`.

![](https://github.com/yaoling1997/OpenRDW/blob/main/Figures/avatar/AnimatorController.png?raw=true)
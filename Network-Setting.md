We use the unity multiplayer game plugin [Photon Unity Networking 2 - Free](https://assetstore.unity.com/packages/tools/network/pun-2-free-119922) to support the network connection and synchronization. You can refer to this [video tutorial](https://www.youtube.com/watch?v=ph9zTdt1n2Y&list=PLkx8oFug638oMagBH2qj1fXOkvBr6nhzt&index=2) to get more information about installing and setting up.

Once you successfully set up this plugin, you can check the `If Networking Mode` box on the _**Global Configuration**_ to enable network synchronization. Also the _**Avatar Num**_ needs to be set to 1 because each player can only control one avatar.<br/>
In the child gameobject _**Network Manager**_, the `Avatar Id` needs to be specified for each player.<br/>

After all the settings, each player can run its Unity editor. When all the players are connected and ready, you can press the `key R` to start the experiment. The statistic results of each player will be save in his/her local PC respectively.

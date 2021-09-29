We use the [SteamVR Plugin](https://assetstore.unity.com/packages/tools/integration/steamvr-plugin-32647) for HMD development. Currently we only tested real walking by using the HTC Vive HMD, but we believe it is easy to support other types of HMDs due to the general APIs offered by Unity Engine and will test the usability of OpenRDW on other HMDs like Oculus and Pico series.

If you want to run real walking experiments by using HMDs, on the script _**Global Configuration**_, you can simply switch the type of `Movement Controller` to `HMD`. Besides, you need to calibrate the room and make the physical plane align to the real room. The initial position is relative to the actual HMD position, and you need to press `key R` to start the experiment.<br/>
The experiment will end after the user collected all the waypoints, you can also manually end the experiment by pressing `key Q`.

<p align="center">
  <img src="https://github.com/yaoling1997/OpenRDW/blob/main/Figures/Walking/MultiUserRealWalking.gif?raw=true" />
</p>
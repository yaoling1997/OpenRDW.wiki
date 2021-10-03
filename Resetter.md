Resetters are overt redirection controllers which will be applied to avoid collisions when avatars enter the safe buffers.<br/>

<p align="center">
  <img src="https://github.com/yaoling1997/OpenRDW/blob/main/Figures/Walking/reset.gif?raw=true" />
</p>

You can go to _**OpenRDW**_ -> _**Redirected Avatar**_ -> _**Redirection Manager**_ -> _**Resetter Choice**_ to specify the Resetter by UI or write the Resetter type in a [command file](https://github.com/yaoling1997/OpenRDW/wiki/Command-Files).<br/>
Existing Resetter scripts are saved in `..\Assets\OpenRDW\Scripts\Redirection\resetters` directory.<br/>

To add your custom resetter, you can extend the `Resetter` class and implement the `InitializeReset` and `InjectResetting` abstract functions. 

After creating your custom Resetter class, you can go to `RedirectionManager` script, add your resetter name in `ResetterChoice`, then change `ResetterChoiceToResetter`, `ResetterToResetChoice` and `DecodeResetter` functions accordingly.


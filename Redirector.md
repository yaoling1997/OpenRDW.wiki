Redirectors are subtle redirection controllers which imperceptibly manipulate users away from potential collsions.<br/>

<p align="center">
  <img src="https://github.com/yaoling1997/OpenRDW/blob/main/Figures/Walking/subtle%20redirection.gif?raw=true" />
</p>

You can go to _**OpenRDW**_ -> _**Redirected Avatar**_ -> _**Redirection Manager**_ -> _**Redirector Choice**_ to specify the redirector by UI or write the redirector type in a [command file](https://github.com/yaoling1997/OpenRDW/wiki/Command-Files).<br/>
Existing redirector scripts are saved in `..\Assets\OpenRDW\Scripts\Redirection\Redirectors` directory.<br/>

To add your custom redirector, you can extend the `Redirector` class and implement the `InjectRedirection` abstract function. In this function, the implemented redirector needs to transfer the required manipulation of rotation or translation by calling `InjectRotation`, `InjectCurvature` or `InjectTranslation` functions respectively to redirect the virtual avatar properly during each call. For more specified type of redirector like APF based redirector, you can also directly extend the APF_Redirector class.

After creating your custom redirector class, you can go to `RedirectionManager` script, add your redirector name in `RedirectorChoice`, then change `RedirectorChoiceToRedirector`, `RedirectorToRedirectorChoice` and `DecodeRedirector` functions accordingly.


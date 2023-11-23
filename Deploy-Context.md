A Deploy Context is a scriptable object that, basically, has a list of (build platform, deploy platform) pairs. This list, among other configurations, are sent to Github Actions (or the backend selected in the [settings](https://github.com/mnicolas94/facticus-deploy/wiki/Package-settings)) to be built and deployed on those platforms.

<p align="center">
    <img src="https://github.com/mnicolas94/facticus-deploy/assets/35781652/69538a90-c49b-46fb-b8a2-fbe18cae25dd" alt>
</p> 

* **Repository Branch Or Tag**: The repository's branch or tag you want to build. Also, you can specify the remote you want to use, in case you have more than one, with the syntax `[remote]/[branch or tag]`. In case you just set `[branch or tag]` remote defaults to `origin`.
* **Override Variables**: A list of overrides you can apply to your proyect's scriptable objects. More info [here](https://github.com/mnicolas94/facticus-deploy/wiki/Override-variables-feature).
* **Platforms**: A list of Build-Deploy elements. More info [here](https://github.com/mnicolas94/facticus-deploy/wiki/Build%E2%80%90Deploy-Element).
* **Build and Deploy button**: The button to execute the build and deploy process in CI backend selected in the settings.
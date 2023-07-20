Every Build-Deploy set has a list called `Override Variables`. You can add scriptable objects to this list and specify new values for their fields. It's important to note that the actual scriptable object in your project will never change; these new values will only be overridden during the build process.

https://github.com/mnicolas94/facticus-deploy/assets/35781652/d75303d7-c841-4987-b783-9986caa1373c

Although you can override whatever Scriptable Object you have in your project, Deploy comes with 4 scriptable objects with a single primitive-type field that are useful in simple cases where you only want to override a single variable. You can create them by right-clicking in the Project window and `Create -> Facticus -> Deploy -> BoolVariable (or Float, Int, String)`

![facticus-deploy - SampleScene - Windows, Mac, Linux - Unity 2021 3 15f1 Personal DX11_3](https://github.com/mnicolas94/facticus-deploy/assets/35781652/5eb16909-0412-4363-bc2c-718788ad47f2)

## Use cases this feature could be useful

#### Debug builds
Let's imagine a scenario where you want to create a build where you display a text with the FPS at which your game is running for debugging purposes. Additionally, you want an in-game debug console (like [this one](https://github.com/yasirkula/UnityIngameDebugConsole)) that prints error and warning logs for you to debug a live version of your game. However, you need to disable these debug features when you release your game or when you build a test version for alpha/beta testers. Manually enabling or disabling these debug features can be prone to human errors, especially when you are in a production stage where you have to switch multiple times between building a debug version and a release/test version. By using Override variables, you can create a scriptable object with a single boolean field and override its value depending on whether you are building for Debug or for Release. This way, you can enable or disable the game objects that hold the FPS text and debug console based on this boolean value.

#### UGS environments
> TODO

#### Demo version
> TODO
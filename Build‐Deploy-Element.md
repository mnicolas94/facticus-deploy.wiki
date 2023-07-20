> TODO description
<p align="center">
    <img src="https://github.com/mnicolas94/facticus-deploy/assets/35781652/3f7e9d87-e5de-4ad5-97c5-d56c333cd02b" alt>
</p>

* **Development Build**: Whether the build should be flagged with [Development build](https://docs.unity3d.com/Manual/BuildSettings.html).
* **Free Disk Space Before Build**: Whether to free disk space in the Github Actions runner before building your project. This is only necessary if your builds fail and you encounter errors with a message similar to "no space left on device". This commonly happens with Android builds.
* **Build Platform**: The OS platform to build for.
* **Deploy Platform**: The platform to deploy your built project.

## Build platforms
### Android:
![Deploy settings_5](https://github.com/mnicolas94/facticus-deploy/assets/35781652/977d1a0a-ee72-4b52-8ae1-f0c0ca15d624)
* **App Bundle**: True if you want to build an app bundle (.aab) instead of an .apk.

## Deploy platforms
### Itch:
![Deploy settings_3](https://github.com/mnicolas94/facticus-deploy/assets/35781652/be809653-b334-46ce-a05d-09f77deb9b26)
* **Channel**: The itch.io channel to push to. This would be the platform and artifact you would like to use. More info [here](https://itch.io/docs/butler/pushing.html#channel-names). Some examples would be:
  * windows
  * linux
  * osx
### Play Store:
![Editing Build-Deploy Element · mnicolas94facticus-deploy Wiki - Google Chrome](https://github.com/mnicolas94/facticus-deploy/assets/35781652/30dfd8a4-fa28-4e37-b355-71ed30889a3f)
* **Track**: The track in which you want to assign the uploaded app.
* **Status**: The release status.
* **In App Update Priority**: In-app update priority of the release. All newly added APKs in the release will be considered at this priority. More info [here](https://developer.android.com/guide/playcore/in-app-updates).
* **User Fraction**: Fraction of users who are eligible for a staged release. 0 < fraction < 1. Can only be set when status is "inProgress" or "halted". More info [here](https://developers.google.com/android-publisher/tracks#staged_rollouts).
### Telegram:
![Deploy settings_6](https://github.com/mnicolas94/facticus-deploy/assets/35781652/43753d30-76c1-4d35-b00a-11fa8a5fb157)
* **Message**: A caption for the file sent to Telegram.
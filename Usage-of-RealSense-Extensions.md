Setup
--------------
Setup the Windows host as https://crosswalk-project.org/documentation/windows/windows_host_setup.html.

Please note that at current stage, you need to install crosswalk-app-tools from git repo:
```
npm install -g https://github.com/crosswalk-project/crosswalk-app-tools.git
```

Please make sure the version of crosswalk-app-tools is above 0.10.0:
```
crosswalk-pkg -v
``` 

Build a Crosswalk app by referring to https://crosswalk-project.org/documentation/windows/build_an_application.html

Use RealSense Extensions
-------------
You can use npm to install RealSense extensions for Crosswalk. 

For e.g., to install Depth Enabled Photography extension, go into your app's root folder and execute:
```
npm install crosswalk-extension-dep
```

install Scene Perception extension:
```
npm install crosswalk-extension-sp
```

install Face Tracking and Recognition extension:
```
npm install crosswalk-extension-face
```

To learn more about RealSense JavaScript APIs. Please check out the API specifications:
* [Depth Enabled Photography API](http://crosswalk-project.github.io/realsense-extensions-crosswalk/spec/depth-enabled-photography.html)
* [Scene Perception API](http://crosswalk-project.github.io/realsense-extensions-crosswalk/spec/scene-perception.html)
* [Face API](http://crosswalk-project.github.io/realsense-extensions-crosswalk/spec/face.html)

The [source code of Sample App](https://github.com/crosswalk-project/realsense-extensions-crosswalk/tree/v18.6.0/sample) demonstrates how to use them.

Package
----------

Download Crosswalk Windows 18.48.475.0 from https://download.01.org/crosswalk/releases/crosswalk/windows/canary/18.48.475.0/crosswalk-18.48.475.0.zip.

Package app with Crosswalk Runtime and RealSense Extensions to installers.
```
crosswalk-pkg -p windows -c C:\path\to\crosswalk-18.48.475.0.zip myapp
```
There are two outputs:
* `com.example.myapp-0.1.0.0.msi` is the MSI installer without Intel RealSense SDK (RSSDK) runtime installer.
* `com.example.myapp_with_rssdk_runtime_0.1.0.0.exe` is the WiX bootstrapper installer with the RSSDK runtime web installer. It launches the RSSDK runtime web installer to install dependencies during the application installation.
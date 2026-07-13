## Dependencies  
* [Qt](https://www.qt.io/) (need at least 5.14.2 and is currently tested with 5.15.2)
    [Download Qt: Get Qt Online Installer](https://www.qt.io/download-qt-installer)
* [libyuv](https://chromium.googlesource.com/libyuv/libyuv/) (bundled with MARIN, in /lib)
* [OpenIGTLink](https://github.com/openigtlink/OpenIGTLink) (bundled with MARIN, in /lib)
* [OpenH264](https://github.com/cisco/openh264)  (bundled with MARIN, in /lib)

An arm64 build of libyuv, openh264 and OpenIGTLink is provided in the lib folder. If for some reason, a different build is required, here is the expected lib directory structure:
* ./lib/libyuv_neon/libyuv_neon.a
* ./lib/libyuv_internal/libyuv_internal.a
* ./lib/openh264/libopenh264.a
* ./lib/common/libcommon.a  
* ./lib/openIGTLink/libOpenIGTLink.a  
* ./lib/processing/libprocessing.a  
* ./lib/welsdec/libwelsdec.a  
* ./lib/welsenc/libwelsenc.a  

## Configuration
Configuration files are placed in the configs folder. It is up to the user to set the desired parameters in those files to fit their specific network and mobile device.

## iOS-specific build instructions:  

Below is a step-by-step guide for compiling MARIN on an iPad. Is currently tested on the iPad Pro (12.9-inch) (5th generation) running iPadOS 26.5, using Xcode 26.6.

### Building MARIN

Within a base directory ., clone the *MARIN* repository by **executing the following commands:

```bash
git clone https://github.com/AppliedPerceptionLab/MARIN.git
cd MARIN
mkdir lib
cd ..
```

Then, copy the libraries created in previous sections to *MARIN/lib* folder using the following commands:

```bash
# provided that all libraries have been created
mkdir *MARIN/lib/openIGTLink* && cp *OpenIGTLink-build/lib/Debug/libOpenIGTLink.a ****MARIN/lib/openIGTLink*
mkdir *MARIN/lib/common* && cp *OpenIGTLink-build/Deps/openh264/codec/build/IOS/common/build/Debug-iphoneos/libcommon.a ****MARIN/lib/common*
#mkdir *MARIN/lib/welsdec* && cp *OpenIGTLink-build/Deps/openh264/codec/build/IOS/dec/welsdec/build/Debug-iphoneos/libwelsdec.a ****MARIN/lib/welsdec*
mkdir *MARIN/lib/welsdec* && cp *OpenIGTLink-build/Deps/openh264/libdecoder.a ****MARIN/lib/welsdec/libwelsdec.a*
mkdir *MARIN/lib/welsenc* && cp *OpenIGTLink-build/Deps/openh264/codec/build/IOS/enc/welsenc/build/Debug-iphoneos/libwelsenc.a ****MARIN/lib/welsenc*
mkdir *MARIN/lib/processing* && cp *OpenIGTLink-build/Deps/openh264/codec/build/IOS/processing/build/Debug-iphoneos/libprocessing.a ****MARIN/lib/processing*

Then, in .*/MARIN/**MARIN.pro*** (starting on line 42), specify the local paths to *OpenIGTLink* and *OpenIGTLink-build*:*

```
INCLUDEPATH += \
    ../OpenIGTLink/Source \
    ../OpenIGTLink/Source/VideoStreaming \
    ../OpenIGTLink/Source/igtlutil \
    ../OpenIGTLink-build \
    ../OpenIGTLink-build/lib/Debug \
    ../OpenIGTLink-build/Deps/openh264 \
    ../OpenIGTLink-build/Deps/openh264/codec \
    ../OpenIGTLink-build/Deps/openh264/codec/api/wels \
```

Next, convert the .*/MARIN/**MARIN.pro*** file to an Xcode project file using the following command:

```bash
cd MARIN

#replace path below to the location where Qt is installed on your system
#Note: the command below is specific to the iOS operating system
<PATH_TO_QT_INSTALL>/5.15.2/ios/bin/qmake -spec macx-ios-clang MARIN.pro
```

Open the *./MARIN/MARIN.xcodeproj* Xcode project file and select the *MARIN* project in the project navigator (left pane). To the ***MARIN* project**, under *Build Settings → Architectures,* change the *Base SDK* to *iOS* and *c*hange all *Architectures* to *Standard Architectures*. Make sure that the same parameters are set for the ***MARIN* target**. Plug your iPad to your Mac and ensure that the your are building the OpenIGTLink project on your iPad (c.f. top window of the main pane in the next figure which should read *MARIN* > Your iPad). 

Next, open the *./MARIN/MARIN.xcodeproj* Xcode project file and select the **MARIN project** in the project navigator (left pane). Under *Build Settings → Architectures,* change the *Base SDK* to *iOS* and change all architectures to to *Standard Architectures*. Apply these same settings to the **MARIN target**. Then, plug your iPad device and ensure that you are building the *MARIN* project on your iPad (c.f. top window of the main pane in the next figure which should read *MARIN* > Your iPad).

![fig6](https://github.com/Tribs2800/MARIN/assets/58409651/1e992f86-1e75-442f-8c72-c303a9ee2425)

Then, to the *MARIN* project, change *Targeted Device Families* to iPad (with code number 2) and the *iOS Deployment Target* to the iOS version of your iPad (e.g. iOS 15.5) under *Build Settings → Deployment.*

![fig7](https://github.com/Tribs2800/MARIN/assets/58409651/55407fef-bee9-4f64-8db3-226e33857fd7)

Also to the *MARIN* project, change Build Settings → Build Options → Enable Bitcode to *No*. Make sure that these changes also take effect on the *MARIN* target. 

Next, set the desired network and mobile device parameters in the *configs* folder of *MARIN*. 

In the Xcode interface, click on the hammer icon in the center pane (c.f. figure below) and change *Legacy Build System (Deprecated)* to *New Build System (Default).* 

<img width="382" alt="fig8" src="https://github.com/Tribs2800/MARIN/assets/58409651/093030a5-0910-41b0-9d7f-2b7c5895ec7e">

![fig9](https://github.com/Tribs2800/MARIN/assets/58409651/42af3490-fde7-4257-985e-c485ffe7c54a)


Finally, validate the project settings of MARIN in the *Issues Navigator* (default left pane), wait for Xcode to process all files (c.f. message left of hammer on the figure above) and select *Product→Build* from the Xcode interface. If Xcode complains about not being able to find certain files in MARIN/ which exists in that directory, proceed by selecting *Product→Clean Build Folder* in the Xcode interface and re-run *Product→Build*.

#### Custom dependency builds:

An Arm64 build of all dependencies is provided with MARIN in the *lib* folder, but if a custom build is required, a typical build procedure is described [here](https://github.com/AppliedPerceptionLab/MARIN/wiki/Custom-OpenIGTLink-and-OpenH264-build) for OpenIGTLink and OpenH264 and [here](https://github.com/AppliedPerceptionLab/MARIN/wiki/Custom-libyuv-build) for Libyuv.
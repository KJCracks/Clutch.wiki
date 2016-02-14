# Clutch Wiki
_Welcome to the Clutch wiki! Download the latest binary version [here](https://github.com/KJCracks/Clutch/releases/latest)._

## Intro
Clutch is a high-speed iOS decryption tool. Clutch supports the iPhone, iPod Touch, and iPad as well as most iOS version, architecture types, and most binaries. Clutch is meant only for educational purposes and security research.

## Getting started
####Have Xcode installed, install the additional command line tools
```sh
xcode-select install
```
####Clone the repo  
```sh
git clone git@github.com:KJCracks/Clutch.git
cd Clutch
```  
####Build  
```sh
xcodebuild -project Clutch.xcodeproj -configuration Release ARCHS="armv7 armv7s arm64" build
```
####Install
```sh
scp /path/to/Clutch root@<your.device.ip>:/usr/bin/
```
```sh 
ssh root@<your.device.ip>
```
```sh 
Clutch
```
_Note: you may need to `chmod +x Clutch`_  
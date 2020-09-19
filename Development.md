Celestia is open source on all platforms. You can get the code, make modification and run it all by yourself!

## Android
### Fetch code
Clone the following repos with git in the same folder.
1. https://github.com/levinli303/Celestia (Official Celestia repository with additional localization)
2. https://github.com/levinli303/AndroidCelestia (Android frontend code)

Fetch submodules in Celestia and AndroidCelestia
```
cd Celestia
git submodule update --init
cd ../AndroidCelestia
git submodule update --init
```

### Compile and run
Open AndroidCelestia folder in Android Studio and run it as you would for any other Android applications.

## iOS

### Fetch code
Clone the following repos with git in the same folder.
1. https://github.com/levinli303/Celestia (Official Celestia repository with additional localization)
2. https://github.com/levinli303/CelestiaCore (Celestia shim framework for iOS/macOS)
2. https://github.com/levinli303/MobileCelestia (iOS frontend code)

Fetch submodules in Celestia and CelestiaCore
```
cd Celestia
git submodule update --init
cd ../CelestiaCore
git submodule update --init
```

Create soft link for third party dependency
```
cd CelestiaCore
rm -rf thirdparty &&  ln -s libs/dependency/ios thirdparty
```

### Compile and run
Open MobileCelestia.xcodeproj in MobileCelestia folder with Xcode and run it as you would for any other iOS applications.

## macOS

### Fetch code
Clone the following repos with git in the same folder.
1. https://github.com/levinli303/Celestia (Official Celestia repository with additional localization)
2. https://github.com/levinli303/CelestiaCore (Celestia shim framework for iOS/macOS)
2. https://github.com/levinli303/CelestiaApp (macOS frontend code)

Fetch submodules in Celestia and CelestiaCore
```
cd Celestia
git submodule update --init
cd ../CelestiaCore
git submodule update --init
```

Create soft link for third party dependency
```
cd CelestiaCore
rm -rf thirdparty &&  ln -s libs/dependency/mac thirdparty
```

### Compile and run
Open CelestiaApp.xcodeproj in CelestiaApp folder with Xcode and run it as you would for any other macOS applications.

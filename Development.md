Celestia is open source on all platforms. You can get the code, make modification and run it all by yourself!

## Android

Only tested on Mac, should also work on Linux. Not working on Windows!

### Fetch code
Clone the following repos with git in the same folder.
1. https://github.com/celestiamobile/Celestia (Official Celestia repository with additional localization)
2. https://github.com/CelestiaProject/CelestiaContent (Data)
3. https://github.com/celestiamobile/AndroidCelestia (Android frontend code)
4. https://github.com/celestiamobile/CelestiaLocalization (Localization)

Fetch submodules in AndroidCelestia
```
cd AndroidCelestia
git submodule update --init
```

### Install dependencies (If you are building on a Mac)
```
brew install gettext
```

### Compile and run
Open AndroidCelestia folder in Android Studio and run it as you would for any other Android applications.

## iOS / Mac Catalyst

### Fetch code
Clone the following repos with git in the same folder.
1. https://github.com/celestiamobile/Celestia (Official Celestia repository with additional localization)
2. https://github.com/celestiamobile/CelestiaCore (Celestia shim framework for iOS/macOS)
3. https://github.com/CelestiaProject/CelestiaContent (Data)
4. https://github.com/celestiamobile/MobileCelestia (iOS/Mac Catalyst frontend code)
5. https://github.com/celestiamobile/CelestiaLocalization (Localization)

Fetch submodules in CelestiaCore
```
cd CelestiaCore
git submodule update --init
```

If you are building for Mac Catalyst, please cherry-pick the ANGLE compatibility commit
```
cd Celestia
git cherry-pick origin/angle
```

### Install dependencies
```
brew install gettext
```

### Compile and run
Open MobileCelestia.xcworkspace in MobileCelestia folder with Xcode and run it as you would for any other iOS/Mac Catalyst applications.

## macOS

### Fetch code
Clone the following repos with git in the same folder.
1. https://github.com/celestiamobile/Celestia (Official Celestia repository with additional localization)
2. https://github.com/celestiamobile/CelestiaCore (Celestia shim framework for iOS/macOS)
3. https://github.com/CelestiaProject/CelestiaContent (Data)
4. https://github.com/celestiamobile/CelestiaApp (macOS frontend code)
5. https://github.com/celestiamobile/CelestiaLocalization (Localization)

Fetch submodules in Celestia and CelestiaCore
```
cd CelestiaCore
git submodule update --init
```

### Install dependencies
```
brew install gettext
```

### Compile and run
Open CelestiaApp.xcworkspace in CelestiaApp folder with Xcode and run it as you would for any other macOS applications.

## Windows

### Fetch code
Clone the following repos with git in the same folder.
1. https://github.com/celestiamobile/Celestia (Official Celestia repository with additional localization)
2. https://github.com/CelestiaProject/CelestiaContent (Data)
3. https://github.com/celestiamobile/CelestiaUWP (Windows frontend code)
4. https://github.com/celestiamobile/CelestiaLocalization (Localization)

Cherry-pick the ANGLE compatibility commit
```
cd Celestia
git cherry-pick origin/angle
```

### Install dependencies
```
vcpkg --triplet=TRIPLET install --recurse libpng libjpeg-turbo gettext lua fmt libepoxy eigen3 freetype cspice
```
TRIPLET can be x86-uwp, x64-uwp, arm-uwp, or arm64-uwp.

You might need to install from a custom vcpkg: https://github.com/levinli303/vcpkg


### Prepare resources

Run these commands from the parent directory of the cloned repositories to ensure resources are generated properly.

```
call CelestiaUWP\CelestiaUWP\copy_general_data.bat %cd%\CelestiaUWP\CelestiaUWP\ %cd%\CelestiaUWP\CelestiaUWP\Resources
call CelestiaUWP\CelestiaUWP\convert_po.bat %cd%\CelestiaUWP\CelestiaUWP\ %cd%\CelestiaUWP\CelestiaUWP\Resources
```

### Compile and run
Open CelestiaUWP.sln in CelestiaUWP folder with Visual Studio and run it as you would for any other UWP applications.

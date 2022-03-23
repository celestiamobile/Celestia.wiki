Celestia for Android/iOS/macOS/Windows(UWP) supports full customization too. You can override the directory for Celestia to read from.

For all platforms, we need to first download a copy of the data directory of the Celestia release.

1. Download the original copy of the data directory with the app version [here](https://github.com/levinli303/Celestia/releases)
2. Make modification to the directory, and celestia.cfg file

Then...

## Android/iOS/macOS(Catalyst)
3. Copy the directory to the device, for iOS it can be in an arbitrary directory, for Android it has to be under Android/data/space.celestia.mobilecelestia/files or Android/media/space.celestia.mobilecelestia
4. Run Celestia, go to Settings -> Data Location
5. Choose Data Directory location (CelestiaResources directory) and Config File location (celestia.cfg)
6. Close Celestia and rerun

## macOS(Legacy)
3. Copy the directory to any place
4. Run Celestia, go to MenuBar -> Celestia -> Change Config File
5. Choose Data Directory location (CelestiaResources directory) and Config File location (celestia.cfg)
6. Click "Confirm and Relaunch", note that the relaunching needs to performed by yourself

## Windows(UWP)
3. Rename CelestiaResources to Override
3. Run Celestia and click File -> Open Custom Folder
4. File explorer should be opened, copy the Override directory into it
5. Close Celestia and rerun

If the configuration and data files are correctly set up, you should be able to see Celestia loading your files.
Mobile Celestia support almost everything desktop Celestia can do, and it includes add-ons. You can use add-ons in Celestia in two ways.

## Use the default add-on folder (recommended)

Celestia reads a specific folders outside the application bundle (which is not modifiable) for add-ons.

On iOS devices, the folder is in the file sharing folder of the app. To view the contents of it.
1. Run Celestia at least once
2. Open Files app
3. Go to Browse tab
4. Click on On My iPhone on the list
5. Find Celestia and click on it

There should be a CelestiaResources folder which contains extras (for add-ons) and scripts (additional scripts). The scripts will show up in Favorites -> Scripts.

On Android devices, the folder is in the external folder of the app. It should be Android/data/space.celestia.mobilecelestia/files/CelestiaResources.

## Supply a folder for data to read

To support full customization, Mobile Celestia supports that you can override the directory and configuration file to read from. To do that follow the following steps.

1. Download the original copy of the data directory with the app version https://github.com/levinli303/Celestia/releases
2. Make modification to the directory, and celestia.cfg file
3. Copy the directory to the device, for iOS it can be in an arbitrary directory, for Android it has to be under Android/data/space.celestia.mobilecelestia/files
4. Run Celestia, go to Settings -> Data Location
5. Choose Data Directory location (CelestiaResources directory) and Config File location (celestia.cfg).
6. Close Celestia and rerun.

If the configuration and data files are correctly set up, you should be able to see Celestia loading your files.
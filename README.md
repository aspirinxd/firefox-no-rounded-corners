# Firefox: Disable Rounded Corners

A simple `userChrome.css` file that removes rounded corners from the Firefox interface.

## Installation

### Step 1: Enable custom CSS
1. Open Firefox and type `about:config` in the address bar.
2. Click **Accept the Risk and Continue**.
3. Search for `toolkit.legacyUserProfileCustomizations.stylesheets`.
4. Set it to **true**.

### Step 2: Open your profile folder
1. Type `about:support` in the address bar.
2. Find **Profile Folder** and click **Open Folder**.

### Step 3: Add the file
1. Inside the profile folder, create a folder named `chrome` (all lowercase).
2. Download `userChrome.css` from this repository (click the file, then the download icon).
3. Place `userChrome.css` inside the `chrome` folder.

### Step 4: Restart
Close Firefox completely and open it again. The changes will apply.

## Uninstall
Delete `userChrome.css` from the `chrome` folder and restart Firefox.

## Troubleshooting
- Folder name must be exactly `chrome`, and the file name must be exactly `userChrome.css` (capital C).
- Make sure the `about:config` setting is set to true.
- After a Firefox update, the file may stop working. Open an issue and I will update it.

## Tested on
Firefox version: (write your version here)

## Video
Watch the full tutorial: (paste your YouTube link here)

## Support
If this helped you, give the repo a ⭐ star.
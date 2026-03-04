### [Zen Browser](https://zen-browser.app)

#### Install manually

1. Open Zen Browser and go to `about:support`
2. Click **Open Profile Folder** to find your profile directory
3. Create a `chrome` folder inside your profile directory (if it doesn't exist)
4. Copy `userChrome.css` and `userContent.css` into the `chrome` folder
5. Go to `about:config` and set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`
6. Restart Zen Browser

#### Install using Git

Clone the repo:

    git clone https://github.com/JonRC/zen-browser.git

Then copy the theme files into your Zen profile's `chrome` directory:

    # Find your profile path via about:support → Open Profile Folder
    cp zen-browser/userChrome.css zen-browser/userContent.css <profile-path>/chrome/

Make sure `toolkit.legacyUserProfileCustomizations.stylesheets` is set to `true` in `about:config`, then restart Zen Browser.

#### Zen Theme Store (future)

Once published, the theme will be available from the Zen Mods page. The `chrome.css` file in this repo is used for Theme Store distribution.

# Overview
The Helper.ini file is where all the personal settings for this installation of Methasoft Helper are kept. Currently editing the ini file directly is the only way to change them.

## Current Sections & Options

### User
* Username - The user's login ID. If omitted, the value is blank.
* Password - The user's `Methasoft` password. If omitted, the value is blank. **`Note: this password is currently stored as plaintext; security precautions should be taken to ensure that someone cannot see or copy your password. A future version of Methasoft Helper will have this value encrypted.`**

### Helper Preferences
* Autoadvance - This dictates whether or not the [Autoadvance to Next Clinic after Login checkbox](https://github.com/JoshuaCMcMahon/Methasoft-Helper-Revised/wiki/Main-Window#autoadvance-to-next-clinic-after-login) is checked or unchecked when Methasoft Helper launches. Acceptable values are 0 and 1, and if omitted the value is 1 (checked).

### Methasoft Preferences
AutocloseNightlyProcesses - This determines if `Methasoft Helper` will automatically close the [Nightly Processes Check](https://user-images.githubusercontent.com/47692711/171337343-b0586296-9c32-4722-a1b0-1ac9a130f1c9.png) window when `Methasoft` is first loading. This window is typically just annoying, and it's easier to simply bypass it as soon as it appears. Acceptable values are 0 and 1, and if omitted the value is 1.


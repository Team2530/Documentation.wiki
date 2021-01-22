The CTRE Phoenix library is required to program our CTRE motors. In this article, we'll focus on the library, but the installer also comes with Phoenix Tuner, which is explained [here](https://github.com/Team2530/Documentation/wiki/Phoenix-Tuner-Use).

## Computer installation
Make sure that you have administrator privileges on your computer before starting.
1. Download the latest release of the **CTRE Phoenix Framework** from [this page](https://github.com/CrossTheRoadElec/Phoenix-Releases/releases).
2. Run the installer that you downloaded. Make sure that the C++/Java option is selected -- you don't need to worry about the other options.
3. Close the installer when it's finished installing.

## VSCode installation
The next step is to actually install the library in VSCode. Since the library isn't actually part of the code, you'll have to do this once per installation of VSCode.
1. Open any file in VSCode.
2. Click on the WPILib icon in the upper-right corner.
3. Type "Manage Vendor Libraries" and select the option that appears.
4. Select "Install new libraries (offline)".
5. Select **only** "CTRE-Phoenix" and click OK
6. Once the installation is finished, you'll be prompted to build the robot code -- go ahead and confirm.

***

Learn how to program motors with the library in the [Programming motors](https://github.com/Team2530/Documentation/wiki/Programming-motors) article.
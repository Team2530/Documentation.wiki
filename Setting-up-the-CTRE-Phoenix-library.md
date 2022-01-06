The CTRE Phoenix library is required to program our CTRE motors. In this article, we'll focus on the library, but the installer also comes with Phoenix Tuner, which is explained [here](https://github.com/Team2530/Documentation/wiki/Phoenix-Tuner-Use).

## Computer installation
Make sure that you have administrator privileges on your computer before starting.
1. Download the latest release of the **CTRE Phoenix Framework** from [this page](https://github.com/CrossTheRoadElec/Phoenix-Releases/releases).
2. Run the installer that you downloaded. Make sure that the C++/Java option is selected -- you don't need to worry about the other options.
3. Close the installer when it's finished installing.

## VSCode installation
To make sure that everything is up and running, check if the vendor library is installed:
1. Open any file in VSCode.
2. Click on the WPILib icon in the upper-right corner.
3. Type "Manage Vendor Libraries" and select the option that appears.
4. Select "Manage current libraries".
5. Check to see that "CTRE-Phoenix" is in the list. If it is, you can click outside of the prompt to close it.

If, for whatever reason, you don't see "CTRE-Phoenix" in the list, then you'll need to add the vendor library to the code.
1. If you still have the prompt open, click outside of it to close it.
2. Open "Manage Vendor Libraries" again.
3. Select "Install new libraries (offline)".
4. Select **only** "CTRE-Phoenix" and click OK.
5. Once the installation is finished, you'll be prompted to build the robot code -- go ahead and confirm.

***

Learn how to program motors with the library in the [Programming motors](https://github.com/Team2530/Documentation/wiki/Programming-motors) article.
The Windows installation steps are outlined below.

1. Download the installer. If you are storing your custom profiles within the X2SW installation folder, back them up. Remove the old version of the X2SW. Start the installer. The following wizard page will be displayed:
[[images/winsetup/Image1.jpg]]

2. The bundle README.md file is displayed, please read through if not yet familiar with the software.
[[images/winsetup/Image2.jpg]]

3. Choose the installation path. If you are planning to keep the configuration profiles with the bundle, thoose directory where you will have permiission to change the files.
[[images/winsetup/Image3.jpg]]

4. If you do not yet have the Arduino drivers for you printer installed choose yor board type (or several of them). At the end of the setup the drivers will be installed and you will receive a warning from Windows that the drivers files are not signed. Let it continue when that warning appears. The driver files will be "pre-installed" and when you connect your printer Windows will automatically find and install the appropriate driver. At that point a serial port will be assigned to your printer. You'll need to know the name of that port to tell the Printer manager software (Pronterface) what port to use to conct to your printer. The name of the serial port Windows assignes can be found by examining the _Ports_ branch in the "[Device Manager](http://www.computerhope.com/issues/ch000833.htm)" tree.
[[images/winsetup/Image4.jpg]]

5. Choose the name of the start menu folder for the installed software icons. The icons for Pronterface, Slic3r and Skeinforge will be added to that start menu folder.
[[images/winsetup/Image6.jpg]]

6. Choose either to create a desktop icon for Pronterface or not.
[[images/winsetup/Image7.jpg]]

7. Review the setup options selected.
[[images/winsetup/Image8.jpg]]

8. Observe the progress and if choose to install Arduino drivers let Windows proceed when see the unsigned drivers warning dialog.
[[images/winsetup/Image9.jpg]]
[[images/winsetup/Image10.jpg]]

9. Choose "Launch x2sw" in order to start the profile manager and/or Proterface after the installation and click the _Finis_ button. The _x2Profiler_ will be started if it is the first time you ever install the bundle under the current user account. See the _x2Profiler_ page here on GitHub or read the on-the-screen information the for further instractions.
[[images/winsetup/Image11.jpg]]

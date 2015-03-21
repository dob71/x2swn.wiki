The _X2SW_ repository can be used to run the included applications from sources. The following basic steps are to be performed to run from sources.
* Install GIT (use the instruction here on GitHub in needed).
* Choose the location where the software is going to be stored on your system and go to that directory.
* Clone the main _x2swn_ GIT repository using the following command: _git clone --recurse https://github.com/dob71/x2swn.git_
* Install all the Printrun dependencies (see https://github.com/dob71/x2swn/blob/master/README.printrun for details).
* Install and compile Slic3r (see https://github.com/alexrj/Slic3r/wiki/Documentation for instructions for your platform).
* Install the latest version of Dulwich (see http://www.samba.org/~jelmer/dulwich/ for details).
* Start the Printrun UI (pronterface.py) and follow the instructions as the _x2Profiler_ is brought up and guides you through the printer profiles selection. If you used the bundle before and had chosen to share one X2SW profile between all the bundle installations on the system the profile selection step will be skipped and you'll be taken directly to the Printrun UI.

Note: You can find the example step-by-step instructions for Ubuntu 12.04 in the middle of the readme file for X2SW packager here: https://github.com/dob71/x2sw_packager/blob/master/README.md

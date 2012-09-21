The Linux binary bundle comes in gzipped tar file. Here are the basic instalation steps for Linux binary bundle.

* Download the latest x2sw_vX.X.X.X.tgz file.
* Choose the install directory. When choosing keep in mind that if planning to keep several versions of the software it is better to keep the profiles "locally" i.e. within the software installation folder. That way each software copy can use its own profile. In order to do that the software has to be installed in the path where you will have read/write permissins (e.g. somwhere under your home directory).
* Go to the folder chosen for the x2sw files and untar the binary distribution by runing
_tar -xzvf /download_path/x2sw_vX.X.X.X.tgz_
* The _x2sw_ filder will be created and populated with the bundle files. There will be a folder _x2sw/x2swbin_ containing all the binary distribution files and a file _x2sw/x2start_ that can be used to start the installed applications.
* Change directory to the _x2sw_ and run _x2start_. By default it launches the Pronterface application. If it is the first time you start Pronterface under the user account the _x2Profiler_ wizard will be displayed and you'll be guided through the process of selecting and deploying a profile for your printer.
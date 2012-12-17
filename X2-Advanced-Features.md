There are a few features and modifications that are present in the versions of the software coming with the X2SW bundle, but not available in the original packages. Those are mostly the special features for dual extrusion (X2SW was initially created for that), integrating the packages and/or making them work together better. 

## As of X2SW v1.1.0.5
### Pronterface
* The x2Profiler application allows to select profiles from heads of local and remotes/origin branches (in addition to tags). The UI only shows branches and tags with 2 or or more levels in the path (i.e. "foo/bar", not just "bar" or "master").

## As of X2SW v1.1.0.3
### Slic3r
* The presets selected in Slic3r GUI (stored in slic3r.ini file) are used as defaults when slicing from the command line. That change allows to configure Slic3r presets using Printrun "Slicing Settings" menu and then slice directly from the Printrun UI. Before that the slicing with non-default Slic3r presets was only possible from its GUI and required manually opening the generated G-code file from  Printrun UI. 

## As of X2SW v1.1.0.1
### Pronterface
* Dual extruder support (requires enabling the feature in the .pronsolerc file);
* Teperature graph and gauge switching between extruders if dual extrusion support is enabled;
* X2MergeDialog for merging Skeinforge penultimate g-code for dual extruder prints (details here http://www.okob.net/projects/reprap/printing.htm).
* Switching between Slic3r and Skeinforge (requires special .pronsolerc file);
* Fix for handling checksum errors and retransmits;
* Fix for Arduino reset not working (under Windows);
* Modified UI logic for interactions between starting/stopping/restarting/pausing/resuming prints;
* Event macros for using in .prosolerc file:  OnConnect, OnDisconnect, OnReset, OnSetExt0, OnSetExt1;
* X2SW profiles handling and x2Profiler application;

### Skeinforge
* Disabled automatic "dropping" of the "in-the-air" models to height 0 (required for dual extrusion slicing);
* X2SW profiles handling.

### Slic3r
* X2SW profiles handling.

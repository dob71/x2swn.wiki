There are a few advanced features that made it to the version of the software included with X2SW, but not available in the original packages. Those are mostly the special features for dual extrusion (X2SW was initially created for that), integrating the packages and/or making them work together better. 

## As of X2SW v1.1.0.1
### Pronterface
* Dual extruder support (requires enabling the feature in the .pronsolerc file);
* Switching between Slic3r and Skeinforge (requires special .pronsolerc file);
* Teperature graph and gauge switching between extruders if dual extrusion support is enabled;
* Fix for handling checksum errors and retransmits;
* Fix for Arduino reset not working (at least under Windows);
* Event macros for using in .prosolerc file:  OnConnect, OnDisconnect, OnReset, OnSetExt0, OnSetExt1;
* X2SW profiles handling and x2Profiler application;
* X2MergeDialog for merging Skeinforge penultimate g-code for dual extruder prints (details here http://www.okob.net/projects/reprap/printing.htm).

### Skeinforge
* Disabled automatic "dropping" of the "in-the-air" models to height 0 (required for dual extrusion slicing);
* X2SW profiles handling.

### Slic3r
* X2SW profiles handling.

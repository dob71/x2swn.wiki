The X2SW profiles contain the configuration files for the software components included in the bundle. The online repository is located here: https://github.com/dob71/x2sw_profiles.git

The x2Profiler application allows users to browse through the tags and branches in the repository and pick a commit to deploy the profiles from. For example creating the tags listed below will result in the following profiles tree:
    
    RepRap/x2/x2_0200
    RepRap/x2/x2_0201
    RepRap/x2/x2_0202

[[images/profiler/tree.jpg]]

The repository is a standard GIT repo. The changes can be pushed back in for sharing with other users of the X2SW bundle. The branches that are having only one level name (like "bar" versus "foo/bar") are not displayed by the x2Profiler application. 

The profiles repository can be forked like any other GitHub repository. If you would like to share a new printing profile then start by forking https://github.com/dob71/x2sw_profiles.git 

The next step is to clone your fork and create a branch for your new profile (for example _v1.2.x.x/RepRap/MyPrinterType/FastPrinting_). Note that starting with v1.2.0.1 of the software the profiles of the non-matching versions (major and minor numbers) are not displayed by default.

Alternatively you can add new GIT remote pointing to your fork right to the X2SW profiles repository (look for .x2sw under the installation folder). Then your profile branch can be created right there. This way your new profile will be available in x2Profiler when you run it and choose off-line mode (make sure to commit all the files before trying to deploy).

When ready to commit all the changes, make sure that the last commit description is what you'd like to be displayed for your profile in the x2Profiler app. Push the changes to your fork of the profiles repository then go to Github and submit a pull request from your new profile branch. Use master as the base for new profile branches.

When making up branch name for you new profile try to fit into the existent hierarchy of the printer types.  http://reprap.org/wiki/RepRap_Family_Tree might give some ideas.

Try to write a good description/message for the profile including what special or unique features, capabilities or settings it brings, what firmware versions it is for, specific printer requirements if any, etc.


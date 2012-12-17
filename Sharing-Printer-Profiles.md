The X2SW profiles contain the configuration files for the software components included in the bundle. The online repository is located here: https://github.com/dob71/x2sw_profiles.git

The x2Profiler application allows users to browse through the tags and branches in the repository and pick a comit to deploy the profiles from. For example creating the tags listed below will result in the following profiles tree:
    
    RepRap/x2/x2_0200
    RepRap/x2/x2_0201
    RepRap/x2/x2_0202

[[images/profiler/tree.jpg]]

The repository is a standard GIT repo. It might be forked like any other GitHub repository. The changes and new tags can be pulled back in for sharing with other users of the X2SW bundle. The branches that are having only one level name (like "bar" versus "foo/bar") are not displayed by the x2Profiler application. If you would like to create or share a new profile start with a branch that fits the best. Use the master branch if you'd like to start from scratch. Do not use branch name "temp" as it is used by the application. Note that the x2Profiler allows to select profiles from branches starting from version 1.1.0.5 (older versions only show tags).

When making a tag for your profile it might be a good idea to make an annotated one (using option _-a_). Try to make the tag name fit into the existent hierarchy of the printer types. http://reprap.org/wiki/RepRap_Family_Tree might give some ideas.

Try to write a good description/message for the tag including what special or unique features, capabilities or settings it brings, what software versions it is for, specific printer requirements if any, etc.


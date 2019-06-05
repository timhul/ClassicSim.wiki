# Introduction

This is the Wiki page for a tool called "ClassicSim", a simulator for World of Warcraft Classic.

# Release Roadmap

Check the [[Release Roadmap|https://github.com/timhul/ClassicSim/wiki/Release-Roadmap]] for information regarding the scope of each release. Alpha releases are released about every 2 weeks in between minor/major releases. See README.md for release notes for both previous releases and the next release, including alpha releases.

# Questions and Investigations

Check the [[Questions and Investigations|https://github.com/timhul/ClassicSim/wiki/Questions-and-Investigations]] page if there are answers that you can contribute with. If you have any insight in any of the questions, feel free to [[open an issue|https://github.com/timhul/ClassicSim/issues/new]]. 

# Mechanics Details

Check the [[Mechanics Details|https://github.com/timhul/ClassicSim/wiki/Mechanics-Details]] page for information regarding how certain mechanics are implemented and comments regarding implementations.

# Development environment

* Windows 7 or 10 is recommended, but Linux (at least Ubuntu) can be used as well.
* Qt Creator with `mingw 5.3.0` and `Qt 5.11.0 - Qt 5.11.3` (in Qt installer, make sure to include archived releases). Note that `Qt 5.12.0+` / `mingw 5.7+` does not seem to work (on Win 10 x64 at least). `MVSC15-19` has also so far been unsuccessful.
* Git LFS is used to distribute assets. The repository will not build properly unless the Git LFS files are checked out (install Git LFS with `git lfs install` and check out LFS files with `git lfs pull`). Note: expect the Git LFS download to take ~20 minutes+.
* It is *highly* recommended to also checkout [[the dev tools for this repository|https://github.com/timhul/CSIMDevTools]] (otherwise be ready to copy-paste stuff!). Requires python 3.6+. Configure the paths in `copy_to_debug.py` to fit your environment and invoke the script (no extra args) once you have built the project. This script sets up and copies rotations and items to the debug directory. After doing this once you only need to run the script if you are changing rotations or items.
* If you cannot checkout the repository from the previous point then you will have to manually set up the debug directory. Build the repository (which creates the debug directory) and copy Rotations/ directory, rotation_paths.xml, equipment directories (e.g. Wrists/, etc.), equipment_paths.xml, set_bonuses.xml. They should all be placed in the root of the debug directory.

For information regarding code style, see [[Code Style|https://github.com/timhul/ClassicSim/wiki/Code-style]]




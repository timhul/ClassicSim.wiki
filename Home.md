# Introduction

This is the Wiki page for a tool called "ClassicSim", a simulator for World of Warcraft Classic.

# Release Roadmap

Check the [[Release Roadmap|https://github.com/timhul/ClassicSim/wiki/Release-Roadmap]] for information regarding the scope of each release. Alpha releases are released about every 2 weeks in between minor/major releases. See README.md for release notes for both previous releases and the next release, including alpha releases.

# Questions and Investigations

Check the [[Questions and Investigations|https://github.com/timhul/ClassicSim/wiki/Questions-and-Investigations]] page if there are answers that you can contribute with. If you have any insight in any of the questions, feel free to [[open an issue|https://github.com/timhul/ClassicSim/issues/new]]. 

# Mechanics Details

Check the [[Mechanics Details|https://github.com/timhul/ClassicSim/wiki/Mechanics-Details]] page for information regarding how certain mechanics are implemented and comments regarding implementations.

# Development environment

* Windows 7 or 10 is recommended.
* Qt Creator (latest release), with mingw 5.3.0 and Qt 5.11.0 to Qt 5.11.3. Qt 5.12.0+ does not seem to work (on Win 10 at least).
* The QML/Assets directory has deliberately been omitted from the repository for licensing reasons since it contains Blizzard assets, and should either way be handled with Git LFS. There is an archive that contains the assets for the latest release found [[at classicsim.org|https://classicsim.org/dev]] that has to be extracted in \<repo-root\>/QML/.

For information regarding code style, see [[Code Style|https://github.com/timhul/ClassicSim/wiki/Code-style]]




# How to add images 

When adding for example new items that has an icon that was previously not used by any other item the icon will likely not exist in the repository. This can be confirmed by using git-ls-files:

```
git ls-files | grep -i <image>
Example:
git ls-files | grep -i "inv_axe_11\.png"
```

If it does not return a result the image has to be added to the project. You do this by:

1. Finding the appropriate icon on [wikis like this one](https://wowwiki.fandom.com/wiki/Category:WoW_Icons:_Inventory) and placing it in the appropriate QML/Assets directory in the repository (for items this would be QML/Assets/items/).
2. Add the file to git, which is set up to handle images using Git LFS.

```
git add QML/
```

3. Add it to qml.qrc either manually editing or via Qt Creator. If doing it via Qt Creator you expand Resources in the project view, right-click qml.qrc -> Add Existing Directory -> point towards QML/Assets/items. It will warn you it failed to add many files as they already exist: ignore this warning by cancelling (the screen will not be able to show the entire list of warnings because there are hundreds if not thousands of duplicates). If you re-compile you will see it will recompile qml.qrc, and git status will show that qml.qrc was modified.

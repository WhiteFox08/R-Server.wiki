When making map edits using Dream Maker, it is important to use the Map Merger tools.
This toolset drops unneeded edits made by Dream Maker, which results in proper map diffs, and thus solves merge conflicts.

The Map Merger tools presently only works on Windows due to its dependency on batch scripts.

The process is very simple, and is as follows:

1. Install Java: If you don't have Java already installed you can get it from [Oracle](http://www.java.com/en/download/index.jsp).
2. Test Java: To make sure Java is installed properly (and in your `PATH`), open a shell (cmd or Git Bash) and try to run `java`. If `java` is not a known command you must [fix your PATH](https://www.java.com/en/download/help/path.xml).
3. Prepare Maps: Run `Prepare Maps.bat` in the `tools/mapmerge/` directory.
4. Make Edits: Make your changes to the map here. Remember to save them!
5. Clean Up: Run `Run Map Merge.bat` in the `tools/mapmerge/` directory.
6. Check and Commit: Ensure your diff is sane and doesn't edit thousands of lines (if it does you messed up somewhere). Commit and enjoy the lack of merge conflicts!
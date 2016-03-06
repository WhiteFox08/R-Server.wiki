When making map edits using Dream Maker, it is important to use the Map Merger tools.
This toolset drops unneeded edits made by Dream Maker, which results in proper map diffs, and thus solves merge conflicts.

1. Install Python 3.5: you can get Python 3.5 or newer from [here](https://www.python.org/downloads/).
2. Make sure Python is installed properly (Windows): when installing Python, you will be asked if you want to add Python to the PATH. This is important for easier use of the tool, without this the batch files won't work. To know if Python is properly installed and added to the PATH, run 'cmd' (Windows command line) and enter 'python -h' and a help document for Python should be printed.
3. Prepare Maps: Run `Prepare Maps.bat` in the `tools/mapmerge/` directory.
4. Make Edits: Make your changes to the map here. Remember to save them!
5. Clean Up: Run `Run Map Merge.bat` in the `tools/mapmerge/` directory.
6. Check and Commit: Commit and enjoy the lack of merge conflicts!

**Old java map merge**

The Map Merger tools presently only works on Windows due to its dependency on batch scripts.

The process is very simple, and is as follows:

1. Install Java: If you don't have Java already installed you can get it from [Oracle](http://www.java.com/en/download/index.jsp).
2. Test Java: To make sure Java is installed properly (and in your `PATH`), open a shell (cmd or Git Bash) and try to run `java`. If `java` is not a known command you must [fix your PATH](https://www.java.com/en/download/help/path.xml).
3. Prepare Maps: Run `Prepare Maps.bat` in the `tools/mapmerge/` directory.
4. Make Edits: Make your changes to the map here. Remember to save them!
5. Clean Up: Run `Run Map Merge.bat` in the `tools/mapmerge/` directory.
6. Check and Commit: Ensure your diff is sane and doesn't edit thousands of lines (if it does you messed up somewhere). Commit and enjoy the lack of merge conflicts!
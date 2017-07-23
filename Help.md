pychromext helps to build a Chrome extension from Python code using [PyScript](https://github.com/zoofIO/flexx/tree/master/flexx/pyscript). All script files written in Python are "transpiled" to JS. pychromext can also monitor source files updates as you develop your extension.

Syntax: `build.py <extension path> [--monitor]` builds chrome extension in `build` subfolder.

Specify `--monitor` option to auto update files in build folder as you change source files. You still need to reload extension manually in Chrome when you change manifest file.

Extension folder should contain `manifest.py` file, which is a lot like `manifest.json` but also contains `filelist`  list of additional files (supports [`glob`](https://docs.python.org/3/library/glob.html) syntax, e.g. `"res/**"`) to include into `build` folder.

When building `manifest.json` pychromext finds all filenames specified in `manifest.py`, so you don't need to put "popup.html" in "filelist" list if you have [`"default_popup": "popup.html"`](https://developer.chrome.com/extensions/browserAction). Also pychromext automatically transpiles (via PyScript) all specified background scripts and content scripts with .py extension to JavaScript.
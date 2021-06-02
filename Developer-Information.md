### Changes to the GUI
Changes to the GUI are not to be done manually, but rather via [`Qt Designer`](https://doc.qt.io/qtcreator/creator-using-qt-designer.html).
The UI file in question can be opened via
```
$ designer ORStoolsDialogUI.ui
```

Saving the file and `git diff` ensures nothing gets changed that shouldn't get changed.
The file then has to be ["compiled"](https://www.riverbankcomputing.com/static/Docs/PyQt5/designer.html) to python using
```
$ pyuic5 ORStoolsDialogUI.ui > ORStoolsDialogUI.py
```

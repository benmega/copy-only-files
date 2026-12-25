# CopyOnlyFiles
A recursive command used to extract all files in a selected directory and its subdirectories 

`CopyOnlyFiles.py` copies every file from a folder and all of its subfolders into a single destination folder. The result has no directory structure: the files sit side by side, and the subfolders themselves are not recreated.

## Requirements

- Windows. The message boxes are shown with `ctypes.windll.user32.MessageBoxW`, which exists only on Windows.
- Python 3. The script uses only the standard library (`tkinter`, `ctypes`, `shutil`, `os`), so there is nothing to install.

## Usage

```
python CopyOnlyFiles.py
```

1. A message box titled "Mega.Inc" asks you to select the folder with the files in it. Click OK and choose the source folder in the dialog that follows.
2. A second message box asks where the files should go. Click OK and choose the destination folder.
3. The files are copied, and a last message box reports whether the copy finished or hit a problem.

## Things to know

- Files with the same name overwrite each other. If two subfolders both contain `notes.txt`, only the copy made last is kept, and a file already in the destination with the same name is replaced.
- Only file contents are copied (`shutil.copyfile`), not metadata such as modification times.
- The copy is refused, and the problem message box appears, if the destination is the source folder or a folder inside it. The check misses a folder inside the source when the source is a drive root such as `E:/`.
- Cancelling either folder dialog ends the program without copying anything and without a message.
- Errors raised while copying (for example, a file that cannot be read) are not caught. Python stops with a traceback and no result message box appears.

## Code

Everything is in `CopyOnlyFiles.py`:

- `copyJustFiles(path, des)` walks `path` recursively and copies each file into `des`. It returns `True` after copying. It returns `False`, without copying, if either argument is empty, if `des` is the source folder or inside it (except under a drive root, as above), or if `des` is not an existing directory.
- The `if __name__ == '__main__':` block at the bottom shows the message boxes and the `askdirectory()` folder dialogs, then calls `copyJustFiles`.

## License

GNU General Public License v3.0. See [LICENSE](LICENSE).

Next on is the preview pane. The preview pane is something very special because it bears powerful features that ease your work with a lot of files and directories. So let's have a look!

There are two basic elements in the preview pane: First small ribbons that hold the names of the directories inside the currently selected directory and second bigger tiles that hold information about the files present in the directory. The **bold** first line holds the file name, but strips the extension. If you look into the title bar of the Zettlr window, you can see the extension. Below the filename the first 50 characters of each file are extracted as snippets to let you have a glance at your files before actually opening them. If you do not like the snippets and would have Zettlr only show you the filenames, select _View_ => _Toggle Text Snippets_ from the menu or press `Cmd/Ctrl+Alt+S`.

The currently selected file will be highlighted in blue. You can only select files but not the directories. If you wish to switch directories, select them in the directory list.

## Structural implications

On every start of Zettlr, the preview pane will display _all_ files and directories in your root. Simply put, it flattens all your different subdirectories and files from the tree-like structure that is being resembled by the directory list into a two-dimensional list. The preview pane will always change its contents, whenever you select a different directory in the tree view.

> The preview pane only displays _all_ directories and files _within_ the currently selected directory. Therefore it works a little bit like a very fast search function. You only see the files in a specific directory and when you move down level by level, less and less files are visible until only one directory and its files are visible. Given a good structure inside your root, this is a powerful way to only have those files in list, that you actually need.

As the preview pane flattens your complex directory tree, it has to make some assumptions on how to adequately _display_ the files. Therefore the following rules help you distinguish where the files are actually present on your disk:

1. The containing directory name (indicated with a small label with blue colour in light mode and a dark background with grey color in dark mode) will be on top of the list of files. Always.
2. All subdirectories that are _inside_ any directory will always be at the bottom of the file list.
3. If directories are empty, they will be placed immediately after each other with no files present.

So what is important to remember is: All directories will be displayed as if they reside on the very same level; as if they weren't nested. To identify which directories contain which, please refer to the tree view.

> The files and directories in Zettlr are always **sorted** by name ascending. So a directory beginning with an "A" will always be higher than a "D". Also, directories containing a zero will always come first, those containing a nine afterwards. But remember that **a "10" will be placed _before_ a "2" because the sorting only looks to one single character at a time.** If you want to use numbers for sorting, add leading zeroes.

Refer to the **samples** section to get an impression of how to name your files.

## Actions on the preview pane

There are many actions that refer to the preview list. First, just select a tile to open the corresponding file and display its contents in the editor. If there are unsaved changes to the currently opened file, you will be prompted to save them or omit them.

If your preview list is highlighted (e.g., after you selected a file there or clicked on a directory in the preview pane) you can use the `Arrow`-Keys to browse through your files. Also, especially in long lists of files, you can press `Cmd/Ctrl-Arrow-Up` and `Cmd/Ctrl-Arrow-Down` to select the first or the last file in the list.

Third, you can move your files into different locations. Just drag them from the preview list onto a directory in the directory list. Again, the directory you are hovering the file over will receive a slight shimmer to indicate where your file is going to be moved to. Just drop the file there, to move it or drop the file everywhere else to abort the moving and revert the file to its original position.

Action number four is the context menu that lets you remove or rename a file. If you rename a file and do not provide the `md`-extension, Zettlr will automatically add it for you.

A last feature that you might be interested in knowing about is what happens to the small directory ribbons in the preview pane on scrolling. To help you more easily identify the directory that holds the files you are scrolling by, the topmost directory ribbon will stick to the top bar. This way you will always know in which directory the files at the top of the preview pane are.
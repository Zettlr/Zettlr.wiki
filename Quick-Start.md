If you are unsure whether or not Zettlr fulfills your needs or want to directly start using it, this page is for you. In the next few sentences I will explain to you the most common tasks Zettlr has been built for.

## Change the root directory

If you open up Zettlr for the first time, the app will automatically open your `Documents`-directory.  Also, if your previously selected directory does no longer exist, it will fall back to this directory.

To begin writing, you can either leave the choice (if you have already been keeping your files in the `Documents`-directory) or open a different directory (that, e.g., is automatically backed up via a Cloud service of your choice).

Press `Cmd/Ctrl+O` to open the dialog, select another directory and click on `Open`. You can also create a directory in the dialog, if your operating system supports that.

> Zettlr will always save your last opened directory in its configuration file and open it on every launch of the app to reduce the friction in your workflow.

> The root directory is something special. You may neither (re)move it nor rename it from within the app. In any case the directory should have a catchy name that holds all your different tasks, occupations and papers in several subdirectories.

Refer to the **samples** to get inspiration of how to name your root and how to sort your files.

## Create a subdirectory

The next task you might want to do immediately after trying out Zettlr for the first time is creating a new directory in your root, e.g. `My Papers` or `My Projects`. It is useful to imagine your Zettlr root directory to be something similar to your `Home`-Directory. Your Home-directory contains directories for images, videos, music, your documents and, mostly, a dedicated directory for your Dropbox or Nextcloud installation if you are backing up your data with these services. Your Zettlr-Root-Directory is something very similar.

Press `Cmd/Ctrl+Shift+N` or right-click on your root directory to open up the dialog to create a new directory. Now just enter a name and the directory will be created. You can add as many subdirectories as you like.

> The shortcut for creating a directory will always use the currently selected directory to add the new one to.

> All dialogs that are opened by Zettlr can be closed (and the action therefore aborted) either by pressing `ESC` while the input field is focused or left-clicking on the dark background.

## Create files

After you have set up your structure, you may want to begin adding files that hold your notes, papers and other documents you might want to create.

Press `Cmd/Ctrl+N` to add a new file to the currently selected directory or right-click on a directory to create a file in another directory. You will then be prompted to enter a new name. If you do not specify the `.md`-extension, Zettlr will automatically add it. Your new file will automatically be opened so that you can directly begin writing.

> Don't worry if you change your mind about the name of your files and directories — you can always rename them using either the shortcuts `Cmd/Ctrl+Shift+R` (for directories) or `Cmd/Ctrl+R` (for files) to rename the currently selected directory or file, or use the context menu on any directory or file. A rename dialog will open up that lets you change the name to your liking. Also, if you do not provide the `.md`-Extension, Zettlr will automatically add it for you.

You can save the files using `Cmd/Ctrl+S`. A small star in the title bar (or the Modified-indicator on macOS) will indicate that there are unsaved changes.

## Previewing files

A last step for this quick start is how to preview your files. Of course, Markdown comes only with the bare minimum of formatting and therefore it depends upon the editor on how to display it. Also, Word processors like Microsoft Word or LibreOffice do not support Markdown. Therefore, I've implemented a way to **export** your files.

You can export the currently opened file by pressing `Cmd/Ctrl+E`. A dialog will open up letting you choose the target format of the export.

> Please remember that the files itself are exported. Therefore, **unsaved changes will not be reflected in your export**. Just press `Cmd+S` to save your files prior to export.

When you first use Zettlr and haven't been using some special programs to write your texts before, you will be **presented with warnings**. Zettlr relies on two **external software packages** for exporting files, called **pandoc** and **LaTeX**.

To export, just follow the links to download and install pandoc and LaTeX. Then restart Zettlr so that it can detect the newly installed software packages and offer you the export options you want.

**Both pandoc and the recommended LaTeX packages are free and trustworthy software packages. By separating these programs from Zettlr, you can be sure that all three programs will work properly and therefore I've added this small caveat.**

> Because pandoc and LaTeX offer a magnitude of different software formats to choose from, I will in the future try to implement all exporting options so that you can make use of the full power of both pandoc and LaTeX.
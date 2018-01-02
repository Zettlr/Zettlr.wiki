One of the huge benefits of switching to Markdown to write documents is, that the documents themselves are searchable through your operating system's built-in search (e.g. Cortana on Windows, Spotlight on macOS or Dash on Linux systems). But of course it helps a lot if you don't have to leave the program when you are searching for something. That's where the search comes in! There are basically three distinct search functions: A fast filtering function that you use everytime you select another directory in the list on the left, a document-wide search and a global search.

## Filtering files

The first function has already been mentioned on multiple occasions. As the preview list only displays all files inside a given directory and all of its sub-directories, just select different directories to narrow down the list of all files to the ones you need to see. Or, select your root directory to get the full list.

## Searching in files

If you are searching for specific phrases or words inside your currently opened file, just press `Cmd/Ctrl+F`. The editor will then try to find what you are searching for. Just hit `Enter` repeatedly while the search bar is focused to cycle through the matches. Press `ESC` or click outside the searchbar or hit `Cmd/Ctrl+F` again to hide the search.

The search itself can also make use of regular expressions. You probably won't need it, but just in case: You can enter Javascript-enabled regular expressions by encapsulating your search with slashes (e.g., `/[\w]/` would highlight all words).

## Searching globally

The most important aspect of searching is, in fact, the global search which you can trigger by hitting `Cmd/Ctrl+Shift+F`. The search bar will appear on top of your preview pane, because you can decide which files will be searched: Only those currently visible in the pane. That means you can choose which files will be searched by selecting an appropriate directory in the list — use the filtering function to your benefit!

If you want to search _all_ files at once, select your root folder. If you only want to search in a specific directory, select that before searching. In most cases you have an idea where the text you need is located. For instance, if you are searching for a quote on a certain issue that is quotable in scientific research you may not want to search through all your thoughts and ideas, but limit your search to the directory where you store your excerpts of scientific texts and papers.

The search itself is rather powerful. You can make use of several diffent operators to specify exactly what you are searching for:

* **AND-operator:** Type `Boat Ship` to only display the files that contain both the term "boat" and the term "ship"
* **OR-operator:** Type `Boat | Ship` to select all files that contain either the word "boat" or the word "ship"
* **Exact-Match-operator:** Type `"Boat Ship"` to search your files for that exact phrase.

Of course, you can chain all of these operators. So you could search for `"Boat Ship" | vessel captain` to display only files that either contain the exact phrase "Boat Ship" or the word "vessel" and also include the word "captain".

Don't worry if you do not remember the complete word you are searching for: Zettlr will try to match your search terms also to partial words, so the word "trooper" would also match "Stromtrooper" as well as "Troopership" as would the phrase "Boat Ship" also match a "Steamboat Ship".

While Zettlr is searching, it will display a small, green progress bar at the bottom of the search field to indicate the status of your search. It will first hide all files and only leave the directories, then search for your terms and reveal all files again that matched against your search.

To find the exact place where your search matched, select a file and do a search on it to reveal the location of your match.

> Zettlr will always try to match the title of your file first. This speeds up the search process, because Zettlr will abort searching as soon as all your criteria have been fulfilled and return a positive search result. This way you may quickly find files by typing the file name.
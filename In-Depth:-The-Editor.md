At the heart of Zettlr sits of the powerful markdown editor that takes up most space in the window. It uses a highly sophisticated editor software called **CodeMirror** and therefore offers a lot of features out of the box.

## Writing Markdown

The idea behind Zettlr is to remove unnecessary markup and styling from your writing process. What matters is the _content_ you produce, not the form in which it is presented. Of course, a little bit of formatting is always necessary, such as displaying headings bigger than the rest of the text. But if it comes to colors and text align, nobody really needs plenty of options to get writing. The formatting is what happens _afterwards_.

Therefore Zettlr lets you write `Markdown`-files. Markdown is a very simple markup language that only contains a small amount of formatting symbols that you may already know! In recent years, more and more apps have discovered the power of Markdown, and even WhatsApp uses it to enable simple formatting of WhatsApp-Messages!

A Markdown-Document only consists of pure text and comes with a lot of benefits:

* Markdown is **platform independent**. Any Markdown file written on macOS can without any conversion be edited on Windows and Linux alike. All you need is a text editor. And with "Notepad" (Windows), "TextEdit" (macOS) or "GEdit" (Ubuntu) you can write Markdown.
* Markdown's syntax is designed in such a way that **even without any syntax highlighting you get the idea of a Markdown document**. Even with plain text, it is easy to spot all headings, because they have leading hash signs (#), lists are indicated with bullets or numbers and emphasized text is encapsulated in underscores or stars.
* Markdown is an **open source standard**, meaning everybody can implement it into software (just as I did!) and begin building upon it. This also means that you can **expect most apps to understand it**.
* As Markdown is so simple and does not add any formatting by itself, any app can introduce a different way of previewing. **There are tons of Markdown apps that use different approaches to writing**. If Zettlr doesn't fit you, you can always choose from a plethora of different free, open source apps.
* And many more …

> If you want to know exactly what Markdown can do and what it can't, refer to the **Markdown** section.

## Editing text

Editing text with Zettlr is extremely simple. Just create a new file or select an existing one, click inside the editor and begin writing. Use Markdown formatting as you need it and make use of some shortcuts that make it even simpler to add formatting:

* `Cmd/Ctrl+B`: Make text **bold**
* `Cmd/Ctrl+I`: _Emphasize_ text
* `Cmd/Ctrl+K`: Create a new [link](https://www.zettlr.com). Selected text will become the description — you only need to add the URL!
* `Cmd/Ctrl+I`: Insert an image. If you selected text, it will become the description of the image. Just add a path to your image. **Attention:** Try to always pass absolute paths, because then it does not matter where your file resides on your disk.
* `Tab`: Indent any given list one level.
* `Shift-Tab`: Un-indent a list one level.

Of course, all other default shortcuts that work on any text editor will also work by default: Copy text with `Cmd/Ctrl+C`, insert it with `Cmd/Ctrl+V` or cut it by pressing `Cmd/Ctrl+X`. Undo and redo is also supported just as removing whole words or lines. Just write as you are used to writing.

## Special features of CodeMirror

But because CodeMirror is so powerful, there are also other great options that you can make use of (if you need them).

* Press `Cmd/Ctrl+Alt` and click somewhere in the text. Now you will have **two cursors** at your disposal! This is mostly useful if you are about to write some text several times to save time. To leave that multi-cursor-mode, just click anywhere in the text without the modifier keys pressed.
* Press `Cmd/Ctrl+Alt` and select some text. Now you can **select several portions of text** at once. This is useful if you want to create two or more links at once: Just select the portions of text that should serve as the description of these links and press `Cmd/Ctrl+K` to transform all the selections into links — at once! This also works with all other commands like boldening, making text italic or transforming into an image.
* If you have nothing selected, pressing `Cmd+X` will **cut the full line**.
* CodeMirror **auto-closes quotes and brackets** to save you time! Whenever you type a "- or a (-character, it will present you with the closing character automatically. And when you are done with your quote, just type " or ), it will _not add the character a second time_ but just "jump" over it!
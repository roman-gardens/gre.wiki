GRE recommends the use of VS Code (Microsoft's Visual Studio Code) for working with the GRE source files.

First, make sure you have completed the steps in [Setting up your own copy of GRE](Setting-up-your-own-copy-of-GRE).

Once you have done that, whenever you open VS Code, it should remember where you left off, with all the files you had open in your last session.  If you do not see them, try clicking the "Explorer" icon (top icon on the left) <img width="52" height="54" alt="image" src="https://github.com/user-attachments/assets/3e7c0973-7d1e-49db-9673-cf08037c51b6" />

You can also restore a previous session by going to the "File" menu and clicking "Open Recent".

## Previewing a garden

The garden articles can be found in the explorer, under "content" > "place", where they are organized by province and location.  When viewing the source code for a garden, there are two main ways of previewing what the article may look like.  One option is to use the internal Markdown Preview feature of VS Code:

- In VS Code, press `CTRL-SHIFT-P` and then type to find "Markdown: Open Preview to the Side"

This opens a sub-window to the right, showing the Markdown code partially converted into headings, bulleted lists, links etc.  However it does not do anything to transform shortcodes for images, keywords, or ids, and does not show page metadata from the front matter.

The second option is to use Hugo to generate a local copy of the website, and view the page in your web browser:

- In VS Code, open the terminal ("View" menu > "Terminal")
- Type the command `hugo server -D` and press `ENTER` (the `-D` tells hugo to include drafts)
- It may take several seconds for Hugo to build the site and start the server.  When it is ready, you should see the message:
    ```
    Web Server is available at http://localhost:1313/ (bind address 127.0.0.1)
    Press Ctrl+C to stop
    ```
- Control-click the `http://localhost:1313` URL in the terminal to open the link in your web browser
- You should see the page as it would appear on the real website -- except it is just running on your local computer.




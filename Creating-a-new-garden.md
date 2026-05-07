To add a new garden article, we can run a Hugo command that will create a file based on the [garden archetype](https://github.com/roman-gardens/gre/blob/main/archetypes/garden.md?plain=1) (template).

First, open the terminal:
- In VS Code, open the terminal ("View" menu > "Terminal")

Next, type the command `hugo new <PATH> -k garden` and press `ENTER`, replacing `<PATH>` with the full path to the new file, starting from the `content` directory.  For example, to create a garden file called "house_of_the_rising_sun.md" in Ostia, Italia:
```
hugo new place/italia/ostia/house_of_the_rising_sun.md -k garden
```
When specifying the path and filename, only use letters, numbers, underscores, and hyphens (replace any spaces or other punctuation with a hyphen) and end the filename with the `.md extension`.  Follow the [guidelines for filenames](https://github.com/roman-gardens/gre/wiki/Reviewing-a-Garden#filenames).

The `-k` parameter tells Hugo what "kind" of file we want to create, so that it can use the corresponding template.

Note that, if the `italia` and `ostia` directories do not already exist, then they will be created automatically.  In that case, it will also be necessary to create `_index.md` files for any newly created directory in order for the place and its garden to display properly in the website.  We can create these files as place pages using the [place template](https://github.com/roman-gardens/gre/blob/main/archetypes/place.md?plain=1).  For example:
```
hugo new place/italia/my-new-place/_index.md -k place
```

## Editing the new file

When editing a newly-created file, be sure to check the `title` in the front matter.  It will be generated based on the path/file name, title-cased and with spaces instead of underscores, but will likely need further attention.
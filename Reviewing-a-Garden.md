To review a draft article for a garden, several page elements should be checked.

## Filenames

File and directory names should only include plain lowercase letters, numbers, underscores, and hyphens.  Garden filenames should always end with the `.md` extension.  There should be no other punctuation!  If necessary, right-click a folder/file in the VS Code explorer panel to rename it.  The filename of a garden should be relatively short, enough to distinguish it from other gardens in the same directory.

For example, instead of:

- example-location
    - house-1-with-large-peristyle.md
    - house-2-with-the-apsed-pool.md
    - the-garden-of-the-house-of-the-lion.md

This would be better (the longer names would still appear in the `title` in the front matter):
- example-location
    - house-1.md
    - house-2.md
    - house-of-the-lion.md

## Delete Province/Place information

Previously, garden articles were written to include details about the province or place, and this information was duplicated across many garden articles.  Now, this information should be moved out of the garden articles and into the page for the province/place.  The garden will still be linked to the province/place based on the directory structure of the repo.

- Before deleting any province/place information from the garden, make sure it exists in the `_index.md` file of the province/place folder that contains the garden.
- Once that has been confirmed that this information exists in the corresponding province/place article, delete any the following sections from the garden article:
    - Province
    - Province Description
    - Location
    - Location Description
    - Sublocation
    - Sublocation Description
    - Garden (if it just restates the page title that exists in the front matter)
    - House (if it just restates the page title that exists in the front matter)

## Move keywords

The "Keywords" section should be moved down to just after "Bibliography", and before "Places".

Add any additional keywords, based on terms found in the description.  For a list of official GRE keywords, see [https://roman-gardens.github.io/meta/#linkedkeywords](https://roman-gardens.github.io/meta/#linkedkeywords)

To add a new keyword:
- Add a blank line after the existing keywords
- Type `kw` (or `keyword`), then press CTRL-SPACE and press enter
- Type the new keyword between the double quotes

## Garden Description

The heading of this section may need to be renamed from "House Description" to "Garden Description".

- Review the text of the description.
- Remove any editorial comments, addressing them as needed.
- Remove any italics, which are marked with asterisks `*like this*`

## Front Matter
    - `title` should have the title as it should appear on the website
        - The title should be brief, but descriptive
    - `type: garden`
    - add your name to `contributor` (separate multiple names with comma followed by a single space)
    - set the `modified` date to today (always use YYYY-MM-DD format)
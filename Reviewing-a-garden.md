## Always work from the latest version of the repo

Before beginning an editing session, it is a good idea to make sure that you are working with the latest versions of all the files.  This involves two steps:

1. Go to your fork of the repo on GitHub.  If it says that your branch is "behind" the main repo, then click the "Sync fork" button, then click the "Update branch" button:

https://github.com/user-attachments/assets/e07741d3-0fae-4821-bc9a-5ed16078054c

2. In VSCode, look in the bottom left corner.  If you see a number next to the down arrow, that means there are that many updates to be brought down to your local computer.  Click it to download the changes.

<img width="378" height="155" alt="image" src="https://github.com/user-attachments/assets/7c3e4af0-c4cc-40d6-9264-3d16dfc4055d" />


# Reviewing a garden

To review a draft article for a garden, several page elements should be checked.  You can [preview the article as it will appear on the website using Hugo](https://github.com/roman-gardens/gre/wiki/Intro-to-VS-Code#previewing-a-garden-with-hugo).

## Filenames

File and directory names should only include plain lowercase letters, numbers, underscores, and hyphens.  Garden filenames should always end with the `.md` extension.  There should be no other punctuation!  If necessary, right-click a folder/file in the VS Code explorer panel to rename it.  The filename of a garden should be relatively short, enough to distinguish it from other gardens in the same directory.  In most cases, GRE prefers to use the Roman name of places, but the English name of gardens.

For example, instead of:

- example_location
    - house_1_with_large_peristyle.md
    - house_2_with_the_apsed_pool.md
    - the_garden_of_the_house_of_the_lion.md

This would be better (the longer names could still appear in the `title` in the front matter):
- example_location
    - house_1.md
    - house_2.md
    - house_of_the_lion.md

## Front Matter

- Set `title` should have the title as it should appear on the website
    - Title Case with proper punctuation as needed
    - Use proper diacritics (accents, etc.) as needed (unlike the filename, which should be plain letters only)
    - The title should be brief, but descriptive, and unique within the province/sublocation
- Set `type: garden` for all garden articles
- Set `author` to the main author or co-authors of the garden text
- Add your name to `contributor` (separate multiple names with comma followed by a single space)
- If the article text was translated, add a `translator` (between the `author` and `contributor` lines)
    - If the text was not translated, delete the `translator` line
- Set the `modified` date to today (always use YYYY-MM-DD format)
- set `draft: false` if the article is ready to be published (otherwise leave it `true`)

## Dates

If the garden description mentions any dates for the garden, these should be in the "Dates" section at the top of the article.  This section may need to be moved from further down in the file, as it was previously entered just before the bibliography.

If the dates of the excavation are known, these can be listed in an "Excavation Dates" section just below the "Dates" section.

All dates (except for those in bibliography titles, where they should remain as published) should be written using BCE or CE after the number, for example:
- 44 BCE
- 117 CE
- 27 BCE to 14 CE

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

## Garden Description

The heading of this section may need to be renamed from "House Description" to "Garden Description".

- Review the text of the description.
- Remove any editorial comments, addressing them as needed.
- Remove any italics, which are marked with asterisks `*like this*`

## Maps, Plans, and Images

Check the localhost preview of the website to make sure that any images are linked properly.  If there are any broken images that do load, let us know.

(We still need to write guidelines for images and image captions.)

## Bibliography

Check the bibliography section for formatting -- view the `localhost` version of the page in your web browser.
- GRE generally uses [AJA style](https://ajaonline.org/submissions/references/) (American Journal of Archaeology)
- Use `*asterisks*` to italicize book titles, journal titles, etc.
- Links to WorldCat can be added with the following example syntax:
`[(worldcat)](https://search.worldcat.org/title/940998520)`

## Keywords

The "Keywords" section should be moved down to just after "Bibliography", and before "Places".

In the `localhost` version of the webpage, look for any keywords that do not have a corresponding blue link to AAT.  If the blue link is missing, then it might be necessary to pluralize the term so that it exactly matches the [list of official GRE keywords](https://roman-gardens.github.io/meta/#linkedkeywords).  Note that there are also some terms like "literary gardens" that GRE uses that are not AAT terms -- these will eventually be added to the GRE list.

Add any additional keywords based on the description text.  To add a new keyword:
- Add a blank line after the existing keywords
- Type `kw` (or `keyword`), then press CTRL-SPACE and press ENTER to select "GRE keyword shortcut"
- Type the new keyword between the double quotes

## Places

Remove any linked places that are actually for the higher-level province/place.  The garden article should only contain linked places for the specific garden or site of the garden.  You can try to [search Pleiades for the site](https://pleiades.stoa.org/), but note that in most cases, there will not yet be a Pleiades entry except for the more famous sites/gardens.  (We aim to eventually create new Pleiades entries for the GRE gardens.)

To add a new linked place ID:
- Add a blank line after the existing keywords
- Type `id`, then press CTRL-SPACE and press ENTER to select "GRE id shortcut"
- Type the new keyword between the double quotes

## Comment-out any empty sections

If there are any empty sections for which there is no content, "comment-out" the section heading by putting HTML comment tags around the heading (`<!-- ` before the heading and ` -->` after). This will prevent those headings from displaying on the website.

For example, here the "Maps" and "Plans" sections have been commented out:
```
<!-- ## Maps -->

<!-- ## Plans -->
```
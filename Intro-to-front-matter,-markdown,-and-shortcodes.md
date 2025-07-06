# Front matter

Front matter is metadata that appears at the top of the source file for each page.  Specifically, GRE uses YAML-formatted front matter, and it looks something like this:

```
---
gre_id: "ac3df48e02"
aliases: [/id/ac3df48e02]
type: garden
title: "Grove at the shrine of Aiakos"
latlon: [ 37.739227, 23.518981 ]
author: Maureen Carroll
contributor: Jane Millar, Amartya Shri
date: 2021-04-21
modified: 2025-06-29
draft: false
---
```

The front matter must appear at the very top of the file.  It starts with a line containing three hyphens `---` and ends with the same.  Each line in the front matter defines a metadata value for the page, as described here:

* `gre_id` (automatically generated) is an internal ID for the article
* `aliases` (automatically generated) defines any links that will point to this article, in this case it's "permalink" containing the ID
* `type` defines whether the page describes a `garden`, `place`, or `person`
* `title` is the name of the garden, place, or person being described
* `latlon` defines a point location for a garden (when known)
* `author` is the main author of the text of the page.  If more than one, separate the names with a comma followed by a space `, `
* `contributor` is anyone who contributed significantly to the article (for example, the editor of the file)
* `date` (automatically generated) is the date the file was created
* `modified` is the date of the latest modification to the file
* `draft` indicates whether the article is still a draft (if `true`, it will not yet be published to the public website)


# Markdown

[Markdown](https://daringfireball.net/projects/markdown/syntax) is a lightweight syntax for creating formatted text using plaintext.  It supports things like headers, lists, emphasized text, links, and images.

When we are editing the source of a GRE article using Markdown, we only see the plaintext, not the final formatting that will appear on the GRE website.  However, VSCode will automatically add some color-coding, which helps to visually distinguish various elements:

![image](https://github.com/user-attachments/assets/479bae9f-caf9-42ec-aecd-0d1e5423c3b8)

On the GRE website, this would be transformed into:

![image](https://github.com/user-attachments/assets/6d8dcff8-9126-4523-8104-33a12337b028)
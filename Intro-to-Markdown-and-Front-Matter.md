## Markdown

Markdown is a lightweight syntax for creating formatted text.  It supports things like headers, lists, emphasized text, links, and images.

When we are editing the source of a GRE article using Markdown, we only see the plaintext, not the final formatting that will appear on the GRE website.  However, VSCode does automatically add some color-coding, which helps to visually distinguish various elements:

![image](https://github.com/user-attachments/assets/479bae9f-caf9-42ec-aecd-0d1e5423c3b8)

On the GRE website, this would be transformed into:

![image](https://github.com/user-attachments/assets/6d8dcff8-9126-4523-8104-33a12337b028)


## Front matter

Front matter is metadata that appears at the top of each GRE article.  Specifically, GRE uses YAML-formatted front matter, and it looks something like this:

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
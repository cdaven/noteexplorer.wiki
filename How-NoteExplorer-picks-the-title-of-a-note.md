Notes usually have titles, and they can be specified in three ways:

1. You can put the title inside a YAML frontmatter at the top of the note
2. You can put the title in a "heading 1" at the beginning of the note
3. You can put the title in the note's filename

NoteExplorer looks in these places from top to bottom, and uses the first title it can find. This behaviour is copied from Zettlr, but also seems like the most reasonable way to do it.

## YAML Frontmatter

This works [just like in Zettlr](https://docs.zettlr.com/en/core/yaml-frontmatter/). You can add metadata before any content in the note, like this:

```md
---
title: There and back again
author: Bilbo Baggins
...
```

There must be a space after the colon, and if the title contains a colon, it must be surrounded by quotes:

```
title: "There and back again: Chapter I"
```

## Heading 1

Using ATX-style Markdown highest-level heading. Note that the first "heading 1" will be used, if you have multiple in your note.

```md
# An unexpected journey

This is a story of long ago ...
```

Note that headings inside code blocks are ignored, but not inside HTML comments.

Note that Setext-style headings are not supported, where you put `========` on the following line.

## Filename

Since filenames cannot contain all characters, and these rules are different on different operating systems, this is considered a fallback, and not recommended as you primary way to set the title.

If the filename contains an ID, it is not included in the title.

A file with the name "20210119212027 There and back again.md" will get the title "There and back again".
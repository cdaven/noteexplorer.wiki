NoteExplorer can collect incoming links from other notes, and list these in a "backlinks" section:

```bash
noteexplorer . update-backlinks
```

By default it puts all backlinks at the end of every note, below a `## Links to this note` heading (see the [--backlinks-heading option](https://github.com/cdaven/noteexplorer)). An example:

```md
# An unexpected journey

This is a story of long ago ...

## Links to this note

- [[The Fellowship of the Ring]]
```

You _can_ keep writing after these backlinks, if you wish. The next time you run `update-backlinks`, the backlinks will be updated in-place, right after the heading, `## Links to this note`.
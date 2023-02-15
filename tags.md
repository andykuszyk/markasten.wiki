---
tags:
- markasten
- tags
- formatting
---

# Tags
Markasten supports building an index of tagged Markdown files using the `markasten tags` command.

A tagged file is any file starting with a header like this:

```markdown
---
tags:
- tag1
- tag2
---
```

When Markasten scans a file, if it finds `---` as the first line, it will read the text that follows up to the next `---` as YAML metadata. Any entries in the `tags` list will be read as tags for that file.

The `markasten tags` command will scan the input path recursively looking for tagged files, and build an index based on the tags. You can see an example of this in the [INDEX.md](INDEX) file in this wiki.

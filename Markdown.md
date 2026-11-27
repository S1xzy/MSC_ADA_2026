# Markdown Syntax Cheat Sheet

A quick reference for the most commonly used Markdown syntax.

---

## 1. Headings

Use `#` symbols before text to create headings (`#` for H1 down to `######` for H6).

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```

---

## 2. Text Formatting (Emphasis)

| Style | Syntax | Example Output |
| :--- | :--- | :--- |
| **Bold** | `**text**` or `__text__` | **text** |
| *Italic* | `*text*` or `_text_` | *text* |
| ***Bold & Italic*** | `***text***` or `___text___` | ***text*** |
| ~~Strikethrough~~ | `~~text~~` | ~~text~~ |
| `Inline Code` | `` `code` `` | `code` |

---

## 3. Lists

### Unordered List
Use `-`, `*`, or `+` followed by a space. Indent with 2 or 4 spaces for nested items.

```markdown
- Item 1
- Item 2
  - Nested item 2.1
  - Nested item 2.2
```

### Ordered List
Use numbers followed by a period and a space.

```markdown
1. First item
2. Second item
   1. Nested item
3. Third item
```

### Task List
```markdown
- [x] Completed task
- [ ] Incomplete task
```

---

## 4. Coding Sections (Code Blocks)

Use triple backticks (```` ``` ````) to create a multi-line code block. Add a language name after the opening backticks for syntax highlighting.

````markdown
```python
def greet(name):
    return f"Hello, {name}!"

print(greet("World"))
```
````

Output:

```python
def greet(name):
    return f"Hello, {name}!"

print(greet("World"))
```

---

## 5. Tables

Create tables using pipes (`|`) for columns and hyphens (`-`) for the header separator. Use colons (`:`) to set column alignment.

```markdown
| Left-Aligned | Center-Aligned | Right-Aligned |
| :--- | :---: | ---: |
| Row 1 Col 1 | Row 1 Col 2 | 100 |
| Row 2 Col 1 | Row 2 Col 2 | 250 |
```

Output:

| Left-Aligned | Center-Aligned | Right-Aligned |
| :--- | :---: | ---: |
| Row 1 Col 1 | Row 1 Col 2 | 100 |
| Row 2 Col 1 | Row 2 Col 2 | 250 |

---

## 6. Links & Images

```markdown
<!-- Link -->
[Link Text](https://example.com)

<!-- Link with Title -->
[Link Text](https://example.com "Hover Title")

<!-- Image -->
![Alt Text](path/to/image.png)
```

---

## 7. Blockquotes

Use `>` at the start of a line to create a blockquote.

```markdown
> This is a blockquote.
>
> > This is a nested blockquote.
```

Output:

> This is a blockquote.
>
> > This is a nested blockquote.

---

## 8. Horizontal Rule

Use three or more hyphens (`---`), asterisks (`***`), or underscores (`___`) on their own line.

```markdown
---
```

---

## 9. Escaping Special Characters

Put a backslash (`\`) in front of Markdown characters to display them literally.

```markdown
\*Not italic\*
\# Not a heading
```

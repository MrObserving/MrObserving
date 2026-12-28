<div align="center">

<img alt="Archive Header Banner" src="%E0%B9%84%E0%B8%A1%E0%B9%88%E0%B8%A1%E0%B8%B5%E0%B8%8A%E0%B8%B7%E0%B9%88%E0%B8%AD%20882_20261228181259.png" width="300">

<br><br>

## Welcome to the tour codes

</div>

hi! my name is Mr Observing, I'm here to letting some of you know more codes that can be used. and my nickname is M.O if wanted.

<div align="center">

#### An exhaustive reference sheet covering every official Markdown rule, GFM extension, whitelisted HTML element, and built-in renderer on GitHub.

</div>

<br>

## Part 1: Headings, Dividers & Structure

### 1. ATX Headings & Automatic Anchors
One to six hash symbols create heading levels one through six, and GitHub automatically generates an outline menu and clickable anchor links for each one.

# Heading Level 1
## Heading Level 2
### Heading Level 3
#### Heading Level 4
##### Heading Level 5
###### Heading Level 6

```markdown
# Heading Level 1
## Heading Level 2
### Heading Level 3
#### Heading Level 4
##### Heading Level 5
###### Heading Level 6
```

<br>

### 2. Setext Underline Headings
Typing equals signs or hyphens directly underneath a line turns it into a level one or level two heading without hash symbols.

Heading Level One
=================

Heading Level Two
-----------------

```markdown
Heading Level One
=================

Heading Level Two
-----------------
```

<br>

### 3. Thematic Horizontal Rules
Three or more hyphens, asterisks, or underscores on a line create a horizontal divider.

---

```markdown
---
***
___
```

<br>

### 4. Blockquotes & Nested Quotes
Angle brackets create indented quote blocks, and stacking them creates nested layers.

> Outer quote level
>> Nested quote level

```markdown
> Outer quote level
>> Nested quote level
```

<br>

## Part 2: Inline Text, Escapes & Entities

### 5. Markdown & HTML Text Styling
All supported inline formatting tags combined in one list.

* **Bold:** `**Text**` or `__Text__` or `<b>Text</b>` or `<strong>Text</strong>` renders as **Text**
* **Italic:** `*Text*` or `_Text_` or `<i>Text</i>` or `<em>Text</em>` renders as *Text*
* **Bold & Italic:** `***Text***` renders as ***Text***
* **Strikethrough:** `~~Text~~` or `<s>Text</s>` or `<del>Text</del>` renders as ~~Text~~
* **Underline:** `<ins>Text</ins>` renders as <ins>Text</ins>
* **Highlight:** `<mark>Text</mark>` renders as <mark>Text</mark>
* **Superscript:** `Text<sup>1</sup>` renders as Text<sup>1</sup>
* **Subscript:** `Text<sub>2</sub>` renders as Text<sub>2</sub>
* **Keyboard Key:** `<kbd>Ctrl</kbd> + <kbd>C</kbd>` renders as <kbd>Ctrl</kbd> + <kbd>C</kbd>
* **Sample Output:** `<samp>System ready</samp>` renders as <samp>System ready</samp>
* **Math Variable:** `<var>x</var>` renders as <var>x</var>
* **Teletype Monospace:** `<tt>Monospace</tt>` renders as <tt>Monospace</tt>
* **Inline Quote:** `<q>Short quote</q>` renders as <q>Short quote</q>

```markdown
**Bold** | *Italic* | ***Both*** | ~~Strike~~
<ins>Underline</ins> | <mark>Highlight</mark>
<sup>Super</sup> | <sub>Sub</sub> | <kbd>Key</kbd>
<samp>Sample</samp> | <var>x</var> | <tt>Teletype</tt> | <q>Quote</q>
```

<br>

### 6. Backslash Escapes & Inline Code Escapes
* **Backslash Escapes:** Place a backslash before symbols like `\*`, `\#`, `\[`, or `\_` to show them as plain characters instead of formatting.
* **Double-Backtick Escapes:** Wrap text in double backticks `` ``like `this` `` `` to show literal single backticks inside inline code.

```markdown
\*Not italic\*
``Inline code with a `backtick` inside``
```

<br>

### 7. HTML Character Entities
Named and numeric HTML entities render special typography symbols cleanly.

&copy; &reg; &trade; &sect; &para; &dagger; &ddagger; &larr; &rarr; &uarr; &darr; &infin; &ne; &le; &ge;

```html
&copy; &reg; &trade; &sect; &para; &dagger; &ddagger;
&larr; &rarr; &uarr; &darr; &infin; &ne; &le; &ge;
```

<br>

## Part 3: Lists, Tables & Links

### 8. Ordered, Unordered & Task Lists
Standard lists support nested indentation, custom starting numbers, and interactive checkboxes.

1. First numbered item
   * Nested bullet item
   * Another nested item
5. Custom starting number
   - [x] Completed task item
   - [ ] Incomplete task item

```markdown
1. First numbered item
   * Nested bullet item
   * Another nested item
5. Custom starting number
   - [x] Completed task item
   - [ ] Incomplete task item
```

<br>

### 9. Markdown Tables with Column Alignment
Colons inside the header separator row control left, center, and right alignment.

| Left Aligned | Center Aligned | Right Aligned |
| :--- | :---: | ---: |
| Item A | Item B | Item C |
| Row 2 | Row 2 | Row 2 |

```markdown

| Left Aligned | Center Aligned | Right Aligned |
| :--- | :---: | ---: |
| Item A | Item B | Item C |
| Row 2 | Row 2 | Row 2 |
```

<br>

### 10. Advanced HTML Tables
Whitelisted HTML table tags allow merged cells using `colspan` and `rowspan`, plus custom header groups.

<table>
  <thead>
    <tr>
      <th colspan="2">Merged Header</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">Merged Side Cell</td>
      <td>Top Right Cell</td>
    </tr>
    <tr>
      <td>Bottom Right Cell</td>
    </tr>
  </tbody>
</table>

```html
<table>
  <thead>
    <tr>
      <th colspan="2">Merged Header</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">Merged Side Cell</td>
      <td>Top Right Cell</td>
    </tr>
    <tr>
      <td>Bottom Right Cell</td>
    </tr>
  </tbody>
</table>
```

<br>

### 11. Links, Autolinks, Reference Links & Custom Anchors
* **Standard & Titled Link:** `[GitHub](https://github.com "Hover Title")`
* **Autolink:** `<https://github.com>` or bare URLs convert automatically
* **Reference Link:** `[Reference Style][ref-id]` paired with `[ref-id]: https://github.com` at the bottom
* **Custom Jump Target:** `<a name="custom-anchor"></a>` linked via `[Jump to Target](#custom-anchor)`

```markdown
[GitHub](https://github.com "Hover Title")
<https://github.com>
[Reference Style][ref-id]
<a name="custom-anchor"></a>
[Jump to Target](#custom-anchor)

[ref-id]: https://github.com
```

<br>

## Part 4: GitHub-Specific Extensions

### 12. Native Alert Callouts
Five built-in callout boxes triggered by bracketed keywords inside blockquotes.

> [!NOTE]
> Useful details visitors should notice even when skimming.

> [!TIP]
> Helpful advice for doing something faster.

> [!IMPORTANT]
> Key rules required to understand a section.

> [!WARNING]
> Urgent info needing immediate attention.

> [!CAUTION]
> Advises about risks or negative outcomes.

```markdown
> [!NOTE]
> Useful details visitors should notice even when skimming.

> [!TIP]
> Helpful advice for doing something faster.

> [!IMPORTANT]
> Key rules required to understand a section.

> [!WARNING]
> Urgent info needing immediate attention.

> [!CAUTION]
> Advises about risks or negative outcomes.
```

<br>

### 13. Academic Footnotes
Clickable superscript links that jump to reference notes at the bottom of the page[^1].

```markdown
Clickable superscript links that jump to reference notes at the bottom of the page[^1].

[^1]: Native GitHub footnotes automatically create a divider line and return arrow at the bottom.
```

<br>

### 14. Diff Color-Coded Text Blocks
Using `diff` as the code block language highlights lines based on the starting symbol.

```diff
+ Plus sign creates a green line
- Minus sign creates a red line
! Exclamation mark creates an orange line
# Hash symbol creates a muted gray comment line
```

````markdown
```diff
+ Plus sign creates a green line
- Minus sign creates a red line
! Exclamation mark creates an orange line
# Hash symbol creates a muted gray comment line
```
````

<br>

### 15. Native Emoji Shortcodes & GitHub References
* **Emoji Shortcodes:** Wrapping keywords in colons like `:sparkles:` renders GitHub's built-in icon set.
* **User & Issue Mentions:** Typing `@username` links to a GitHub profile, and `#1` links to an issue or pull request inside a repository.

```markdown
:sparkles: :zap: :star:
@github
```

<br>

## Part 5: Media, Math & Diagrams

### 16. Theme-Aware Images & URL Mode Fragments
Swap images between dark mode and light mode using either `<picture>` tags or `#gh-dark-mode-only` and `#gh-light-mode-only` URL suffixes.

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="dark-asset.png">
  <source media="(prefers-color-scheme: light)" srcset="light-asset.png">
  <img alt="Adaptive Asset" src="default-asset.png" width="100%">
</picture>

![Dark Only](dark-asset.png#gh-dark-mode-only)
![Light Only](light-asset.png#gh-light-mode-only)
```

<br>

### 17. Native Video & Audio Embeds
Pasting a direct link to an `.mp4`, `.mov`, or `.webm` file uploaded to GitHub issues renders a native playable media box automatically.

```markdown
https://github.com
```

<br>

### 18. Inline & Block LaTeX Math
Single dollar signs `$` render inline equations like $E = mc^2$, while double dollar signs `$$` on their own empty lines render centered display blocks.

$$
\mathbf{Display\ Header} \quad \mathbf{/} \quad \textsf{Typography}
$$

```markdown
Inline equation: E = mc²

\[\mathbf{Display\ Header} \quad \mathbf{/} \quad \textsf{Typography}\]
```

<br>

### 19. Native Mermaid Diagrams
Convert plain text into interactive, zoomable vector charts that match GitHub's native light and dark modes automatically.

```mermaid
flowchart LR
    A[Plain Text] --> B[Mermaid Parser]
    B --> C[Flowcharts]
    B --> D[Timelines]
    B --> E[Mindmaps]
```

````markdown
```mermaid
flowchart LR
    A[Plain Text] --> B[Mermaid Parser]
    B --> C[Flowcharts]
    B --> D[Timelines]
    B --> E[Mindmaps]
```
````

<br>

## Part 6: Forgotten & Obscure Native HTML

### 20. Collapsible Drawers
Hide long code blocks or extra notes behind a clickable toggle using `<details>` and `<summary>`.

<details>
<summary><b>Click to reveal hidden drawer</b></summary>
<br>
Leave a blank line after the closing summary tag so Markdown renders inside the container.
</details>

```html
<details>
<summary><b>Click to reveal hidden drawer</b></summary>
<br>
Leave a blank line after the closing summary tag so Markdown renders inside the container.
</details>
```

<br>

### 21. Ruby Pronunciation Annotations
Whitelisted HTML `<ruby>`, `<rt>`, and `<rp>` tags display tiny phonetic guides directly above characters.

<ruby>漢<rt>kan</rt>字<rt>ji</rt></ruby>

```html
<ruby>漢<rt>kan</rt>字<rt>ji</rt></ruby>
```

<br>

### 22. HTML Definition Lists
An old-school semantic list style using `<dl>`, `<dt>`, and `<dd>` that creates clean indented term-and-description blocks without bullet points.

<dl>
  <dt>Native Formatting</dt>
  <dd>Visual layouts built strictly with GitHub's default theme and parser.</dd>
</dl>

```html
<dl>
  <dt>Native Formatting</dt>
  <dd>Visual layouts built strictly with GitHub's default theme and parser.</dd>
</dl>
```

<br>

### 23. Preformatted Blocks & Line Breaks
* **Preformatted Text:** `<pre>` preserves exact spaces and line breaks without syntax highlighting.
* **Hard Line Breaks:** End a line with two spaces, a backslash `\`, or `<br>` to force a line break without starting a new paragraph.

<pre>
Line 1   preserved spacing
Line 2   preserved spacing
</pre>

```html
<pre>
Line 1   preserved spacing
Line 2   preserved spacing
</pre>
```

<br>

### 24. Alignment Attributes & Invisible Source Comments
* **Alignment:** `<div align="center">`, `<p align="right">`, and `<img align="left" src="...">` control horizontal alignment across the page.
* **Hidden Comments:** Wrap private notes in `[//]: # "Hidden note"` or `<!-- Hidden note -->` so they stay visible in raw code but completely invisible on the rendered page.

```markdown
<div align="center">Centered Block</div>
<p align="right">Right Aligned Text</p>

<!-- Invisible HTML comment -->
[//]: # "Invisible Markdown reference comment"
```

---

<div align="left">
<sub>Built with official GitHub-Flavored Markdown and whitelisted HTML.</sub>
</div>

[^1]: Native GitHub footnotes automatically create a divider line and return arrow at the bottom... 

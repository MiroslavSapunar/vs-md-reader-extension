---
title: Visual checks
status: active
tags: [reader, checks]
---

# Visual checks

Open with ⇧⌘V (Ctrl+Shift+V on Windows and Linux). Each section says what you should **see**. For long prose, use `specimen.md`.

**See above this heading:** the front matter as a table, with narrow keys, a full-width rule under each row and space below it.

## 1. Controls

Click inside the preview first, so it has the focus.

| Do | See |
|---|---|
| ⌥⌘L (Ctrl+Alt+L) | Only the preview switches between light and dark |
| ⌥⌘L again | It returns to the editor theme's own mode |
| ⌥⌘P (Ctrl+Alt+P) | A page on a darker surround, with everything inside it |
| Set `mdReader.textWidth` to 50 | Text gets narrower; the wide table in section 7 does not |
| Set `mdReader.columnWidth` to 160 | Text stays the same; wide content grows if the window has room |
| Set `mdReader.fontSize` to 21 | Text, headings and code all grow |
| Open an untrusted folder in Restricted Mode | The preview keeps these styles |

Repeat sections 3, 5, 6 and 8 in light and in dark, and section 6 with `editor.wordWrap` on and off.

## 2. Headings

**See:** Montserrat, with each level smaller than the last. Only levels 1 and 2 have a rule; 5 and 6 are grey.

### Level 3

#### Level 4

##### Level 5

###### Level 6

## 3. Text

**See:** Roboto, about 79 characters per line at the default width, centred in the window. This paragraph is long enough to wrap a few times, so you can count a line or simply judge whether your eye finds the start of the next one without effort.

- Styles: **bold**, *italic*, ***both***, ~~struck~~, `inline code`, [a link](https://example.com)
- Accents, all in the same font: áéíóú ñ Ñ ü ¿qué? ¡sí! ç ã ő ž ł
- Symbols: “quotes” ‘single’ – — … € ™ ≠ ≤ → ✓
- `Inline code` and <kbd>Cmd</kbd> are as easy to read as the text around them
- HTML: H<sub>2</sub>O, x<sup>2</sup>
- A long path wraps inside the text: `/usr/local/share/a-rather-long-directory-name/another-long-directory-name/configuration-file.json`

## 4. Lists

**See:** even spacing and grey markers. Checkboxes replace the bullets, and done items have a filled box.

- First
  - Nested
    - Nested again
- Second, with code inside the item:

  ```bash
  echo "this block stays inside the list"
  ```

1. One
2. Two
   1. Two, one
   2. Two, two

- [ ] Open task
- [x] Done task
- [ ] **Bold** task with `code`

## 5. Quote and image

**See:** a grey bar and muted text, then an image with slightly rounded corners.

> A quote with **bold**, `code` and a [link](https://example.com).
>
> > And a nested one.

![Sample image][sample]

## 6. Code

**See:** a dark block in both light and dark mode, centred on the text, with purple keywords, green strings and grey comments. No saturated blue or red on the dark background. A copy button appears on hover.

```ts
// Short: the block is as wide as the text
const name: string = "reader";
export const area = (w: number, h: number) => w * h;
```

```ts
// Long: the block grows past the text up to columnWidth, then scrolls sideways instead of wrapping
export function describe(entry: { id: number; title: string; tags: string[] }): string { return `${entry.id}: ${entry.title} [${entry.tags.join(", ")}]`; }
```

```python
@dataclass
class Point:
    """A docstring."""
    x: float = 0.0
    y: float = 0.0

    def norm(self) -> float:
        return (self.x ** 2 + self.y ** 2) ** 0.5  # comment
```

```sql
SELECT status, COUNT(*) AS total FROM orders WHERE created_at >= '2026-01-01' GROUP BY status;
```

```yaml
service:
  name: reader
  ports: [8080, 8443]
  enabled: true
```

```diff
- removed line
+ added line
  unchanged line
```

```
No language: plain light text. The box lines should join up:
┌──────┬──────┐
│ a    │ b    │
└──────┴──────┘
```

## 7. Tables

**See:** the small table exactly as wide as the text, with left, centre and right alignment.

| Left | Centre | Right |
|:---|:---:|---:|
| one | two | 3 |
| four | five | 1,250 |
| six | seven | 40 |

**See:** the wide table centred and extending past the text on both sides, up to `columnWidth`. In a narrow window it scrolls sideways.

| Service | Owner | Region | Runtime | Status | Latency p50 | Latency p99 | Last deploy | Notes |
|---|---|---|---|---|---|---|---|---|
| gateway | platform | sa-east-1 | Node 22 | healthy | 12 ms | 80 ms | 2026-01-10 | Public entry point |
| billing | payments | us-east-1 | Java 21 | healthy | 35 ms | 210 ms | 2026-01-08 | Runs nightly reconciliation |
| search | discovery | eu-west-1 | Rust 1.80 | degraded | 9 ms | 640 ms | 2026-01-12 | Index rebuild in progress |

## 8. Diagrams

**See:** a framed, centred diagram that is readable in both modes. The frame is always `columnWidth` wide, so a small diagram has empty space around it.

```mermaid
flowchart TD
    A[Open] --> B{Readable?}
    B -- yes --> C[Done]
    B -- no --> D[Adjust]
```

```mermaid
flowchart LR
    A[Draft] --> B[Review] --> C[Approve] --> D[Build] --> E[Package] --> F[Install] --> G[Check]
```

## 9. Maths

**See:** a formula inside the line, $E = mc^2$, and one centred on its own line:

$$
\int_0^1 x^2 \, dx = \frac{1}{3}
$$

## 10. HTML block

**See:** a section that opens and closes.

<details>
<summary>Click to open</summary>

Hidden text, with **bold** and `code`.

</details>

---

**See above:** a thin horizontal rule.

## Not supported

These show as plain text. That is expected, not a fault:

> [!NOTE]
> A GitHub alert shows its marker.

A footnote reference stays as typed.[^1]

[sample]: data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI0MjAiIGhlaWdodD0iMTIwIj48cmVjdCB3aWR0aD0iNDIwIiBoZWlnaHQ9IjEyMCIgZmlsbD0iIzViN2ZhNiIvPjxjaXJjbGUgY3g9IjYwIiBjeT0iNjAiIHI9IjM0IiBmaWxsPSIjZjJkNDkyIi8+PHRleHQgeD0iMTIwIiB5PSI2OCIgZm9udC1mYW1pbHk9InNhbnMtc2VyaWYiIGZvbnQtc2l6ZT0iMjIiIGZpbGw9IiNmZmYiPlNhbXBsZSBpbWFnZTwvdGV4dD48L3N2Zz4=

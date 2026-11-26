# HTML Notes (Interview-Ready)

## What is HTML?
- **H**yper**T**ext **M**arkup **L**anguage — the *structure/skeleton* of a webpage
- Not a programming language — it's a markup language (no logic, just structure)

## Page skeleton (memorize this)
```html
<!DOCTYPE html>
<html>
<head>   <!-- metadata: title, css links, charset -->
    <title>Page title</title>
</head>
<body>   <!-- visible content -->
    <h1>Hello</h1>
</body>
</html>
```

## Anatomy of a tag
```
<tagname attribute="value">content</tagname>
   ^opening              ^closing (has the /)
```
- **Self-closing tags** (no closing needed): `<img>`, `<br>`, `<hr>`, `<input>`, `<meta>`, `<link>`

## Must-know tags
| Tag | Purpose |
|-----|---------|
| `<h1>`–`<h6>` | Headings (only ONE `<h1>` per page) |
| `<p>` | Paragraph |
| `<a href="url">` | Link |
| `<img src="" alt="">` | Image — `alt` required for accessibility |
| `<ul>` `<ol>` `<li>` | Bullet list / numbered list / item |
| `<div>` | Generic box (no meaning) |
| `<span>` | Inline box for text styling |
| `<form>` `<input>` `<label>` `<button>` | Forms |
| `<table>` `<tr>` `<td>` `<th>` | Tables |

## Semantic HTML (⭐ big interview topic)
Tags that *describe* content instead of `<div>` everywhere:
- `<header>` `<nav>` `<main>` `<section>` `<article>` `<aside>` `<footer>`
- **Why?** Better SEO, accessibility (screen readers), readable code

## Block vs Inline (⭐ interview question)
- **Block**: takes full width, starts new line → `<div>`, `<p>`, `<h1>`, `<section>`
- **Inline**: only takes needed width, sits in line → `<span>`, `<a>`, `<img>`, `<strong>`

## Attributes
- `id="x"` — unique, ONE per page. Used by CSS `#x` / JS
- `class="x"` — reusable, many elements share. Used by CSS `.x`
- `href`, `src`, `alt`, `type`, `name`, `value`, `placeholder`, `required`

## Common interview questions
1. **Difference between `id` and `class`?** → id = unique/one; class = reusable/many
2. **`div` vs `span`?** → div = block, span = inline
3. **What's semantic HTML?** → meaningful tags (`<article>`) vs generic `<div>`
4. **What is `alt` attribute for?** → text shown if image fails + read by screen readers
5. **`<strong>` vs `<b>`?** → strong = semantic importance; b = just visual bold (same for `<em>` vs `<i>`)
6. **What does `!DOCTYPE html` do?** → tells browser to use HTML5 standards mode

# Architecture

aBrowser loads a page, turns it into boxes, and paints those boxes. Each stage
is code in this repository.

## Fixed decisions

- Language: Rust (2021 edition).
- Window: `winit`.
- Drawing: `wgpu`. The layout engine produces a display list. The GPU draws
  that list. Layout math does not live in shader code.
- Network: HTTP/1.1 GET, including HTTPS. TLS may use `rustls`.
- First page features: address bar, back, forward, scroll, clickable links,
  images, and a CSS subset (block layout, color, font size, margin, padding).
- JavaScript, flexbox, grid, and a full HTML5 parser are later milestones.

## Pipeline

```text
URL
  -> HTTP response
  -> HTML document + CSS style sheet
  -> computed style
  -> layout boxes
  -> display list
  -> wgpu frame
```

A background thread fetches bytes. The window thread parses, lays out, and
paints. The fetch sends a user event back to `winit` when the body is ready.

## Modules

```text
src/
  main.rs          event loop and window
  ui/              address bar, back, forward, hit testing, scroll
  net/             URL, HTTP/1.1, TLS, redirects, gzip
  html/            tokenizer, tree builder, DOM
  css/             tokenizer, selectors, cascade, user-agent sheet
  layout/          block and inline layout
  paint/           display list
  render/          wgpu pipelines, glyph atlas, image textures
```

## HTML

Build a DOM of elements and text. Handle start tags, end tags, attributes,
comments, and raw text inside `script` and `style`. Treat void elements as
empty. Create `html`, `head`, and `body` when the page omits them. Decode the
common named and numeric character references.

`script` elements are stored and not executed.

## CSS

Accept type, class, id, and descendant selectors. Properties for the first
version:

- `display` (`block`, `inline`, `none`)
- `color`, `background-color`
- `font-size`, `font-weight`
- `margin`, `padding`
- `width`, `height`
- `text-align`

Lengths are `px`, `em`, and `%`. Colors are hex, `rgb()`, and a small set of
names. A user-agent style sheet gives headings, paragraphs, and links a
readable default. Later rules of equal origin win. Specificity is
`(id count, class count, type count)`.

## Layout

Block boxes stack in the containing block. Width defaults to the containing
block's content width. Height follows the children unless a length is set.

Inline content inside a block wraps into lines. Collapse HTML whitespace.
`<a>` stays inline and keeps its `href` for hit testing. `<img>` uses the
width and height attributes when present, otherwise the decoded size.
`display: none` produces no box.

## Paint and input

The display list is rectangles, glyph runs, and images. Chrome (toolbar) is
drawn in the same frame and does not scroll. Page content scrolls.

Hit testing walks the layout tree from front to back. A click on an element
with an `href` resolves that URL against the document URL and navigates.
History is a list of URLs plus an index.

## Network

One GET at a time is enough for the first version. Follow a limited number of
redirects. Decode `Content-Length` and chunked bodies. Decode `gzip`.
Images referenced by `src` are fetched the same way and decoded to RGBA.

Errors become a small in-memory HTML page so the same pipeline can show them.

## Tests

Unit tests live next to the parser, URL resolver, cascade, and layout. Test
fixtures are small HTML strings, not live websites.

## Later, not now

- A JavaScript subset and a DOM API
- Flexbox and grid
- Full HTML parsing error recovery
- Multiple processes

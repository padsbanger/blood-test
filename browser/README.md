# browser

A simple web browser written in Blood with `pkg/ui` (native window), `pkg/http` (HTTP client),
`pkg/image` (PNG/JPEG/GIF/WebP/BMP/QOI/PPM decoding) and `pkg/svg` (SVG rendering). It parses
HTML into a DOM, applies a CSS cascade, runs a small JavaScript engine, displays images, and
renders text with inline styles and clickable links/buttons.

## Layout

```text
browser/
  html.blood        DOM model, HTML parser, entity decoding, DOM queries/serialization
  css.blood         CSS parser, selector matching, cascade and computed styles
  js.blood          JavaScript lexer/parser, AST evaluator, values, built-ins and timers
  jsdom.blood       JS property/method bindings to DOM, style/classList, events, console
  layout.blood      DOM + computed style -> wrapped text lines, images, rules
  main.blood        state, HTTP fetch, CSS/JS/image loading, navigation, UI, event loop
  main_tests.blood  DOM, CSS, JS, layout and HTTP-stub page-loading tests
  package.blood     manifest (ui, ui.app, http, image, svg)
  package.lock      pinned dependencies
```

Existing Blood packages cover images (`image`, `svg`) and an HTTP client (`http`), but not CSS or
JavaScript execution; the DOM/CSS/JS engines here are written for this browser.

## Features

- **HTML / DOM**: tags, attributes, entities (named + numeric), comments, raw-text `script`/`style`/
  `title`/`textarea`, implied end tags for `li`, `p`, `tr`/`td`/`th`, `dt`/`dd`, `option`; DOM
  queries (`getElementById`, `querySelector(All)`, tag/class lookups), `innerHTML`/`textContent`,
  create/append/insert/remove.
- **CSS**: `<style>` blocks, `<link rel="stylesheet">` (up to 6 sheets, 256 KiB each), and inline
  `style=""`. Selectors: type, `*`, `.class`, `#id`, `[attr]`, `[attr=value]`, compounds,
  descendant (` `) and child (`>`) combinators, comma lists; pseudo-classes are not supported
  (rules with them are skipped). Cascade ranks `!important`, origin (UA < author < inline),
  specificity, then source order. Properties: `display` (none/block/inline/inline-block/list-item),
  `visibility`, `color`, `background`/`background-color`, `font-size` (px/pt/em/rem/%/keywords),
  `font-weight`, `font-style`, `font-family` (monospace detection), `text-align`,
  `text-decoration`, `white-space`, `margin*`, `padding*`, `width`/`height`, `max-width`.
  Built-in UA stylesheet gives headings/list/paragraph/`pre`/link defaults.
- **JavaScript**: `var`/`let`/`const`, functions and arrow functions, closures, `if`/`else`,
  `while`, `do`, classic `for`, `return`, `break`, `continue`, `throw`, object/array literals,
  member/index access, calls, `new` (Array/Object/String/Number/Boolean/Error/user constructors),
  arithmetic/comparison/logical/ternary/assignment/update operators, string concatenation.
  Built-ins: `console.log/warn/error`, `document` DOM API, `element` API (attributes, `classList`,
  `style`, `innerHTML`, `textContent`, `children`, `querySelector(All)`, `appendChild`,
  `removeChild`, `insertBefore`, `remove`, `addEventListener`, `click`), `window`, `location`,
  `navigator`, `Math`, `JSON.stringify`, `parseInt`, `parseFloat`, `isNaN`, `String`/`Number`/
  `Boolean`/`Array`/`Object`, `alert`/`confirm`/`prompt` (logged to the console panel),
  `setTimeout`/`setInterval` (driven by `std.sys.Clock` + a 100 ms shell timer), and common
  string/array methods (`map`, `filter`, `reduce`, `forEach`, `join`, `split`, `slice`, etc.).
  `DOMContentLoaded` and `load` listeners fire after scripts run; inline `onclick="..."` handlers
  and `event.preventDefault()` work.
- **Images**: `<img src>` fetched and decoded as PNG/JPEG/GIF/WebP/BMP/QOI/PPM or rendered as SVG
  (raster images resized to at most 520 px per side). Images are uploaded to the GPU window as
  `ui.ImageId` textures through a custom `ui.app.Runner` loop; missing/failed images show an
  alt-text placeholder. `data:` URIs are skipped.
- **Rendering**: monospace/sans/bold/semibold runs via `ui.Font`, per-run colors and backgrounds,
  block backgrounds/margins/padding, list bullets, horizontal rules, centered/right alignment,
  wrapped lines built from inline runs, inline clickable links, and a small JS console panel.
  Pages are capped at ~972 pt width; content scrolls vertically.
- **History**: Back/Forward/Reload/Home; failed requests show an inline error page.
- **Safety limits**: 1 MiB HTML, 256 KiB per stylesheet, 512 KiB per script, 2 MiB per image,
  16 images, 24 scripts, 8 external scripts, 40k DOM nodes, 800k JS steps per script/event, 200
  console lines, 256 timers.

## Run

```sh
cd browser
blood run
```

On this machine Blood 0.0.22 and Clang 18 are installed in `~/.blood/bin` and
`~/.local/llvm18/bin` and are on the user PATH.

## Test

```sh
cd browser
blood test
```

The HTTP-stub page-loading tests need native execution; pure DOM/CSS/JS/layout tests also run
under `blood test --engine vm` (the stub tests are refused there).

## Generated screenshots / manual checks

Verified against a local HTTP page with an external stylesheet, inline script, `<img>`, and
`onclick` button: CSS colors/backgrounds/fonts, JS DOM writes, `setTimeout` updates, image
display, and click handlers all render in the native window.

## Limitations

- Rendering is text-and-image only: no CSS layout boxes/flex/grid/floats, no CSS animations or
  pseudo-classes, no underline/strikethrough painting (flags are parsed but not drawn), no italic
  face (uses regular), no tables layout (cells render inline).
- JavaScript is a useful subset, not ECMAScript-complete: no template-literal interpolation,
  regular expressions, classes/`new` prototypes, `for...of`/`for...in`, `try`/`catch` (a throw
  aborts the script and logs `Uncaught ...`), generators/async/await, modules, `this` binding via
  `call`/`apply`/`bind`, or `document.write` beyond basic insertion. Scripts execute after the
  whole DOM is parsed, in document order; external scripts load synchronously.
- Fetching is synchronous on the UI thread; large/slow resources freeze the window until done.
- HTTPS uses Blood's pre-alpha TLS stack and the OS root store; on this machine `https://` can
  fail certificate validation (`CertError.UnknownCa`), while `http://` works. Errors show as an
  error page.
- No cookies, `localStorage`, forms submission, `history.pushState`, or cross-origin policy
  enforcement (a local convenience browser, not a sandboxed one).

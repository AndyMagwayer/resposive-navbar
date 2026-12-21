# resposive-navbar

Browser prototype. Open [index.html](index.html) to inspect the demo.

## Test keyboard focus with the menu closed

[style.css](style.css) collapses the compact menu via its `bottom` value and `overflow: hidden`; the links remain in the markup. At 768 px or narrower, Tab through the closed menu and look for focus that lands on clipped links. In a derivative, keep hidden links out of sequential focus and make the toggle’s focus visible.

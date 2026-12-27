# resposive-navbar

Open [index.html](index.html) to inspect the browser exercise.

## Verify navigation layering on narrow displays

[style.css](style.css) assigns the fixed header `z-index: 10` and its mobile links `z-index: 9`, but the image `.container` is also positioned. A later sibling overlay can exceed the whole header stacking context even though the mobile menu has a positive z-index. When integrating the header into an app, check an open menu against overlays in neighboring sections; increasing only the nested links' z-index does not defeat a sibling above the header context.

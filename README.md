# resposive-navbar

Source: [index.html](index.html).

## Avoid an offscreen toggle in desktop tab order

[style.css](style.css) moves `#nav-toggle` to `top: -100px` and hides the burger label on wide screens, but that alone does not remove the native checkbox from keyboard navigation. On desktop, Tab through the header with the browser focus inspector and identify whether an offscreen checkbox is reached. For a derivative, make the compact-only toggle inactive or hidden at wide widths while retaining an accessible toggle for the compact menu.
